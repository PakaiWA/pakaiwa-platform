# Project Context: PakaiWA Platform

> **Status**: `CONFIRMED` (grounded in source code, manifests, CI workflows, and developer interview)  
> **Classification**: Shared Foundation Library (`github.com/PakaiWA/pakaiwa-platform`)

---

## 1. Project Purpose
`pakaiwa-platform` adalah fondasi pustaka inti (*shared core library*) untuk ekosistem backend **PakaiWA** (gateway WhatsApp, broadcast messaging, device session management, dan webhook processing; per [ADR-001](DECISIONS.md#adr-001-posisi-repository-sebagai-shared-core-library-ekosistem-pakaiwa)). Repositori ini menyatukan komponen infrastruktur yang sering dipakai ulang antar-microservice agar standar reliability, security, dan observability seragam.

---

## 2. System Boundary
- **Dalam Lingkup Repositori (`pakaiwa-platform`)** (`CONFIRMED`):
  - Koneksi & pool database PostgreSQL berbasis `pgxpool` ([db/postgres/pgsql.go](../db/postgres/pgsql.go)).
  - Koneksi cache Redis berbasis `go-redis/v9` ([cache/redis/client.go](../cache/redis/client.go)).
  - Abstraksi & implementasi messaging: interface `Event` & `MessageProducer`, Kafka producer/consumer berbasis Confluent `librdkafka` ([messaging/kafka/producer.go](../messaging/kafka/producer.go), [consumer.go](../messaging/kafka/consumer.go)), serta HTTP webhook producer ([messaging/http/producer.go](../messaging/http/producer.go)).
  - Web server factory Fiber v3 ([http/server/fiber/fiber.go](../http/server/fiber/fiber.go)) dan helper HTTP client ([http/client/client.go](../http/client/client.go)).
  - Observability: structured ordered JSON logging + domain-scoped context loggers ([observability/logging/logrus/logger.go](../observability/logging/logrus/logger.go), [ctxmeta/logger.go](../observability/logging/ctxmeta/logger.go)) serta Prometheus metrics handler ([observability/metrics/prometheus.go](../observability/metrics/prometheus.go)).
  - Utilitas runtime & keamanan: validasi struct (`validator/v10`), hashing password (`bcrypt`), fail-fast startup helper (`errors.Must`), dan OS signal shutdown waiter ([runtime/shutdown/signal.go](../runtime/shutdown/signal.go)).
- **Di Luar Lingkup (Dikelola oleh Service Downstream / Infrastruktur)** (`CONFIRMED` via ADR & code absence):
  - Logika bisnis protokol WhatsApp (`whatsmeow`, enkripsi multi-device), endpoint HTTP bisnis, otorisasi JWT, skema/migrasi database.
  - Retry/backoff consumer Kafka dan Dead Letter Queue (dikelola di level cluster/topik Kafka per [ADR-002](DECISIONS.md#adr-002-strategi-penanganan-pesan-gagal-kafka-berbasis-cluster--topic)).
  - Pemfilteran IP/CIDR anti-SSRF untuk URL webhook dari input eksternal (ditangani service caller per [ADR-009](DECISIONS.md#adr-009-batas-tanggung-jawab-ssrf-dan-kebijakan-dukungan-versi-securitymd)).
  - Instrumentasi OpenTelemetry SDK / W3C `traceparent` (ditangani di layer service atau Grafana Alloy per [ADR-011](DECISIONS.md#adr-011-propagasi-trace_id-ringan-di-ctxmeta-tanpa-sdk-opentelemetry)).

---

## 3. Main Actors & Consumers
- **PakaiWA Microservices** (`INFERRED` dari [ADR-001](DECISIONS.md#adr-001-posisi-repository-sebagai-shared-core-library-ekosistem-pakaiwa) dan kontrak domain logger):
  - **API Gateway Service**: Mengonsumsi `http/server/fiber`, `validation`, `security/password`, `observability`.
  - **WhatsApp Worker / Device Engine**: Mengonsumsi `messaging/kafka`, `db/postgres`, `cache/redis`, dan `ctxmeta.LoggerWA`.
  - **Webhook Dispatcher Service**: Mengonsumsi `messaging/http`, `messaging/event`, dan `ctxmeta.LoggerHTTP`.
- **SRE / Infrastructure Operators**: Mengonsumsi metrik Prometheus (`/metrics`), JSON stdout logs (Loki), dan trace correlation (`trace_id` ke Tempo via Alloy per [ADR-004](DECISIONS.md#adr-004-adopsi-observability-stack-lgtm--grafana-ecosystem-prometheus-loki-alloy-tempo)).

---

## 4. Important Domain Concepts & Glossary
- **Client JID (`device_id`)**: Identifier unik akun/perangkat WhatsApp yang diteruskan pada metadata pesan sebagai header Kafka `device_id` dan header HTTP `X-Device-ID`.
- **Domain-Scoped Loggers**: Lima logger terpisah berdasarkan domain (`app`, `db`, `http`, `kafka`, `wa`) yang disuntikkan ke `context.Context` melalui `ctxmeta.WithLoggers`.
- **Ordered JSON Logging**: Format log JSON dengan urutan key deterministik (`time`, `level`, `trace_id`, `msg`, `caller`, data keys terurut alfabetis, `module`).
- **Delivery Report Poll Loop**: Goroutine latar belakang ([StartProducerPollLoop](../messaging/kafka/producer.go#L123)) yang memproses event delivery report dari channel `Events()` milik Confluent Kafka producer.

---

## 5. External Systems & Infrastructure
- **PostgreSQL** (`pgx/v5` v5.13.0) — Integrasi diuji lokal via `DATABASE_URL` (tidak dijalankan di CI per [ADR-008](DECISIONS.md#adr-008-isolasi-pengujian-ci-pada-unit-dan-mock-tests-tanpa-service-dbredis-live)).
- **Redis** (`go-redis/v9` v9.24.1) — Integrasi diuji lokal via `TEST_REDIS_URL` / `TEST_REDIS_URL_WITH_AUTH` / `TEST_REDIS_PASSWORD`.
- **Apache Kafka Cluster** (`confluent-kafka-go/v2` v2.16.1).
- **Grafana Observability Stack** ([ADR-004](DECISIONS.md#adr-004-adopsi-observability-stack-lgtm--grafana-ecosystem-prometheus-loki-alloy-tempo)): Prometheus, Grafana Loki, Grafana Alloy, Grafana Tempo.
- **GitHub Security & CI Tooling**: GitHub Actions (`CI.yaml`, `codeql.yml`), Codecov, Dependabot.

---

## 6. Runtime Environment & Constraints
- **Go Runtime Baseline**: Go `1.26.10` ([go.mod](../go.mod), diselaraskan dengan [CI.yaml](../.github/workflows/CI.yaml) per [ADR-007](DECISIONS.md#adr-007-penetapan-baseline-go-12610-dan-sinkronisasi-toolchain-ci)).
- **Native CGO Dependency**: Membutuhkan toolchain CGO dan `librdkafka` (dibundel oleh `confluent-kafka-go/v2`, sehingga kompilasi lintas platform non-CGO `CGO_ENABLED=0` tidak berlaku untuk paket `messaging/kafka`).
- **Lifecycle & Signals**: Mendukung `os.Interrupt` / `syscall.SIGTERM` untuk container graceful shutdown via `runtime/shutdown`.
- **Security & Release Support**: Hanya branch `main` dan tag rilis terbaru (`v0.yy.m-dhhmm` WIB) yang didukung secara aktif ([ADR-009](DECISIONS.md#adr-009-batas-tanggung-jawab-ssrf-dan-kebijakan-dukungan-versi-securitymd)).

---

## 7. Coding Conventions & Standards
- **Testing & Race Detection**: Unit & mock test dijalankan dengan `-race -coverprofile=coverage.out -covermode=atomic` (`make test-coverage`, CI); test integrasi live DB/Redis bersifat opsional via environment variable.
- **Static Analysis & Security**: Diverifikasi lewat `golangci-lint` v2 ([.golangci.yml](../.golangci.yml)), `go vet`, `pre-commit` ([.pre-commit-config.yaml](../.pre-commit-config.yaml)), CodeQL ([codeql.yml](../.github/workflows/codeql.yml)), serta hook pre-push lokal (`govulncheck`, `staticcheck`, `gosec`).
- **Breaking Change Governance**: Perubahan signature publik yang bersifat breaking diperbolehkan demi keandalan/idiomatic Go dengan koordinasi pembaruan service downstream ([ADR-010](DECISIONS.md#adr-010-kebijakan-breaking-change-api-untuk-perbaikan-signature-dan-keandalan)).
- **Release Tagging**: Auto-tag GitHub Actions `v0.yy.m-dhhmm` berbasis zona waktu `Asia/Jakarta` apabila ada perubahan di luar `*_test.go` dan `*.yml`/`*.yaml` ([ADR-005](DECISIONS.md#adr-005-penamaan-tag-rilis-otomatis-berbasis-waktu-jakarta-wib)).

---

## 8. Known Limitations
- [`NewKafkaProducer`](../messaging/kafka/producer.go#L33) saat ini mengembalikan `nil` tanpa nilai `error` ketika pembuatan producer Kafka gagal.
- [`http/client`](../http/client/client.go#L78-L85) menggunakan singleton global dengan timeout statis `5 * time.Second` dan `http.DefaultTransport`.
- [`messaging/http.NewHttpProducer`](../messaging/http/producer.go#L40) memvalidasi skema `http`/`https`, tetapi belum memblokir alamat IP private/loopback (harus ditangani caller per [ADR-009](DECISIONS.md#adr-009-batas-tanggung-jawab-ssrf-dan-kebijakan-dukungan-versi-securitymd)).
- [`validation.TraceIDFromContext`](../validation/validator_logging.go#L63) tidak memeriksa `ctx == nil` sebelum memanggil `ctx.Value(...)`.
- [`resolveCaller`](../observability/logging/logrus/logger.go#L282) masih memfilter nama file legacy `"logrus_adapter.go"` alih-alih nama file logger saat ini.
