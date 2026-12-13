# Project TODO & Technical Debt

> **Audit Date**: 2026-12-13  
> **Source Scan**: Full codebase inspection (`TODO`, `FIXME`, `HACK`, `XXX`, `BUG`, `DEPRECATED` across `*.go`) + architecture/CI audit

---

## 1. Immediate Tasks
_Tugas prioritas yang memengaruhi keandalan runtime, sinkronisasi CI, atau keamanan/dokumentasi._

- [ ] [.github/workflows/CI.yaml](../.github/workflows/CI.yaml#L31) & [.github/workflows/CI.yaml](../.github/workflows/CI.yaml#L64): Naikkan `matrix.go-version` dari `"1.26.0"` ke `"1.26.10"` agar selaras dengan [go.mod](../go.mod#L3) dan tidak gagal pada `GOTOOLCHAIN: local` (lihat [ADR-007](DECISIONS.md#adr-007-penetapan-baseline-go-12610-dan-sinkronisasi-toolchain-ci)).
- [x] [SECURITY.md](../SECURITY.md): Ganti template default GitHub (`5.1.x` / `4.0.x`) dengan kebijakan resmi dukungan `main`/tag terbaru (`v0.yy.m-dhhmm`), batas tanggung jawab SSRF, dan kanal pelaporan kerentanan (lihat [ADR-009](DECISIONS.md#adr-009-batas-tanggung-jawab-ssrf-dan-kebijakan-dukungan-versi-securitymd)).
- [ ] [messaging/kafka/producer.go](../messaging/kafka/producer.go#L33-L43): Refactor signature `NewKafkaProducer(cfg *kafka.ConfigMap)` agar mengembalikan `(producer.MessageProducer, error)` alih-alih `nil` saat gagal (diizinkan oleh [ADR-010](DECISIONS.md#adr-010-kebijakan-breaking-change-api-untuk-perbaikan-signature-dan-keandalan)).
- [ ] [validation/validator_logging.go](../validation/validator_logging.go#L63-L68): Tambahkan guard `ctx == nil` pada `TraceIDFromContext(ctx)` (atau gunakan `ctxmeta.TraceID(ctx)`) untuk mencegah panic bila context `nil`.
- [ ] [observability/logging/logrus/logger.go](../observability/logging/logrus/logger.go#L282): Perbarui filter nama file legacy `"logrus_adapter.go"` pada `resolveCaller()` ke nama file/paket aktual agar pemanggilan wrapper terlewati dengan akurat.
- [ ] [README.md](../README.md#L125): Perbaiki dokumentasi env var integration test PostgreSQL (`TEST_DATABASE_URL` di README vs `DATABASE_URL` di [pgsql_test.go](../db/postgres/pgsql_test.go#L263)) serta perbarui deskripsi paket & status CI (PostgreSQL/Redis service telah dihapus dari CI per [ADR-008](DECISIONS.md#adr-008-isolasi-pengujian-ci-pada-unit-dan-mock-tests-tanpa-service-dbredis-live)).

---

## 2. Existing Code Annotations (`TODO` / `FIXME`)
_Anotasi yang ditemukan langsung di dalam source code._

- Tidak ditemukan anotasi `TODO`, `FIXME`, `HACK`, `XXX`, `BUG`, atau `DEPRECATED` di seluruh file `.go` (`0 occurrences`).
- Catatan pengecualian linter yang tercatat di source code:
  - `#nosec G704` di [http/client/client.go](../http/client/client.go#L38), [http/client/client.go](../http/client/client.go#L73), dan [messaging/http/producer.go](../messaging/http/producer.go#L91).
  - `//nolint:errcheck` untuk cleanup/encoding di [cache/redis/client.go](../cache/redis/client.go#L46), [messaging/http/producer.go](../messaging/http/producer.go#L104-L105), [messaging/kafka/consumer.go](../messaging/kafka/consumer.go#L37), [observability/logging/logrus/logger.go](../observability/logging/logrus/logger.go#L173-L192), serta file-file test terkait.

---

## 3. Technical Debt & Structural Improvements
_Inisiatif perbaikan arsitektur, ergonomis API, dan tooling jangka menengah._

- [ ] **HTTP Client Configurable Pool & Timeout** ([http/client/client.go](../http/client/client.go#L78-L85)): Tambahkan dukungan konfigurasi `Timeout` dan `http.Transport` (`MaxIdleConns`, `MaxIdleConnsPerHost`, `IdleConnTimeout`) atau factory client non-singleton agar tidak terpaku pada timeout statis `5s`.
- [ ] **Pre-commit Config Alignment** ([.pre-commit-config.yaml](../.pre-commit-config.yaml#L29-L43)): Ubah `-local github.com/PakaiWA/PakaiWA` ke `github.com/PakaiWA/pakaiwa-platform`, dan evaluasi penghapusan hook `zerolog-use-stringer` karena repo memakai `logrus`.
- [ ] **Kafka Producer Logging Consistency** ([messaging/kafka/producer.go](../messaging/kafka/producer.go#L71-L75)): Samakan tipe field `device_id` di `KafkaProducer.Send` menjadi `string(clientJID)` (konsisten dengan `Producer[T].Send` dan `HttpProducer.Send`) dan sederhanakan dead nil-check pada `ctxmeta.LoggerKafka(ctx)`.
- [ ] **Graceful Drain Helper for Fiber** ([http/server/fiber/fiber.go](../http/server/fiber/fiber.go), [runtime/shutdown/signal.go](../runtime/shutdown/signal.go)): Pertimbangkan helper terpadu untuk menghubungkan `shutdown.Wait` dengan `app.ShutdownWithContext(...)`, serta pertimbangkan `signal.Stop` di `WaitForSignal()`.
- [ ] **Prometheus Handler Header & Registry Isolation** ([observability/metrics/prometheus.go](../observability/metrics/prometheus.go#L46-L63)): Evaluasi penyalinan seluruh nilai multi-value header dari `promhttp.Handler()` (`c.Response().Header.Add`) dan registrasi opsional non-global untuk isolasi test/multi-instance.
