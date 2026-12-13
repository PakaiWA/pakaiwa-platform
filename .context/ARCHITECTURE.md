# Architecture Documentation: PakaiWA Platform

> **Status**: `CONFIRMED` untuk seluruh komponen internal pustaka & CI; interaksi microservice downstream ditandai `INFERRED` berdasarkan kontrak API dan ADR.  
> **Role**: Shared Foundation Library (`github.com/PakaiWA/pakaiwa-platform`) untuk Ekosistem PakaiWA.

---

## 1. Component Architecture & Overview

`pakaiwa-platform` adalah pustaka inti terpusat (*shared library* berbasis Go module, tanpa `cmd/` atau binary entrypoint sendiri) yang menyediakan abstraksi persistensi, caching, messaging, HTTP server/client, validasi, keamanan password, sinyal shutdown, dan observability untuk service backend PakaiWA.

```mermaid
graph TD
    subgraph Downstream["Downstream Microservices (INFERRED via ADR-001)"]
        SVC["Service Application (main)"]
    end

    subgraph PakaiWAPlatform["pakaiwa-platform (CONFIRMED)"]
        subgraph NetLayer["Networking & Web"]
            FIBER["http/server/fiber (Fiber v3 Factory)"]
            CLIENT["http/client (Singleton HTTP Client)"]
        end

        subgraph MsgLayer["Event & Messaging Abstraction"]
            PROD_IF["messaging/producer (MessageProducer Interface)"]
            EVT_IF["messaging/event (Event Interface)"]
            KAFKA["messaging/kafka (Confluent Producer & Consumer)"]
            HTTP_WEBHOOK["messaging/http (Webhook HttpProducer)"]
        end

        subgraph DataLayer["Persistence & State"]
            PG["db/postgres (pgxpool PostgreSQL)"]
            REDIS["cache/redis (go-redis v9)"]
        end

        subgraph CoreObs["Observability, Validation & Runtime"]
            OBS_LOG["observability/logging/logrus (OrderedJSONFormatter)"]
            OBS_CTX["observability/logging/ctxmeta (Scoped Loggers & TraceID)"]
            OBS_METRIC["observability/metrics (Prometheus & Fiber Handler)"]
            VAL["validation (validator/v10 & LogValidationErrors)"]
            SEC["security/password (bcrypt)"]
            RT["runtime/shutdown (Signal & Context Wait)"]
            ERR["errors (Must Helper)"]
        end
    end

    subgraph ExternalInfra["External Infrastructure & Targets"]
        PG_DB[("PostgreSQL")]
        REDIS_NODE[("Redis")]
        KAFKA_BROKER["Apache Kafka Cluster"]
        WEBHOOK_ENDPOINT["External HTTP/HTTPS Webhooks"]
        PROM_SERVER["Prometheus Scraper"]
    end

    SVC --> FIBER
    SVC --> CLIENT
    SVC --> KAFKA
    SVC --> HTTP_WEBHOOK
    SVC --> PG
    SVC --> REDIS
    SVC --> RT
    SVC --> OBS_LOG
    SVC --> VAL
    SVC --> SEC
    SVC --> ERR

    KAFKA -->|implements| PROD_IF
    HTTP_WEBHOOK -->|implements| PROD_IF
    KAFKA -->|marshals| EVT_IF
    KAFKA --> OBS_CTX
    HTTP_WEBHOOK --> OBS_CTX
    PG --> OBS_CTX
    VAL --> OBS_CTX
    OBS_METRIC --> FIBER

    PG --> PG_DB
    REDIS --> REDIS_NODE
    KAFKA --> KAFKA_BROKER
    HTTP_WEBHOOK --> WEBHOOK_ENDPOINT
    OBS_METRIC --> PROM_SERVER
```

---

## 2. Request & Data Flow

### 2.1 Bootstrap & Inbound HTTP Lifecycle
1. **Fail-Fast Infrastructure Init** (`CONFIRMED` di pustaka; orkestrasi startup `INFERRED`):
   - Downstream service menginisialisasi logger via [`NewLoggers`](../observability/logging/logrus/logger.go#L85) dan menyuntikkannya ke `context.Context` melalui [`ctxmeta.WithLoggers`](../observability/logging/ctxmeta/logger.go#L42).
   - Pool database diinisialisasi via [`postgres.NewDatabase`](../db/postgres/pgsql.go#L28) (validasi config, buat `pgxpool`, ping liveness check) dan Redis via [`redis.NewRedisClient`](../cache/redis/client.go#L34), umumnya dibungkus [`errors.Must`](../errors/panic.go#L21) saat startup.
2. **Fiber HTTP Server & Metrics** (`CONFIRMED`):
   - Engine HTTP dibuat dengan [`httpserver.NewFiber`](../http/server/fiber/fiber.go#L29) menggunakan [`httpserver.DefaultOptions()`](../http/server/fiber/fiber.go#L41) (`TrustProxy: true`, `EnableIPValidation: true`).
   - Endpoint `/metrics` dapat dipasang menggunakan [`metrics.PrometheusHandler()`](../observability/metrics/prometheus.go#L51).
3. **Request Validation & Logging** (`CONFIRMED`):
   - Validator dari [`validation.NewValidator()`](../validation/validator.go#L25) memvalidasi DTO memakai nama field dari tag `json`.
   - Kegagalan validasi dicatat lewat [`validation.LogValidationErrors`](../validation/validator_logging.go#L28) yang membaca `ctxmeta.LoggerHTTP(ctx)`.

### 2.2 Outbound Event Streaming & Webhook Dispatch (`CONFIRMED`)
```mermaid
sequenceDiagram
    autonumber
    participant App as Caller / Producer[T]
    participant Transport as KafkaProducer or HttpProducer
    participant Ctx as ctxmeta (Scoped Logger)
    participant Target as Kafka Broker / HTTP Webhook

    App->>Transport: Send(ctx, topic, key, clientJID, value)
    Transport->>Ctx: LoggerKafka(ctx) / LoggerHTTP(ctx)
    alt KafkaProducer (messaging/kafka)
        Transport->>Target: Produce(Message + Header "device_id": clientJID)
        Note over Transport,Target: StartProducerPollLoop consumes kp.Events() asynchronously
    else HttpProducer (messaging/http)
        Transport->>Target: POST rawURL (X-PakaiWA-Topic, X-PakaiWA-Key, X-Device-ID)
        Target-->>Transport: HTTP Response
        Transport->>Transport: Drain (io.Discard) and close resp.Body
    end
```

---

## 3. Concurrency & Resource Management (`CONFIRMED`)

- **PostgreSQL Connection Pool** ([db/postgres/pgsql.go](../db/postgres/pgsql.go#L28-L110)):
  - Mengelola koneksi lewat `pgxpool.Pool` dengan parameter `MinConns`, `MaxConns`, `MaxConnLifetime`, `MaxConnIdleTime`, `HealthCheckPeriod`, dan `ConnectTimeout` (default `5s` jika `<= 0`).
  - Liveness `pool.Ping` dijalankan memakai `context.WithTimeout` berdurasi `max(cfg.ConnectTimeout, 3*time.Second)`. Jika ping gagal, `pool.Close()` langsung dipanggil sebelum mengembalikan error.
- **Redis Client Lifecycle** ([cache/redis/client.go](../cache/redis/client.go#L34-L51)):
  - Menguji koneksi dengan `rdb.Ping(ctx)`; jika gagal, langsung menutup koneksi (`rdb.Close()`) agar tidak meninggalkan connection pool bocor.
- **Kafka Background Poll Loop** ([messaging/kafka/producer.go](../messaging/kafka/producer.go#L123-L187)):
  - [`StartProducerPollLoop`](../messaging/kafka/producer.go#L123) melakukan type assertion ke `*KafkaProducer`; jika cocok, meluncurkan 1 goroutine yang membaca `<-kp.Events()` dan berhenti secara bersih saat `<-ctx.Done()` atau channel `Events()` ditutup.
- **HTTP Client Concurrency**:
  - [`http/client`](../http/client/client.go#L28-L85) memakai singleton `*http.Client` melalui `sync.Once` dengan `Timeout: 5 * time.Second` dan `http.DefaultTransport` (caller wajib menutup `resp.Body`).
  - [`messaging/http.HttpProducer`](../messaging/http/producer.go#L49-L54) membuat instance `*http.Client` terpisah per producer dengan `Timeout: 10 * time.Second` dan selalu melakukan drain + close `resp.Body`.
- **OS Signal Handling** ([runtime/shutdown/signal.go](../runtime/shutdown/signal.go#L25-L46)):
  - `Wait(ctx, sigs...)` memakai buffered channel `make(chan os.Signal, 1)` dan `defer signal.Stop(ch)` agar registrasi sinyal dilepas ketika goroutine keluar karena `ctx.Done()`.
  - `WaitForSignal()` memblokir sampai `os.Interrupt` atau `syscall.SIGTERM` diterima (tanpa `signal.Stop`).
- **Global Side Effects** ([observability/metrics/prometheus.go](../observability/metrics/prometheus.go#L46-L49)):
  - Mengimpor paket `observability/metrics` otomatis mendaftarkan `HttpRequests` dan `HttpDuration` ke registry global `prometheus.DefaultRegisterer` melalui `init()` (dapat panic jika terjadi duplikasi nama metrik).

---

## 4. Error Handling & Fault Tolerance (`CONFIRMED`)

- **Fail-Fast Startup**: [`errors.Must[T]`](../errors/panic.go#L21) melakukan `panic(err)` jika inisialisasi gagal; [`postgres.NewDatabase`](../db/postgres/pgsql.go#L43-L49) menolak konfigurasi invalid (`MinConns > MaxConns`, durasi idle/lifetime `<= 0`) sebelum membuat pool.
- **Kafka Error Propagation**:
  - [`NewKafkaProducer`](../messaging/kafka/producer.go#L33) log error ke global `logrus` dan mengembalikan `nil` tanpa objek `error` (lihat [TODO.md](TODO.md)).
  - [`KafkaProducer.Send`](../messaging/kafka/producer.go#L63-L77) mengecek `kafka.ErrQueueFull` dan mengembalikan error langsung ke caller tanpa log error internal agar caller dapat menentukan strategi retry/backoff; strategi retry/DLQ berada di level cluster/topik Kafka per [ADR-002](DECISIONS.md#adr-002-strategi-penanganan-pesan-gagal-kafka-berbasis-cluster--topic).
- **HTTP Webhook Validation & Non-2xx**:
  - [`NewHttpProducer`](../messaging/http/producer.go#L40) memvalidasi sintaks URL (`url.ParseRequestURI`) dan mengizinkan hanya skema `http` atau `https` sebagai mitigasi dasar SSRF (tidak memfilter IP private/loopback).
  - [`HttpProducer.Send`](../messaging/http/producer.go#L69-L120) menolak `topic == ""` dan mengembalikan error untuk status HTTP di luar rentang `200..299`.
- **Ketidakhadiran Retry/Circuit Breaker Internal**: Tidak ada mekanisme retry, exponential backoff, atau circuit breaker bawaan di dalam pustaka `pakaiwa-platform` (`CONFIRMED`).

---

## 5. Observability & Telemetry (`CONFIRMED`)

### 5.1 Structured Logging (`observability/logging`)
- **Ordered JSON Output**: [`OrderedJSONFormatter`](../observability/logging/logrus/logger.go#L34) memformat setiap log menjadi satu baris JSON berurutan:
  1. `time` (default format `2006-01-02T15:04:05.000Z07:00`)
  2. `level` (dinormalisasi ke `trace`, `debug`, `info`, `warn`, `error`, `fatal`, `panic`)
  3. `trace_id` (hanya ditulis jika key ada dan nilainya tidak kosong)
  4. `msg`
  5. `caller` (hasil [`resolveCaller()`](../observability/logging/logrus/logger.go#L263))
  6. Key data lainnya diurutkan secara alfabetis (`error` dikonversi via `err.Error()`)
  7. `module` (selalu diletakkan paling akhir jika ada dan tidak `nil`)
- **Domain-Scoped Loggers**: [`NewLoggers`](../observability/logging/logrus/logger.go#L85) membuat 5 `*logrus.Entry` ke `os.Stdout` dengan field `scope`: `app`, `db`, `http`, `kafka`, dan `wa`.
- **Context Propagation & Fallbacks**:
  - [`ctxmeta.WithLoggers`](../observability/logging/ctxmeta/logger.go#L42) menyimpan kelima scoped logger; getter domain (`LoggerDB`, `LoggerHTTP`, `LoggerKafka`, `LoggerWA`) otomatis fallback ke `LoggerApp(ctx)`, yang pada gilirannya fallback ke `logrus.NewEntry(logrus.StandardLogger())`.
  - [`ctxmeta.WithTraceID`](../observability/logging/ctxmeta/trace.go#L21) & [`ctxmeta.TraceID`](../observability/logging/ctxmeta/trace.go#L25) mengelola `trace_id` string secara aman terhadap `ctx == nil`.
  - Catatan implementasi: [`resolveCaller()`](../observability/logging/logrus/logger.go#L263-L290) memindai frame `4..9` dan masih memeriksa string file legacy `"logrus_adapter.go"` (sehingga pemanggilan wrapper di `logger.go` tidak dilewati oleh filter nama file tersebut).

### 5.2 Metrics (`observability/metrics`)
- Mendefinisikan metrik global [`HttpRequests`](../observability/metrics/prometheus.go#L28) (`http_requests_total`, label: `method`, `path`, `status`) dan [`HttpDuration`](../observability/metrics/prometheus.go#L36) (`http_request_duration_seconds`, label: `method`, `path`, `prometheus.DefBuckets`).
- [`PrometheusHandler()`](../observability/metrics/prometheus.go#L51) membungkus `promhttp.Handler()` menjadi `fiber.Handler` via `httptest.NewRecorder()`.

---

## 6. Data & Domain Boundaries (`CONFIRMED`)

- **Transport-Agnostic Messaging Contracts**:
  - [`event.Event`](../messaging/event/event.go#L18) (`EventID()`, `EventName()`, `EventKey()`) dan [`producer.MessageProducer`](../messaging/producer/producer.go#L22) (`Send`, `Flush`, `Close`) memisahkan payload event domain dari detail Kafka (`librdkafka`) maupun HTTP Webhook.
- **Device Routing Identity (`clientJID` / `device_id`)**:
  - Identitas sesi/perangkat WhatsApp (`clientJID`) diteruskan sebagai metadata routing di lapisan transport: header Kafka `"device_id"` pada [`KafkaProducer.Send`](../messaging/kafka/producer.go#L55-L60) dan header HTTP `"X-Device-ID"` pada [`HttpProducer.Send`](../messaging/http/producer.go#L85-L87).
- **Credential & Validation Isolation**:
  - Kredensial Redis dilindungi dengan tag struct `json:"-"` ([cache/redis/client.go](../cache/redis/client.go#L27)).
  - Hashing password diisolasi di [`security/password`](../security/password/password.go#L21) (`bcrypt.DefaultCost`).
  - Validasi payload di [`validation`](../validation/validator.go#L25) menerjemahkan nama field struct Go ke nama field JSON (`json` tag) agar log validasi tidak membocorkan nama internal struct Go.
