# Engineering Specification: Upgrade Go Toolchain to 1.27

**Repository**: `rp-indexer` — backend

**Feature Branch**: `chore/speckit-vtex-cx-1.2.0`

**Created**: 2026-12-11

**Status**: Draft

## Origin Without Product Spec

- Product Spec: none
- Problem: `rp-indexer` is pinned to Go 1.23 across `go.mod`, CI workflows, Docker builds, and the repository constitution, leaving the service on an older Go toolchain instead of Go 1.27.
- Acceptance criteria:
  - `go.mod` declares `go 1.27`, and `go mod tidy` produces no unrelated diff.
  - CI runs on Go `1.27.5`, and `go test ./... -p=1`, `gofmt`, and `go vet` pass.
  - The Docker image builds on the Go 1.27 Alpine builder and the resulting `rp-indexer` binary starts.
  - Any compile errors, `go vet` findings, or deprecated API usages introduced by Go 1.27 are fixed or explicitly justified in this spec.
  - Go dependencies are checked for known vulnerabilities (`govulncheck`), as required by the constitution.
  - Rollback is a clean revert to Go 1.23 with no database schema, Elasticsearch index, or data impact.

## Scope in This Repository

**This repository implements**:
- Updating the `go` directive in `go.mod` from `go 1.23` to `go 1.27` and running `go mod tidy` with no unrelated dependency churn.
- Updating `.github/workflows/ci.yml` to use Go `1.27.5` for both the `test` and `release` jobs, and verifying `gofmt` and `go vet`.
- Updating `docker/Dockerfile` to use an existing `golang:1.27-alpine*` builder image while keeping the `alpine:3.20` runtime stage unless the builder tag requires otherwise.
- Amending `.specify/memory/constitution.md` (`Language & Runtime` line) as a versioned constitution amendment (`1.1.0` → `1.1.1`).
- Recording the upgrade as a new version entry in `WENI-CHANGELOG.md` following its existing format.
- Fixing any compile errors, `go vet` findings, or deprecated API usages surfaced by Go 1.27.
- Running a dependency vulnerability check against `go.mod`.

**Out of scope here**:
- Functional behavior changes to contact indexing, HTTP endpoints, or CLI flags.
- Upgrading Go dependencies beyond what Go 1.27 strictly requires to compile and pass tests.
- Refactoring, renaming, or fixing unrelated lint/constitution items (such as the pre-existing `/metrics` Principle IV follow-up noted in `.specify/memory/constitution.md`).
- Downstream Kubernetes manifest updates in `weni-ai/kubernetes-manifests-platform` (handled automatically by the existing tag-triggered workflows `.github/workflows/build-rp-indexer-push-tag-shared.yaml` and `.github/workflows/build-rp-indexer-push-tag-india-ire.yaml`).

**Depends on**:
- Official Docker Hub `golang:1.27-alpine*` builder image availability.
- GitHub Actions `actions/setup-go@v5` support for Go `1.27.5`.

## Current State

- `go.mod` — declares `go 1.23` on line 44 with direct dependencies including `github.com/lib/pq v1.10.9`, `github.com/olivere/elastic/v7 v7.0.22`, `github.com/go-chi/chi v1.5.5`, `github.com/prometheus/client_golang v1.20.5`, `github.com/sirupsen/logrus v1.8.1`, and `github.com/evalphobia/logrus_sentry v0.4.5`.
- `.github/workflows/ci.yml` — sets `env.go-version: '1.23.x'`, shared by both the `test` job (PostgreSQL 12/13 + Elasticsearch 7.10.1) and the `release` job (`goreleaser/goreleaser-action@v1`).
- `docker/Dockerfile` — uses `FROM golang:1.23-alpine3.20 AS builder` to run `go mod download -x` and `go install -v ./cmd/...`, then copies `/go/bin/` into `FROM alpine:3.20`.
- `.specify/memory/constitution.md` — line 357 states `- **Language & Runtime**: Go 1.23 (go.mod), compiled as a single binary (cmd/rp-indexer/main.go).` (currently Version `1.1.0`).
- `WENI-CHANGELOG.md` — latest entry is `1.2.0`; uses plain-text section headers (`<version>\n----------\n * <entry>`).
- Go source files (`cmd/rp-indexer/main.go`, `indexer.go`, `indexer_test.go`, `server.go`, `metrics.go`) — single-binary indexer service and integration test suite.
- `goreleaser.yml` — builds `./cmd/rp-indexer/main.go` for `windows`, `darwin`, and `linux` (`amd64`) using the Go version installed by the CI `release` job; contains no hardcoded Go version.

## Technical Approach

### Components Affected

| Component | Change | Why |
|-----------|--------|-----|
| `go.mod` (and `go.sum` if required by `go mod tidy`) | modified | Bump `go 1.23` → `go 1.27` and keep module graph tidy |
| `.github/workflows/ci.yml` | modified | Set `go-version: '1.27.5'` for `test` and `release` jobs |
| `docker/Dockerfile` | modified | Update builder base image from `golang:1.23-alpine3.20` to an existing `golang:1.27-alpine*` tag |
| `.specify/memory/constitution.md` | modified | Update `Language & Runtime` to `Go 1.27 (go.mod)` and bump constitution version `1.1.0` → `1.1.1` with Sync Impact Report |
| `WENI-CHANGELOG.md` | modified | Add new release entry (`1.2.1`) recording the Go 1.27 toolchain upgrade |
| `cmd/rp-indexer/main.go`, `indexer.go`, `indexer_test.go`, `server.go`, `metrics.go` | modified only if needed | Fix any compile errors, `go vet` findings, or deprecated API usages introduced by Go 1.27 |

### Flow

1. **Toolchain & Module Update**: Update `go.mod` to `go 1.27` and run `go mod tidy` with Go 1.27.5 to verify no unrelated diff is produced.
2. **Static Analysis & Compilation**: Run `gofmt -l .`, `go vet ./...`, and `go build ./cmd/...` under Go 1.27.5. Fix any Go 1.27 compile errors, vet findings, or newly deprecated API usages in place (or document justification if an upstream dependency constrains it).
3. **Vulnerability Audit**: Run `govulncheck ./...` to verify Go dependencies against known vulnerabilities as required by Constitution Principle II.
4. **Test Execution**: Run `go test ./... -p=1` against PostgreSQL (`elastic_test`) and Elasticsearch `7.10.1` (both locally and in CI across PostgreSQL 12 and 13).
5. **Container Verification**: Update `docker/Dockerfile` builder stage to an existing `golang:1.27-alpine*` tag, build the image, and verify the resulting `/app/rp-indexer` binary starts inside the `alpine:3.20` runtime container (e.g., `./rp-indexer --help` or startup check).
6. **Governance & Release Metadata**: Amend `.specify/memory/constitution.md` (`1.1.0` → `1.1.1`) and add the `1.2.1` entry to `WENI-CHANGELOG.md`.

### Rejected Alternatives

- **Using `go-version: '1.27.x'` in `.github/workflows/ci.yml`**: Rejected because the acceptance criteria explicitly require CI to run on Go `1.27.5` for deterministic toolchain parity.
- **Upgrading the `alpine:3.20` runtime stage in `docker/Dockerfile` proactively**: Rejected to keep the change strictly contained (Principle XII); the runtime stage stays `alpine:3.20` unless the Go 1.27 builder's libc/ABI requires a matching Alpine version.
- **Opportunistically upgrading Go dependencies**: Rejected as out of scope; only minimal dependency adjustments strictly required for Go 1.27 compilation or tests are permitted.

## Contracts

No public interfaces are added, modified, or deprecated by this change.

| Interface | Change | Version impact | Backward compatible |
|-----------|--------|----------------|---------------------|
| CLI flags (`cmd/rp-indexer/main.go`) | unchanged | patch (`1.2.1`) | yes |
| `INDEXER_*` environment variables | unchanged | patch (`1.2.1`) | yes |
| Prometheus `/metrics` endpoint (`server.go`, `metrics.go`) | unchanged | patch (`1.2.1`) | yes |
| Elasticsearch index & alias contract (`contacts/index_settings.json`, `indexer.go`) | unchanged | patch (`1.2.1`) | yes |

**Consumers affected**: None. Operators and downstream deployment pipelines receive a drop-in binary and container image built with Go 1.27.

## Non-Functional Requirements

### Peak Load

The upgraded binary MUST sustain parity with `rp-indexer`'s production peak contact indexing throughput — up to **1,000 contacts/sec over a 15-minute campaign/broadcast burst window** — without throughput degradation or memory regression relative to Go 1.23.

### Observability

Existing structured logging (`github.com/sirupsen/logrus`), Sentry error reporting (`github.com/evalphobia/logrus_sentry`), and Prometheus metrics (`metrics.go`, `server.go`) remain unchanged. No new log fields, secrets, or sensitive personal data are introduced, and existing correlation/context fields remain intact.

### Failure Handling

Existing PostgreSQL (`lib/pq`) and Elasticsearch (`olivere/elastic/v7`) timeouts, bounded retry behavior, atomic index rebuild/alias swaps (`indexer.go`), and idempotent indexing semantics are unchanged. During build and CI, any compile error, `go vet` finding, `gofmt` mismatch, test failure, or vulnerability finding fails the pipeline immediately rather than being silenced.

### Security and Authorization

No new HTTP endpoints, external inputs, or trust boundaries are introduced. Runtime secrets (`INDEXER_DB`, Elasticsearch credentials, `INDEXER_SENTRY_DSN`) continue to be injected exclusively via `INDEXER_*` environment variables. All Go dependencies in `go.mod` MUST be checked for known vulnerabilities using `govulncheck ./...` (Constitution Principle II). The pre-existing `/metrics` authorization follow-up noted in `.specify/memory/constitution.md` is unchanged and remains out of scope for this toolchain upgrade.

## Test Strategy

| Success / acceptance criterion | How this repository proves it |
|--------------------------------|-------------------------------|
| `go.mod` declares `go 1.27`, and `go mod tidy` produces no unrelated diff | Inspect `go.mod` (`go 1.27`), run `go mod tidy`, and verify `git diff go.mod go.sum` contains no unrelated changes |
| CI runs on Go `1.27.5`; `go test ./... -p=1`, `gofmt`, and `go vet` pass | `.github/workflows/ci.yml` pinned to `1.27.5`; run `gofmt -l .` (empty output), `go vet ./...`, and `go test ./... -p=1` locally and in CI |
| Docker image builds on Go 1.27 builder and resulting binary starts | `docker build -f docker/Dockerfile -t rp-indexer:go127-test .` followed by `docker run --rm rp-indexer:go127-test --help` (or equivalent startup invocation) exiting cleanly |
| Any Go 1.27 compile errors, `go vet` findings, or deprecated API usages are fixed or justified | Clean `go build ./...`, `go vet ./...`, and code review of any Go 1.27 deprecation warnings |
| Dependencies are checked for known vulnerabilities | Run `govulncheck ./...` and record results; address or explicitly document any findings |
| Rollback is reverting to Go 1.23 with no schema or data impact | Verified by absence of any SQL, migration, or `contacts/index_settings.json` changes in the diff |

**Flow coverage**: `go test ./... -p=1` executes `indexer_test.go` end-to-end against real PostgreSQL (`elastic_test`) and Elasticsearch `7.10.1`, covering full contact indexing, updates, deletions, and rebuild flows.

**Failure paths covered**: Compile/vet/format checks fail on invalid or deprecated Go 1.27 code; `indexer_test.go` exercises error and edge-case paths; `govulncheck ./...` catches vulnerable dependency call paths; container startup check catches missing shared libraries or broken binary packaging.

**Stubbed at the boundary**: No production resources are touched; `indexer_test.go` runs against isolated local or CI-provisioned PostgreSQL (`elastic_test`) and Elasticsearch `7.10.1` instances.

## Rollout and Rollback

- **Rollout**: Merge via pull request after at least one approved review and a green CI run (`.github/workflows/ci.yml` on Go `1.27.5` with PostgreSQL 12 and 13). Tagging the release (`1.2.1`) triggers `goreleaser` and the existing Docker image build workflows (`build-rp-indexer-push-tag-shared.yaml` / `build-rp-indexer-push-tag-india-ire.yaml`).
- **Rollback**: Revert the PR/commit to restore Go 1.23 across `go.mod`, `.github/workflows/ci.yml`, `docker/Dockerfile`, `.specify/memory/constitution.md`, and `WENI-CHANGELOG.md`, and redeploy the previous container image tag. Because no database schema, Elasticsearch mapping, or public contract changes are introduced, rollback is immediate and lossless.

## Constitution Alignment

| Principle | How this spec complies | Exception + justification |
|-----------|------------------------|---------------------------|
| I. Version Control and Review | Delivered via PR < 2,000 lines with green CI and approved review | none |
| II. Security and Secrets | No secrets committed; `govulncheck ./...` audits `go.mod` dependencies for known vulnerabilities | none |
| IV. Explicit, Scoped Authorization | No endpoints added or modified | Pre-existing `/metrics` gap in `server.go` (already recorded in constitution Sync Impact Report) is intentionally untouched to respect Principle XII (Contained Changes) |
| VIII. Scalability and Peak Load | Declares peak load (1,000 contacts/sec over 15-minute burst window) and requires parity with Go 1.23 | none |
| IX. Backward-Compatible Data Evolution | No schema, migration, or Elasticsearch mapping changes; rollback is lossless | none |
| XII. Contained Changes | Strictly limited to Go 1.27 toolchain upgrade, constitution amendment, and changelog entry | none |
| XIII. Verification Integrity and Flow Testing | Runs real-dependency integration suite (`go test ./... -p=1`), `gofmt`, `go vet`, `govulncheck`, and Docker build/start verification | none |
| XIV. Versioned Contracts | Public interfaces unchanged; release versioned as SemVer patch (`1.2.1`) | none |
| XV. Specification Traceability | Opens with exact `## Origin Without Product Spec` format required by constitution | none |
| XVII. Commit Messages | Commits will follow Conventional Commits (`chore:`, `docs:`, `fix:`) and remain atomic | none |
| XVIII. Changelog Maintenance | Records the upgrade in `WENI-CHANGELOG.md` under `1.2.1` | none |
| Governance (Constitution Amendment) | Updates `Language & Runtime` to `Go 1.27 (go.mod)` as version `1.1.1` (PATCH) with Sync Impact Report in the PR | none |

## Implementation Decisions

- **CI Go version pin**: Set `env.go-version: '1.27.5'` in `.github/workflows/ci.yml` (rather than `1.27.x`) to match the acceptance criterion exactly and guarantee reproducible CI runs.
- **Docker builder tag**: Use `golang:1.27-alpine3.20` if published on Docker Hub, or the closest existing `golang:1.27-alpine3.x` tag verified during implementation; keep the runtime stage at `alpine:3.20` unless binary compatibility requires matching the builder's Alpine version.
- **Changelog version**: Record the release as `1.2.1` in `WENI-CHANGELOG.md` (SemVer PATCH, since no user-facing features or breaking contract changes are introduced).
- **Constitution amendment version**: Bump `.specify/memory/constitution.md` from `1.1.0` to `1.1.1` (PATCH), since updating the pinned Go version in `Technology Stack & Architecture Constraints` does not add, remove, or redefine a principle.
- **Vulnerability scanner**: Use `govulncheck ./...` (official Go vulnerability checker) to satisfy the Constitution Principle II dependency vulnerability check.
