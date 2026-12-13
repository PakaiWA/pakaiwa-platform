# Codebase Navigation Map

> **Repository Type**: Go Library / Shared Foundation SDK (`github.com/PakaiWA/pakaiwa-platform`)  
> **Go Version**: `1.26.0` (committed HEAD & CI) / `1.26.10` (working tree [go.mod](../go.mod))  
> **Evidence Classification**: All packages and configurations below are `CONFIRMED` via source code and manifest inspection.

---

## `cache/redis`
- **Responsibility**: Abstraksi inisialisasi Redis client dengan health check `Ping` otomatis pada saat startup.
- **Entry / Key Files**:
  - [cache/redis/client.go](../cache/redis/client.go) — Struct `Config` dan fungsi `NewRedisClient(ctx, cfg)`.
  - [cache/redis/client_test.go](../cache/redis/client_test.go) — Unit test error/cancel path dan integration test opsional (`TEST_REDIS_URL`, `TEST_REDIS_URL_WITH_AUTH`, `TEST_REDIS_PASSWORD`).
- **Dependencies**: `github.com/redis/go-redis/v9`.
- **Consumers**: Layanan PakaiWA yang membutuhkan distributed cache atau state store (`INFERRED`).
- **External Integrations**: Redis Server.
- **Key Notes**:
  - Field `Config.Password` diberi tag `json:"-"` untuk mencegah kebocoran kredensial saat serialisasi JSON.
  - Jika `rdb.Ping(ctx)` gagal saat bootstrap, `NewRedisClient` langsung menutup client (`rdb.Close()`) dan mengembalikan error.

---

## `db/postgres`
- **Responsibility**: Manajemen PostgreSQL connection pool berbasis `pgxpool` dengan validasi konfigurasi fail-fast, timeout liveness check, dan context-aware logger injection.
- **Entry / Key Files**:
  - [db/postgres/config.go](../db/postgres/config.go) — Struct konfigurasi pool `Config` (`DSN`, `MinConns`, `MaxConns`, `MaxConnIdleTime`, `MaxConnLifetime`, `HealthCheckPeriod`, `ConnectTimeout`).
  - [db/postgres/pgsql.go](../db/postgres/pgsql.go) — Bootstrap `NewDatabase(ctx, cfg, module)` dengan `ctxmeta.LoggerDB`, fallback logger standar `logrus`, dan runtime parameter `application_name`.
  - [db/postgres/config_test.go](../db/postgres/config_test.go) — Unit test struct `Config`.
  - [db/postgres/pgsql_test.go](../db/postgres/pgsql_test.go) — Unit test validasi/unreachable DSN serta integration test opsional via env `DATABASE_URL`.
- **Dependencies**: `github.com/jackc/pgx/v5/pgxpool`, `github.com/sirupsen/logrus`, `observability/logging/ctxmeta` ([logger.go](../observability/logging/ctxmeta/logger.go)).
- **Consumers**: Layanan backend PakaiWA yang terhubung ke PostgreSQL (`INFERRED`).
- **External Integrations**: PostgreSQL (pengujian integrasi eksternal; service PostgreSQL pada CI telah dihapus di commit `2a7a322`).
- **Key Notes**:
  - Fail-fast apabila `MinConns > MaxConns` atau `MaxConnIdleTime <= 0 || MaxConnLifetime <= 0`.
  - `ConnectTimeout <= 0` otomatis diisi default `5 * time.Second`; timeout `Ping` menggunakan `max(cfg.ConnectTimeout, 3*time.Second)`.
  - Jika `module != ""`, menyuntikkan `RuntimeParams["application_name"] = module`.
  - Catatan ketidaksesuaian dokumentasi: [README.md](../README.md#L125) menyebut `TEST_DATABASE_URL`, sedangkan [db/postgres/pgsql_test.go](../db/postgres/pgsql_test.go#L263) membaca `DATABASE_URL`.

---

## `errors`
- **Responsibility**: Helper error handling generik untuk fase bootstrap/inisialisasi fail-fast.
- **Entry / Key Files**:
  - [errors/panic.go](../errors/panic.go) — Generic helper `Must[T any](v T, err error) T`.
  - [errors/panic_test.go](../errors/panic_test.go) — Unit test nilai balik dan perilaku `panic` ketika `err != nil`.
- **Dependencies**: Go standard library.
- **Consumers**: Modul/aplikasi consumer saat startup di mana kegagalan inisialisasi tidak dapat dipulihkan.
- **External Integrations**: None.
- **Key Notes**: Ditujukan khusus untuk initialization path, bukan alur penanganan error request runtime biasa.

---

## `http/client`
- **Responsibility**: HTTP client wrapper dengan singleton `*http.Client` (`sync.Once`), helper `Get`, dan helper JSON generic (`Post`, `Put`, `Patch`).
- **Entry / Key Files**:
  - [http/client/client.go](../http/client/client.go) — Fungsi `Get`, `Post[T]`, `Put[T]`, `Patch[T]`, helper internal `doJSON`, dan singleton `getClient()`.
  - [http/client/client_test.go](../http/client/client_test.go) — Unit test request HTTP & validasi JSON payload.
- **Dependencies**: Go standard library (`net/http`, `sync`, `encoding/json`, `bytes`, `context`, `errors`, `time`).
- **Consumers**: Panggilan REST API internal/eksternal dari layanan consumer.
- **External Integrations**: HTTP REST APIs.
- **Key Notes**:
  - `getClient()` membuat `*http.Client{Timeout: 5 * time.Second}` sekali via `sync.Once` menggunakan `http.DefaultTransport`.
  - `doJSON` memvalidasi hasil marshal dengan `json.Unmarshal` ke `json.RawMessage` sebelum mengirim request dengan `Content-Type: application/json`.
  - Memiliki anotasi `#nosec G704` karena validasi URL / mitigasi SSRF diserahkan kepada caller; caller juga bertanggung jawab menutup `resp.Body`.

---

## `http/server/fiber`
- **Responsibility**: Factory helper untuk standarisasi instansiasi web server Fiber v3.
- **Entry / Key Files**:
  - [http/server/fiber/fiber.go](../http/server/fiber/fiber.go) — Struct `Options` (terurut optimal untuk alignment), `NewFiber(opts)`, dan `DefaultOptions()`.
  - [http/server/fiber/fiber_test.go](../http/server/fiber/fiber_test.go) — Unit test konfigurasi Fiber app dan default proxy options.
- **Dependencies**: `github.com/gofiber/fiber/v3`.
- **Consumers**: Microservice HTTP API di ekosistem PakaiWA (`INFERRED`).
- **External Integrations**: None.
- **Key Notes**: `DefaultOptions()` mengaktifkan `TrustProxy: true` dan `EnableIPValidation: true` dengan daftar `TrustedProxies` dari `Options`.

---

## `messaging/event`
- **Responsibility**: Kontrak interface domain event untuk keseragaman metadata event di pipeline messaging.
- **Entry / Key Files**:
  - [messaging/event/event.go](../messaging/event/event.go) — Interface `Event` (`EventID() string`, `EventName() string`, `EventKey() string`).
- **Dependencies**: Go standard library (tanpa dependensi eksternal).
- **Consumers**: `messaging/kafka` ([producer.go](../messaging/kafka/producer.go)) dan consumer event PakaiWA.
- **External Integrations**: None.
- **Key Notes**: Tidak memiliki file test (`[no test files]`) karena hanya mendefinisikan interface murni.

---

## `messaging/producer`
- **Responsibility**: Interface abstraksi transport-agnostic `MessageProducer` untuk pengiriman pesan.
- **Entry / Key Files**:
  - [messaging/producer/producer.go](../messaging/producer/producer.go) — Interface `MessageProducer` (`Send`, `Flush`, `Close`).
- **Dependencies**: Go standard library (`context`).
- **Consumers**: `messaging/kafka` ([producer.go](../messaging/kafka/producer.go)) dan `messaging/http` ([producer.go](../messaging/http/producer.go)).
- **External Integrations**: None.
- **Key Notes**: Memungkinkan business layer mengirim pesan dengan metadata `topic`, `key`, `clientJID`, dan `value` tanpa terikat implementasi Kafka maupun HTTP webhook. Tidak memiliki file test (`[no test files]`).

---

## `messaging/kafka`
- **Responsibility**: Implementasi Kafka Producer & Consumer berbasis Confluent `librdkafka`, termasuk typed generic `Producer[T event.Event]` dan background delivery-report poll loop.
- **Entry / Key Files**:
  - [messaging/kafka/producer.go](../messaging/kafka/producer.go) — `NewKafkaProducer`, `KafkaProducer` (`Send`, `Flush`, `Close`, `Events`), `Producer[T event.Event]`, `StartProducerPollLoop`, dan `safeTopic`.
  - [messaging/kafka/consumer.go](../messaging/kafka/consumer.go) — `ConsumerConfig` dan factory `NewKafkaConsumer(cfg)`.
  - [messaging/kafka/kafka_test.go](../messaging/kafka/kafka_test.go) & [messaging/kafka/producer_test.go](../messaging/kafka/producer_test.go) — Unit & mock tests untuk producer, poll loop, dan consumer config.
- **Dependencies**: `github.com/confluentinc/confluent-kafka-go/v2/kafka`, `github.com/sirupsen/logrus`, `messaging/event` ([event.go](../messaging/event/event.go)), `messaging/producer` ([producer.go](../messaging/producer/producer.go)), `observability/logging/ctxmeta` ([logger.go](../observability/logging/ctxmeta/logger.go)).
- **Consumers**: Service gateway/worker/engine PakaiWA untuk streaming event WhatsApp (`INFERRED`).
- **External Integrations**: Apache Kafka broker.
- **Key Notes**:
  - Membutuhkan CGO (`librdkafka`) untuk build dan test.
  - `NewKafkaProducer(cfg)` mengembalikan `producer.MessageProducer` dan mengembalikan `nil` (sambil log error ke global `logrus`) bila `kafka.NewProducer` gagal.
  - `KafkaProducer.Send` menyuntikkan header `device_id` berisi `clientJID` dan mengembalikan `kafka.ErrQueueFull` langsung ke caller tanpa logging internal.
  - Catatan: `KafkaProducer.Send` memanggil `WithField("device_id", clientJID)` dengan tipe `[]byte`, sedangkan `Producer[T].Send` memanggil `WithField("device_id", clientJID)` dengan tipe `string`.

---

## `messaging/http`
- **Responsibility**: Implementasi `producer.MessageProducer` berbasis HTTP POST webhook dengan validasi skema URL, context logging, dan pengosongan response body.
- **Entry / Key Files**:
  - [messaging/http/producer.go](../messaging/http/producer.go) — `HttpProducer` dan `NewHttpProducer(rawURL)`.
  - [messaging/http/producer_test.go](../messaging/http/producer_test.go) — Unit test SSRF scheme validation, headers, non-2xx handling, dan delivery via `httptest`.
- **Dependencies**: `messaging/producer` ([producer.go](../messaging/producer/producer.go)), `observability/logging/ctxmeta` ([logger.go](../observability/logging/ctxmeta/logger.go)), `github.com/sirupsen/logrus`, Go standard library (`net/http`, `net/url`, `io`).
- **Consumers**: Webhook dispatcher service untuk mengirim event ke endpoint eksternal (`INFERRED`).
- **External Integrations**: External HTTP/HTTPS Webhook endpoints.
- **Key Notes**:
  - `NewHttpProducer` menggunakan `url.ParseRequestURI` dan membatasi skema hanya `"http"` atau `"https"` (menolak `file://`, `gopher://`, dll.; lihat `#nosec G704`), menggunakan `http.Client{Timeout: 10 * time.Second}`.
  - `Send` menolak `topic == ""`, mengirim header `Content-Type: application/json`, `X-PakaiWA-Topic`, serta opsional `X-PakaiWA-Key` dan `X-Device-ID`.
  - Selalu menjalankan `io.Copy(io.Discard, resp.Body)` dan `resp.Body.Close()` untuk menjaga HTTP keep-alive connection reuse.
  - `Flush` mengembalikan `0` dan `Close` mengembalikan `nil` (synchronous HTTP).

---

## `observability/logging`
- **Responsibility**: Standarisasi structured JSON logging dengan urutan field deterministik (`OrderedJSONFormatter`), domain-scoped loggers (`app`, `db`, `http`, `kafka`, `wa`), serta propagasi logger & `trace_id` melalui `context.Context`.
- **Entry / Key Files**:
  - [observability/logging/ctxmeta/key.go](../observability/logging/ctxmeta/key.go) — Konstanta `LoggerKey` dan `TraceIDKey`.
  - [observability/logging/ctxmeta/logger.go](../observability/logging/ctxmeta/logger.go) — `WithLogger`, `Logger`, `WithLoggers`, `WithHTTPLogger`, `LoggerApp`, `LoggerDB`, `LoggerHTTP`, `LoggerKafka`, `LoggerWA`.
  - [observability/logging/ctxmeta/trace.go](../observability/logging/ctxmeta/trace.go) — `WithTraceID` dan `TraceID` (nil-safe).
  - [observability/logging/logrus/logger.go](../observability/logging/logrus/logger.go) — `OrderedJSONFormatter`, `Loggers`, `LogConfig`, `NewLogger`, `NewLoggers`, `normalizeLevel`, `resolveCaller`.
  - [observability/logging/ctxmeta/ctxmeta_test.go](../observability/logging/ctxmeta/ctxmeta_test.go) & [observability/logging/logrus/logger_test.go](../observability/logging/logrus/logger_test.go) — Unit test propagasi context, format JSON terurut, dan caller resolution.
- **Dependencies**: `github.com/sirupsen/logrus`, Go standard library (`bytes`, `encoding/json`, `runtime`, `sort`).
- **Consumers**: `db/postgres`, `messaging/kafka`, `messaging/http`, `validation`, dan seluruh microservice PakaiWA downstream.
- **External Integrations**: `os.Stdout` (dikonsumsi oleh log shipper / Grafana Loki + Alloy per ADR-004).
- **Key Notes**:
  - Domain getter (`LoggerDB`, `LoggerHTTP`, `LoggerKafka`, `LoggerWA`) fallback ke `LoggerApp`, dan `LoggerApp` fallback ke `logrus.NewEntry(logrus.StandardLogger())` (tidak pernah `nil`).
  - Urutan key JSON pada `OrderedJSONFormatter.Format`: `time`, `level`, `trace_id` (jika ada & non-kosong), `msg`, `caller`, key data lain terurut alfabetis (nilai `error` dikonversi via `err.Error()`), dan `module` di posisi terakhir.
  - `resolveCaller()` memindai stack frame index `4..9`, melewati `sirupsen/logrus` dan string legacy `"logrus_adapter.go"` (bukan nama file saat ini `logger.go`).

---

## `observability/metrics`
- **Responsibility**: Registrasi global metrik HTTP Prometheus dan adapter Fiber v3 handler untuk endpoint scraping `/metrics`.
- **Entry / Key Files**:
  - [observability/metrics/prometheus.go](../observability/metrics/prometheus.go) — Variabel `HttpRequests` (`http_requests_total`), `HttpDuration` (`http_request_duration_seconds`), `init()`, dan `PrometheusHandler()`.
  - [observability/metrics/prometheus_test.go](../observability/metrics/prometheus_test.go) — Unit test handler Prometheus melalui Fiber v3.
- **Dependencies**: `github.com/prometheus/client_golang/prometheus`, `github.com/prometheus/client_golang/prometheus/promhttp`, `github.com/gofiber/fiber/v3`, `net/http/httptest`.
- **Consumers**: HTTP server Fiber di microservice PakaiWA.
- **External Integrations**: Prometheus scraper.
- **Key Notes**:
  - `init()` mendaftarkan `HttpRequests` dan `HttpDuration` langsung ke global default Prometheus registry via `prometheus.MustRegister`.
  - `PrometheusHandler()` menjembatani `promhttp.Handler()` menggunakan `httptest.NewRecorder()` dan menyalin nilai header pertama (`v[0]`).

---

## `runtime/shutdown`
- **Responsibility**: Utilitas blocking wait untuk graceful shutdown berbasis OS signal (`os.Interrupt`, `syscall.SIGTERM`) dan `context.Context`.
- **Entry / Key Files**:
  - [runtime/shutdown/signal.go](../runtime/shutdown/signal.go) — `WaitForSignal()` dan `Wait(ctx, sigs...)`.
  - [runtime/shutdown/signal_test.go](../runtime/shutdown/signal_test.go) — Unit test penerimaan OS signal dan pembatalan context.
- **Dependencies**: Go standard library (`context`, `os`, `os/signal`, `syscall`).
- **Consumers**: Entry point `main()` layanan backend PakaiWA (`INFERRED`).
- **External Integrations**: OS process signals (e.g., `SIGTERM` dari container/Kubernetes).
- **Key Notes**: `Wait(ctx, sigs...)` menggunakan buffered channel kapasitas 1 dengan `defer signal.Stop(ch)` dan mengembalikan `nil` saat `ctx.Done()`; `WaitForSignal()` memblokir permanen sampai sinyal diterima (tanpa `signal.Stop`).

---

## `security/password`
- **Responsibility**: Hashing dan verifikasi password menggunakan algoritma bcrypt.
- **Entry / Key Files**:
  - [security/password/password.go](../security/password/password.go) — `Hash(plain string) (string, error)` dan `Compare(hashed string, plain string) bool`.
  - [security/password/password_test.go](../security/password/password_test.go) — Unit test paralel hashing dan perbandingan password.
- **Dependencies**: `golang.org/x/crypto/bcrypt`.
- **Consumers**: Layanan autentikasi dan manajemen kredensial PakaiWA (`INFERRED`).
- **External Integrations**: None.
- **Key Notes**: Menggunakan `bcrypt.DefaultCost` (cost 10; batas panjang input bcrypt 72 byte per ADR-003).

---

## `validation`
- **Responsibility**: Inisialisasi validator struct berbasis `validator/v10` yang memetakan nama field dari tag `json`, serta logging terstruktur untuk error validasi.
- **Entry / Key Files**:
  - [validation/validator.go](../validation/validator.go) — `NewValidator() *validator.Validate`.
  - [validation/validator_logging.go](../validation/validator_logging.go) — `LogValidationErrors(ctx, err, data...)`, `TraceIDFromContext(ctx)`, `Get40Space()`.
  - [validation/validator_test.go](../validation/validator_test.go) & [validation/validator_logging_test.go](../validation/validator_logging_test.go) — Unit test tag mapping JSON dan formatting log validasi.
- **Dependencies**: `github.com/go-playground/validator/v10`, `observability/logging/ctxmeta` ([key.go](../observability/logging/ctxmeta/key.go), [logger.go](../observability/logging/ctxmeta/logger.go)), `github.com/sirupsen/logrus`.
- **Consumers**: HTTP handler dan message consumer untuk memvalidasi incoming DTO (`INFERRED`).
- **External Integrations**: None.
- **Key Notes**:
  - `NewValidator` mengembalikan `""` bila tag `json:"-"`, nama struct field bila tag `json` kosong, dan nama pertama sebelum koma bila tag `json` ada.
  - `LogValidationErrors` log setiap item `validator.ValidationErrors` pada level `Warn` (`event`, `field`, `tag`, `param`), atau level `Error` untuk error selain `ValidationErrors`.
  - `TraceIDFromContext(ctx)` memanggil `ctx.Value(ctxmeta.TraceIDKey)` langsung (tidak nil-safe seperti `ctxmeta.TraceID(ctx)`) dan fallback ke konstanta `fortySpaces` (`Get40Space()`).

---

## Tooling, Build & CI/CD (`.github/workflows`, root configs)
- **Responsibility**: Otomasi build, testing (`-race`), coverage, linting, security scanning, dan auto-tagging rilis.
- **Entry / Key Files**:
  - [Makefile](../Makefile) — Target `test`, `test-coverage`, `test-race`, `test-short`, `lint`, `fmt`, `vet`, `deps`, `tidy`, `build`, `ci`.
  - [.golangci.yml](../.golangci.yml) — Konfigurasi `golangci-lint` v2 (`gocritic`, `misspell`, `prealloc`, `revive`, `unconvert`, `unparam`, `govet` enable-all, `errcheck` type-assertions & blank).
  - [.pre-commit-config.yaml](../.pre-commit-config.yaml) — Pre-commit hooks (`pre-commit-hooks`, `go-imports-repo`, `go-vet-repo-mod`, `go-mod-tidy`, `zerolog-use-stringer`) dan local pre-push hooks (`gotest`, `govulncheck`, `staticcheck`, `gosec`).
  - [.github/workflows/CI.yaml](../.github/workflows/CI.yaml) — Pipeline `test` (Go `1.26.0`, `-race`, Codecov), `build` (`go build`, `pre-commit run --all-files`), dan `create-tag` (`v0.yy.m-dhhmm` WIB untuk perubahan selain `*_test.go` / `*.yml`/`*.yaml`).
  - [.github/workflows/codeql.yml](../.github/workflows/codeql.yml) — CodeQL Advanced scan untuk `actions` dan `go` pada `main` dan cron mingguan.
  - [SECURITY.md](../SECURITY.md) — Kebijakan keamanan resmi (support `main`/tag terbaru, batas tanggung jawab SSRF/bcrypt/proxy, dan kanal pelaporan GitHub Security Advisories).
- **Key Notes**:
  - [.pre-commit-config.yaml](../.pre-commit-config.yaml#L29) masih mereferensikan `-local github.com/PakaiWA/PakaiWA` serta hook `zerolog-use-stringer` meski logging repo memakai `logrus`.
