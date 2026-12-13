# AGENTS.md — PakaiWA Platform

Panduan cepat bagi AI agent dan developer yang bekerja di repositori **`github.com/PakaiWA/pakaiwa-platform`**.

---

## 1. Project Identity & Baseline Memory
`pakaiwa-platform` adalah **Shared Core Library** Go untuk seluruh microservice ekosistem PakaiWA (API Gateway, WhatsApp Engine, Webhook Worker). Repositori ini tidak memiliki binary/entrypoint `cmd/` sendiri dan diimpor oleh service downstream melalui `go.mod`.

Seluruh baseline arsitektur, peta modul, keputusan ADR, dan hutang teknis berada di dalam direktori `.context/`:
- **Peta Navigasi Kode**: [.context/CODEBASE_MAP.md](.context/CODEBASE_MAP.md)
- **Arsitektur & Alur Data**: [.context/ARCHITECTURE.md](.context/ARCHITECTURE.md)
- **Konteks Domain & Batasan Sistem**: [.context/PROJECT_CONTEXT.md](.context/PROJECT_CONTEXT.md)
- **Architecture Decision Records (Append-Only)**: [.context/DECISIONS.md](.context/DECISIONS.md)
- **Inventaris TODO & Technical Debt**: [.context/TODO.md](.context/TODO.md)

> **Aturan Pemeliharaan Konteks**: Saat membuat perubahan arsitektural atau keputusan desain baru, catat ADR baru secara *append-only* di [.context/DECISIONS.md](.context/DECISIONS.md) dan perbarui dokumen terkait di direktori `.context/` tanpa mengubah catatan ADR lama.

---

## 2. Environment, Toolchain & Verification Commands

### Prasyarat Runtime
- **Go Baseline**: Go `1.26.10` ([go.mod](go.mod); lihat ADR-007 di [.context/DECISIONS.md](.context/DECISIONS.md#adr-007-penetapan-baseline-go-12610-dan-sinkronisasi-toolchain-ci)).
- **CGO / Native Dependency**: `messaging/kafka` menggunakan `confluent-kafka-go/v2` (`librdkafka`) sehingga memerlukan CGO aktif (`CGO_ENABLED=1`) dan C toolchain saat kompilasi/testing.

### Perintah Verifikasi ([Makefile](Makefile))
- `make test` — Menjalankan unit/mock test semua paket (`go test -v ./...`).
- `make test-short` — Menjalankan suite test singkat (`go test -short ./...`).
- `make test-race` — Menjalankan test dengan race detector (`go test -race ./...`).
- `make test-coverage` — Menjalankan `-race` + coverage (`coverage.out`, `coverage.html`).
- `make lint` — Menjalankan `golangci-lint run --timeout=5m` dengan konfigurasi [.golangci.yml](.golangci.yml).
- `make vet` — Menjalankan `go vet ./...`.
- `make ci` — Menjalankan `deps`, `vet`, `lint`, dan `test-coverage` sekaligus.
- Pemeriksaan keamanan/statis lokal (lihat [.pre-commit-config.yaml](.pre-commit-config.yaml)): `govulncheck ./...`, `staticcheck ./...`, `gosec ./...`.

> **Catatan Integration Test (ADR-008)**: Service container PostgreSQL dan Redis tidak berjalan di GitHub Actions CI. Test integrasi live dilewati otomatis kecuali environment variable berikut diset di lokal:
> - PostgreSQL ([db/postgres/pgsql_test.go](db/postgres/pgsql_test.go)): `DATABASE_URL`
> - Redis ([cache/redis/client_test.go](cache/redis/client_test.go)): `TEST_REDIS_URL`, `TEST_REDIS_URL_WITH_AUTH`, `TEST_REDIS_PASSWORD`

---

## 3. Coding Conventions & Runtime Safety

- **Fail-Fast Init Only**: Gunakan `errors.Must` ([errors/panic.go](errors/panic.go)) hanya pada tahap startup/inisialisasi yang tidak dapat dipulihkan, bukan pada alur penanganan request runtime.
- **Observability & Context**:
  - Gunakan domain-scoped logger via `ctxmeta.LoggerApp/DB/HTTP/Kafka/WA(ctx)` ([observability/logging/ctxmeta/logger.go](observability/logging/ctxmeta/logger.go)) yang memformat output JSON deterministik lewat `OrderedJSONFormatter`.
  - Pertahankan propagasi `trace_id` string ringan di `ctxmeta`; integrasi OpenTelemetry/W3C ditangani di layer service atau Grafana Alloy (ADR-011).
  - Jangan membocorkan kredensial ke log/JSON: selalu sematkan tag struct `json:"-"` pada field rahasia (seperti `Config.Password` di [cache/redis/client.go](cache/redis/client.go)).
- **Messaging & Fault Tolerance**:
  - Abstraksikan transport via `messaging/producer.MessageProducer` dan `messaging/event.Event`.
  - Pertahankan metadata routing perangkat WhatsApp (`clientJID` -> header Kafka `device_id` dan header HTTP `X-Device-ID`).
  - Penanganan retry/DLQ Kafka berada di level cluster/topik Kafka (ADR-002); jangan menambahkan local DB buffer queue di pustaka ini.
  - Saat mengirim HTTP response di luar `http/client`, pastikan `resp.Body` di-drain (`io.Copy(io.Discard, ...)`) dan ditutup seperti pola di [messaging/http/producer.go](messaging/http/producer.go).
- **SSRF Boundary (ADR-009)**: `messaging/http` hanya memvalidasi skema `http`/`https`. Validasi IP private/loopback/CIDR untuk URL eksternal harus ditegakkan oleh service pemanggil.
- **Breaking Changes (ADR-010)**: Perubahan signature API publik yang bersifat breaking diperbolehkan untuk perbaikan keandalan/keidiomatikan Go dengan koordinasi pembaruan dependensi di service downstream.
- **Linter & Alignment**: Perhatikan aturan `govet` (`enable-all`, termasuk `fieldalignment`), `errcheck` (`check-type-assertions`, `check-blank`), `revive`, `gocritic`, `prealloc`, `unconvert`, `unparam`, dan `misspell` di [.golangci.yml](.golangci.yml).

---

## 4. Delivery, Release & Agent Skills

- **Commit Standard**: Gunakan Conventional Commits (`feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`).
- **Auto-Tagging CI (ADR-005)**: Setiap perubahan signifikan di `main` (selain `*_test.go` dan `*.yml`/`*.yaml`) akan diberi tag otomatis format `v0.yy.m-dhhmm` zona waktu `Asia/Jakarta` oleh [.github/workflows/CI.yaml](.github/workflows/CI.yaml).
- **Kebijakan Support (ADR-009)**: Dukungan keamanan hanya mencakup branch `main` dan tag rilis terbaru.
- **Skill Workspace yang Tersedia**:
  - `ka-context`: Pemutakhiran baseline arsitektur di direktori `.context/` dan `AGENTS.md`.
  - `ka-review`: Code review kualitas & keamanan Go sebelum merge.
  - `ka-git-commit`: Pembuatan atomic Conventional Commits.
  - `ka-pr`: Pembuatan Pull Request sesuai standar repositori.
