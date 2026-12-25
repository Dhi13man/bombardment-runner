# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## [1.0.8] - 2026-12-25

### Security

- Updated `github.com/klauspost/compress` from 1.18.7 to 1.20.5 in `app/` (#114). Versions before 1.20.2 can panic on a crafted zstd frame (GO-2026-6865), which the Parquet parser can meet in an input file. Ships in all release binaries.

### Changed

- Bumped `github.com/parquet-go/parquet-go` from 0.32.0 to 0.33.0 and `github.com/gin-contrib/cors` from 1.7.9 to 1.7.11 (#114), and `go.opentelemetry.io/otel` from 1.45.0 to 1.47.0 (#111).
- Refreshed the frontend toolchain that builds the bundled Web UI (#115).
- Docker images build with `golang:1.26.11-alpine` (#113). Release binaries still build with Go 1.26.10 from `app/go.mod`.

## [1.0.7] - 2026-11-12

### Changed

- Bumped `github.com/xuri/excelize/v2` from 2.11.0 to 2.11.1 in `app/` (#109); ships in all release binaries. Go toolchain remains 1.26.10.

## [1.0.6] - 2026-11-02

### Changed

- Raised the Go toolchain to 1.26.10 (`app/`, `bench/`, Dockerfile builder `golang:1.26.10-alpine`, release packaging) because `google.golang.org/grpc` 1.85.0 requires Go 1.26.
- Bumped app dependencies from Dependabot #104: grpc 1.85.0, `gin-contrib/cors` 1.7.9, `uptrace/bun` (+ pgdialect, pgdriver) 1.3.0; bench grpc 1.85.0 (#102).
- Switched the Bun query hook from deprecated `AddQueryHook` to `WithQueryHook`.

## [1.0.5] - 2026-10-07

### Changed

- Migrated the Web UI styling to Tailwind CSS v4 (#96): `tailwindcss` 3.4 → 4.3.3 with `@tailwindcss/cli`, CSS-first configuration in `base.css` replacing `tailwind.config.js`, and the CSS bundle budget raised to 56KB. The rebuilt CSS is baked into the GitHub Release archives via `package-release.sh` (`npm run build` → `build:css`).

## [1.0.4] - 2026-09-06

### Changed

- Bumped Preact (and related frontend deps from Dependabot frontend group #82) baked into the release Web UI via `package-release.sh`.
- Overrode transitive `nanoid` to 3.3.18 in `app/` (#86) for CVE-2026-73086 / CVE-2026-67213 / CVE-2026-67214.
- Pinned Dockerfile Go builder image to `golang:1.25.14-alpine` (#80). Runtime image remains `alpine:3.24`; release archives still use setup-go + `go.mod`.
- Dev/bench dependency refreshes (#81, #84).

## [1.0.3] - 2026-08-30

### Security

- Updated `github.com/quic-go/quic-go` from 0.59.0 to 0.59.1 (CVE-2026-40898: HTTP/3 QPACK trailer expansion memory exhaustion).
- Updated `google.golang.org/grpc` from 1.82.1 to 1.83.2 (reject requests missing `:authority`/Host, xDS RBAC matcher fixes, HTTP/2 control-frame flood throttling).

### Changed

- Bumped application Go dependencies (#78): `github.com/gin-gonic/gin` 1.10.1 → 1.12.0, `github.com/gin-contrib/cors` 1.7.6 → 1.7.7, `github.com/parquet-go/parquet-go` 0.29.0 → 0.32.0, `github.com/spf13/cobra` 1.8.1 → 1.10.2, `github.com/swaggo/gin-swagger` 1.6.0 → 1.6.1, `github.com/swaggo/swag` 1.16.4 → 1.16.6, `go.uber.org/zap` 1.27.0 → 1.28.0, `google.golang.org/protobuf` 1.36.11 → 1.36.12.
- Bumped the Node.js 22 Alpine frontend image digest from `16e22a5` to `c610fcd` (#76).

## [1.0.0] - 2026-03-21

### Added

- **Landing site**: Full redesign of bombardment.work with Clinical-Glass aesthetic, dark-first responsive design, and self-hosted fonts.
- **Theme toggle**: Manual dark/light switch with FOUC prevention, localStorage persistence, and OS preference sync.
- **Release binaries**: First GitHub release with pre-built binaries for Linux (amd64/arm64), macOS (Intel/Apple Silicon), and Windows (amd64/arm64).
- Dark-mode screenshots for all 5 Web UI workflow steps.
- WebP image format with PNG fallback for all screenshots.
- OG/Twitter meta tags, structured data, privacy policy, and sitemap.

### Changed

- Landing page hero consolidated: removed comparison section, moved stats strip into hero, added pipeline benefits list.
- All theme CSS uses `data-theme` attribute as single source of truth (eliminated ~120 lines of duplicated `@media prefers-color-scheme` blocks).
- Nav items reordered to match page flow: How It Works, Get Started, Features, GitHub.
- README rewritten for v1.0.0 with download quick start, platform matrix, and website link.

## [0.5.0] - 2025-03-12

### Added

- `.gitattributes` enforcing LF line endings to prevent CRLF drift on Windows/WSL.
- Shared `ContainsPathTraversal` utility replacing 3 independent traversal checks.
- Shared `mapRawStream` helper deduplicating `CreateParsedDataStream` across CSV/JSON parsers.
- Buffered `countedChannel` allowing parser read-ahead while batch processor works.
- Sampled `SetTotal` updates (every 100 rows) reducing atomic store overhead on hot path.

### Fixed

- Removed redundant `os.MkdirAll` in controller (already handled by `file_utils.go`).
- Removed unused JS validation sub-objects (`source`, `transform`, `target`, `driver`).
- Removed redundant `init()` logger setup in same-package test files.

## [0.4.0] - 2025-03-12

### Added

- **Security**: Path traversal prevention with UUID-based filenames for uploads.
- **Security**: XSS prevention via `escapeHtml()` applied to all user-controlled content in web UI.
- **Security**: Server-side input validation for batch_size, URLs, file source, and storage path.
- **Security**: Security headers (X-Content-Type-Options, X-Frame-Options, Referrer-Policy, Permissions-Policy).
- **Security**: Configurable CORS via `CORS_ORIGINS` environment variable.
- **Security**: HTTP server timeouts (read 30s, write 120s, idle 120s, header 10s).
- **Security**: Dockerfile runs as non-root user (`appuser`) with health check.
- Panic recovery in async bombardment goroutine to prevent silent goroutine death.
- Comprehensive test suite across controllers, batching, parsing, load balancing, and transforming.

### Fixed

- Parser constructors (`NewCsvParser`, `NewJsonParser`) now return errors instead of calling `zap.Fatal()` which killed the entire server on bad input.
- Variable shadowing bug in `file_utils.go` where error variables were silently overwritten.
- Empty URL list panic in load balancer (validate before `rand.IntN(0)`).
- Response time measurement now covers end-to-end (transform + HTTP) instead of transform-only.
- Double timeout removed in REST client (`context.WithTimeout` duplicated `http.Client.Timeout`).
- Explicit `Accept-Encoding` header removed (bypassed Go's automatic decompression).
- Job model table name fixed from `customers` to `jobs`.
- CLI error handling improved with `os.Exit(1)` instead of silent return.

### Changed

- Buffered response channel in batch processor to prevent goroutine backpressure.
- Pre-allocated batch slice capacity for reduced allocations.
- CSV flush batching every 100 rows instead of per-row for reduced syscall overhead.
- `docker-compose.yml` resource limits (2 CPU, 1G RAM), `no-new-privileges`, JSON log rotation.

## [0.3.0] - 2025-03-12

### Added

- README rewritten with Mermaid architecture diagrams and strategy overview.
- CI workflow with lint, test, and Docker build checks.
- Docker networking fix for container-to-host communication.

## [0.2.0] - 2025-03-11

### Added

- Job history view with sidebar navigation in web UI.
- Real-time job progress polling after submission.
- Async job management with progress tracking API (`GET /v1/bombardment/{id}`).
- JSON file parser strategy.
- Random load balancer strategy.
- Comprehensive unit and integration tests for all strategies.
- Total rows tracking for accurate progress percentage.
- Safe type assertion for channel response preventing panics.

### Changed

- Removed deprecated `bombardment_runner/` Buffalo framework directory.

## [0.1.0] - 2025-03-11

### Added

- Initial open source release with MIT license and contributing guide.
- Multi-stage Dockerfile and docker-compose for containerized deployment.
- Makefile with common development tasks.
- Cobra CLI with full feature access from the command line.
- Gin HTTP server with Swagger API documentation.
- Web UI with multi-step wizard for configuring bombardment jobs.
- CSV file parser with streaming channel-based processing.
- JSONata transformer strategy for request shaping.
- Round-robin load balancer strategy.
- REST client channel with connection pooling and configurable timeouts.
- Concurrent batch processor with configurable batch sizes.
- Optional CSV response capture with status codes, timestamps, and response times.
