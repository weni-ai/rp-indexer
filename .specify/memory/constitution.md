<!--
Sync Impact Report:
- Version change: 1.0.0 → 1.1.0
- Modified principles: IV. Explicit, Scoped Authorization (restored the base backend exception rule: open endpoints MUST use a dedicated, named permission instead of a network-boundary-only exemption; example reworded as a MUST on the `/metrics` verb set)
- Added sections: none
- Removed sections: none
- Follow-up TODOs: Constitution Check gap in code (not a constitution change): `server.go` registers `/metrics` via `r.Handle`, which accepts all HTTP methods and has no dedicated named permission; it does not yet comply with Principle IV.

Provenance:
- Source: weni-ai/vtex-cx-engineering-constitutions (main)
- Domains: backend
-->

# rp-indexer Constitution

## Core Principles

### I. Version Control and Review

All code MUST enter the `main` branch through a pull request. A merge MUST require
at least one approved review and a green CI run (`.github/workflows/ci.yml`).
Direct pushes to `main` MUST be blocked via platform branch protection. Pull
requests MUST stay below 2,000 changed lines (additions plus deletions),
excluding machine-generated artifacts; larger changes MUST be split into smaller,
reviewable pull requests (stacked or sequential), each leaving `main` in a
working state.

**Rationale:** The policy is only real when enforced by the platform, not by
trust. Peer review and a protected main branch keep history auditable and prevent
unreviewed changes from reaching production. Keeping pull requests under 2,000
changed lines preserves both human and automated review quality, avoids silent
skips from diff-size limits, reduces merge conflicts, and makes regressions
easier to isolate and revert.

### II. Security and Secrets

Secrets (such as `INDEXER_DB` credentials, Elasticsearch credentials, and
`INDEXER_SENTRY_DSN`) MUST never be committed to the repository. Secrets MUST be
provided by an external secrets manager and injected at runtime via environment
variables (`INDEXER_*`). Access to PostgreSQL and Elasticsearch MUST follow
least privilege by default. Go dependencies in `go.mod` MUST come only from
trusted sources and MUST be checked for known vulnerabilities.

**Rationale:** Leaked credentials and untrusted dependencies are among the most
common and most damaging breaches; prevention is far cheaper than remediation.

### III. Never Trust External Inputs

Everything that reaches the service from outside — HTTP requests, configuration
overrides, database records from external producers, or third-party responses —
MUST be treated as potentially malicious, incomplete, or incorrect until
rigorously validated. Every external input MUST be validated for type, format,
range, and business rules at the boundary before use, and MUST NOT be
interpolated directly into SQL queries, Elasticsearch queries, commands, file
paths, or unvalidated outbound URLs. Inbound callbacks, webhooks, and tokens
MUST be verified for authenticity, expiry, and replay protection before any side
effect, using server-fixed algorithms and constant-time secret comparison.
Authorization MUST be enforced on the server for every request, regardless of
any check already performed by a caller.

**Rationale:** External producers and callers run outside the service's control
and can be inspected, modified, replayed, or bypassed. Validating inputs,
parameterizing queries and outbound targets, and verifying cryptographic
authenticity before side effects prevent injection, SSRF, replay, and
privilege-escalation attacks.

### IV. Explicit, Scoped Authorization

Every HTTP endpoint MUST declare an explicit permission that verifies the caller
is allowed to perform that action on that specific resource — identity alone
MUST NOT be treated as authorization. Access MUST be denied by default: an
endpoint that declares no permission MUST be rejected rather than left open.
Endpoints MUST expose only the HTTP methods required by their contract (for
example, the `/metrics` route registered in `server.go` MUST answer only the
scrape method). In the rare case an endpoint must be reachable without an
authenticated user (such as internal Prometheus scraping on `/metrics`), it MUST
use a permission dedicated to that endpoint, named for the reason it is open and
implementing the check that replaces user identity (such as a network-restricted
scrape token), and the justification MUST be recorded in the engineering spec.

Every read, write, and related-resource reference on a scoped entity MUST
enforce the caller's scope boundary in the data access layer; an omitted or
empty filter MUST NOT widen a query across scopes, and server-owned ownership or
role fields MUST NOT be writable from external input. Background workers and
indexing loops MUST re-verify scope and current state from the authoritative
database rather than trusting stale or external payloads blindly.

**Rationale:** Explicit permissions, closed HTTP verbs, data-layer scope
predicates, and worker re-verification ensure tenant and operational isolation
hold across every entry point.

### V. Observability and Diagnosable Errors

Logs emitted through `logrus` MUST be structured and MUST never contain secrets
or sensitive personal data (names, e-mail addresses, phone numbers, or
government identifiers). Errors MUST be traceable across components through
correlation or trace identifiers. Errors MUST NOT be silently swallowed; caught
failures MUST either be handled explicitly as part of expected control flow or
recorded with structured context and Prometheus error counters (`metrics.go`).

Every error reported to Sentry (`logrus_sentry`) MUST carry enough context to be
located and filtered without reproducing it: at minimum the project identifier,
account identifier, user identifier, and correlation identifier where applicable
to the operation. Those identifiers MUST be opaque, and sensitive personal data
MUST NOT be attached to an error report under any circumstance.

**Rationale:** Structured, privacy-safe telemetry makes incidents diagnosable
without creating data-exposure risks, forbidding silent error handlers prevents
failures from disappearing without a trace, and opaque identifiers enable
filtering in error tracking without leaking personal data.

### VI. Fail Gracefully and Predictably

Every external dependency — PostgreSQL (`lib/pq`) and Elasticsearch
(`olivere/elastic/v7`) — will eventually fail. Calls to external dependencies
MUST have explicit timeouts and MUST NOT block indefinitely. Multi-step writes
or index lifecycle operations (such as index rebuilds and alias swaps in
`indexer.go`) that must succeed or fail together MUST run atomically so a
partial failure cannot leave persisted state inconsistent or trigger premature
external side effects. Failures MUST be handled explicitly and surfaced as
consistent, well-defined errors — never as unhandled panics or leaked internal
details.

**Rationale:** Failure is a certainty, not an edge case. Timeouts, atomic writes
and alias swaps, and predictable error boundaries keep partial outages contained
and observable instead of corrupting state or exposing internals.

### VII. Bounded Retry Over REST

When data is propagated between services over a REST/HTTP call (including
Elasticsearch REST API calls), a transient failure MUST be retried rather than
dropped. A retry MUST be attempted only when the failure could plausibly succeed
on another attempt — a connection error, a request timeout, an HTTP 5xx, or an
HTTP 429 — and MUST NOT be attempted on a 4xx that reflects a defect in the
request itself. A retry MUST only be applied to an operation that is idempotent
or protected by a deduplication key; when the operation is neither, it MUST be
made idempotent rather than left without retry. Every retry policy MUST define a
maximum number of attempts and a backoff strategy; unbounded retry MUST NOT be
used. When attempts are exhausted, the failure MUST be logged and MUST remain
recoverable — it MUST NOT be silently discarded.

**Rationale:** Transient failures are common across network boundaries; bounded,
idempotent retries allow services to converge without amplifying load during
degradation or silently losing data.

### VIII. Scalability and Peak Load

The service MUST be stateless so that operational state that outlives a single
cycle lives in external stores (PostgreSQL and Elasticsearch) rather than local
disk or unrecoverable in-memory state. The peak load `rp-indexer` is expected to
sustain (such as peak contact write/indexing throughput) MUST be declared in its
engineering spec, stated as peak and not as average.

Collection queries (such as reading from `contacts_contact`) MUST be bounded
through explicit batch limits or pagination and indexed on hot scope and filter
paths; N+1 query loops and spawning OS processes inside request or loop handlers
MUST NOT be introduced. Long-running bulk synchronizations or index rebuilds
(`--rebuild`) SHOULD execute asynchronously and idempotently. Any shared cache
keys for scoped data MUST include the scope identifier (and actor identifier
when actor-specific), define an explicit TTL, and be invalidated or versioned by
every write path that mutates the underlying data.

**Rationale:** Capacity is a design input, not something to discover during an
incident. Statelessness, declared peak targets, bounded batch queries, and
properly isolated caches keep the service predictable under peak load.

### IX. Backward-Compatible Data Evolution

Schema changes, Elasticsearch index settings/mapping changes
(`contacts/index_settings.json`), and data migrations MUST be committed with the
code that requires them and MUST remain backward-compatible with the currently
deployed application version so a rollout can be safely rolled back without data
loss or downtime. Destructive changes — such as dropping, renaming, or
tightening a field or column still read or written by live instances — MUST
follow an expand-and-contract sequence across separate deployments unless
downtime is explicitly approved in the engineering spec.

**Rationale:** Application instances, database schemas, and Elasticsearch
indexes rarely switch atomically during deploys or rollbacks. Backward
compatibility guarantees safe rollbacks without breaking production traffic.

### X. Code Clarity, Explicitness, and Language

All code, identifiers, comments, and technical documentation MUST be written in
English; domain-specific terms or acronyms that only carry meaning in their
original language MAY remain untranslated. Code MUST prioritize clarity over
brevity or cleverness so that what happens is evident where it is written.
Comments MUST explain *why* a non-obvious decision was made — the constraint,
trade-off, or external quirk behind it — and MUST NOT restate *what* the code
already expresses; code that needs a comment to explain what it does SHOULD be
rewritten to say it directly. Dead branches and commented-out code MUST NOT be
committed.

Hidden side effects and implicit control flow MUST NOT be introduced to save
lines. Any literal that carries domain or operational meaning — a threshold, a
batch size, a poll interval, a timeout, a retry count — MUST be a named constant
rather than an inline value; literals that carry no meaning beyond their own
value, such as an index of `0` or an increment of `1`, are exempt.

**Rationale:** A shared language, self-explanatory control flow, and named
operational constants let any engineer read, review, and audit behavior at the
call site without hidden context or stale comments.

### XI. Proportional Design

Every change MUST use the simplest design that satisfies the current
specification within the repository's established architecture. Abstractions,
indirection layers, extension points, or configuration flags MUST NOT be
introduced for hypothetical future needs when only a single concrete use case
exists, unless required by an architectural boundary of the project. Every
decision encoded in code or configuration — a business rule, a shared default,
an environment value — MUST have a single source of truth within the repository,
whereas incidental duplication MAY remain local when extracting it would create
premature coupling. Root causes MUST be fixed rather than masked with
workarounds, and redundant checks SHOULD NOT repeat invariants already enforced
by types, schemas, or an upstream boundary.

**Rationale:** Speculative abstractions, pass-through wrappers, and redundant
defensive checks add cognitive and maintenance cost without solving a real
problem today. Single sources of truth prevent drift while keeping coupling low.

### XII. Contained Changes

A change MUST be limited to the context it was asked to address. Refactoring,
renaming, reformatting, or behavior adjustments outside that context MUST NOT
ride along; each belongs to its own change. This principle governs the scope of
a change as a whole; the requirement that each commit be atomic governs how that
change is divided internally, and a change that stays within scope MAY still
span several commits.

**Rationale:** A change that reaches beyond its stated scope hides the intended
fix inside unrelated edits, increases review cost, and turns reverts into a
choice between losing the fix and keeping an unrelated regression.

### XIII. Verification Integrity and Flow Testing

Automated checks and tests MUST verify real behavior and MUST fail when the
behavior, contract, or guard they cover regresses. A test MUST NOT mock, stub,
or bypass the subject, permission, filter, or boundary contract it claims to
prove. Automated unit test suites that run on every change MUST be deterministic
and hermetic: external networks, third-party APIs, and shared infrastructure
outside the test harness MUST be stubbed or isolated at the boundary rather than
called live. Test suites that intentionally exercise real dependencies
(integration tests against PostgreSQL `elastic_test` and Elasticsearch in
`indexer_test.go`) MAY reach them when labeled as such, run in a dedicated test
stage separate from production, and never target production resources. Failing
checks, lint rules, type checks, or coverage gates MUST NOT be silenced or
skipped without an explicit justification.

Every flow MUST have at least one test covering the complete use case through
its real entry point, authorization (where applicable), and persistence layer,
from input to resulting effect. Isolated unit tests SHOULD be used for edge
cases and input variations, but MUST NOT be the only coverage a flow has. Every
flow MUST cover its success path, failure paths, and (where restricted by role
or scope) refusal paths proving unauthorized or cross-scope requests are
rejected and leave persisted state unchanged.

**Rationale:** A green suite that mocks away the mechanism under test or skips
full-flow coverage creates false confidence. Combining hermetic unit tests with
labeled, real-dependency flow tests proves both edge-case logic and end-to-end
wiring.

### XIV. Versioned Contracts

Any change to a public interface — CLI flags, `INDEXER_*` environment variables,
Prometheus metric names/labels, or Elasticsearch index document/alias contracts
— MUST be versioned following SemVer. Changes MUST be backward compatible or
ship with an announced deprecation path. Silent breaking changes MUST NOT be
introduced.

**Rationale:** Downstream consumers, dashboards, and deployment pipelines depend
on stable contracts; explicit versioning and deprecation give them a predictable
path to adapt without outages.

### XV. Specification Traceability

An engineering spec either derives from a product spec or originates in
engineering. Both are regular paths of the process; neither requires a
justification, and either may follow the full or the lite cycle.

When the change has a product spec, the engineering spec MUST derive from
exactly one approved product spec and MUST reference it through an immutable,
pinned version (commit or tag) — a mutable URL or ID alone MUST NOT be used. The
product spec MUST exist and be tagged before its engineering spec is created. An
engineering spec MUST NOT redefine the "what" it inherits: problem, scope,
success criteria, and binding decisions belong to the product spec. A technical
architecture document SHOULD be produced for non-trivial features; when it
exists it MUST be linked from the engineering spec, also pinned by commit/tag,
but its absence MUST NOT block the engineering spec.

An engineering spec derived from a product spec MUST open with an inheritance
section in exactly this format:

```markdown
## Inheritance from Product Spec
- Product Spec: <title> — <URL>
- Pinned version: <commit/tag>
- Architecture doc: <none | URL + commit/tag>
- Inherited binding decisions: <short list>
- Scope of this spec: <slice implemented by this repo>
- Divergences: <none | link to amendment>
```

An engineering spec without a product spec states its own "what" and MUST open
with an origin section in exactly this format:

```markdown
## Origin Without Product Spec
- Product Spec: none
- Problem: <what is wrong or missing, in one or two sentences>
- Acceptance criteria: <observable outcomes that prove the change is done>
```

**Rationale:** Traceability from intent to technical execution keeps decisions
auditable and guarantees every team implements the exact pinned version of a
feature, while keeping the format uniform and machine-checkable.

### XVI. No Silent Divergence

When a technical need contradicts something inherited from the product spec —
scope, success criteria, or a binding decision — the divergence MUST NOT be
implemented silently in code. It MUST be raised as an amendment in the product
repository and recorded in the `Divergences` field of the engineering spec's
inheritance section, linking to that amendment. Once the amendment is approved
and produces a new tag, the engineering spec's `Pinned version` MUST be updated
to it. A technical difference that contradicts nothing inherited is not a
divergence but an implementation decision, and MUST live in the engineering spec.
This principle applies only to engineering specs derived from a product spec.

**Rationale:** In a federated model where the product spec is the single source
of truth, forcing divergences through amendments keeps the spec authoritative
and every decision traceable.

### XVII. Commit Messages

Commits MUST follow Conventional Commits format: `<type>: <description>`.
Allowed types: `feat`, `fix`, `docs`, `refactor`, `test`, `chore`. The
description MUST be imperative, specific, and no longer than 50 characters.
Commits MUST be atomic: one logical change per commit.

**Rationale:** Conventional commits enable automated changelog generation and
semantic versioning. Atomic commits simplify bisecting, reverting, and reviewing.

### XVIII. Changelog Maintenance

User-facing and release changes MUST be recorded in the repository changelog
(`WENI-CHANGELOG.md` / `CHANGELOG.md`) following Keep a Changelog format under
the appropriate category (`Added`, `Changed`, `Deprecated`, `Removed`, `Fixed`,
`Security`). Version bumps and GoReleaser tags (`goreleaser.yml`) MUST follow
SemVer.

**Rationale:** A well-maintained changelog communicates impact to operators and
consumers and serves as release documentation aligned with SemVer expectations.

## Technology Stack & Architecture Constraints

- **Language & Runtime**: Go 1.23 (`go.mod`), compiled as a single binary
  (`cmd/rp-indexer/main.go`).
- **Data Stores**: PostgreSQL (`github.com/lib/pq`) as the authoritative source
  (`contacts_contact`) and Elasticsearch 7 (`github.com/olivere/elastic/v7`) as
  the search index target (`contacts/index_settings.json`).
- **Configuration**: Tiered configuration via `github.com/nyaruka/ezconf`
  (`indexer.toml` → `INDEXER_*` environment variables → CLI flags). Runtime
  deployments SHOULD configure secrets exclusively via environment variables.
- **Observability**: Structured logging via `github.com/sirupsen/logrus`, error
  reporting via `github.com/evalphobia/logrus_sentry`, and Prometheus metrics
  exposed via `github.com/go-chi/chi` and `github.com/prometheus/client_golang`
  (`server.go`, `metrics.go`).
- **Packaging & Release**: Containerized via `docker/Dockerfile` and released
  via `goreleaser.yml` and GitHub Actions workflows.

## Development Workflow & Quality Gates

- **CI Pipeline**: `.github/workflows/ci.yml` runs `go test -p=1
  -coverprofile=coverage.text -covermode=atomic ./...` against PostgreSQL (12,
  13) and Elasticsearch 7.10.1. All checks MUST pass before merge.
- **Local Verification**: Run `go test ./... -p=1` against a local `elastic_test`
  PostgreSQL database and Elasticsearch instance before opening a PR.
- **Spec-Driven Delivery**: Feature plans MUST include a Constitution Check
  verifying compliance with all `MUST` principles in this document.

## Governance

This constitution supersedes all other local practices in `rp-indexer`. Any
amendment MUST be proposed via pull request with documentation of the change,
rationale, and migration plan where applicable, and requires approval before
merging.

Versioning follows SemVer:
- **MAJOR**: Removal or incompatible redefinition of an existing principle.
- **MINOR**: Addition of a new principle or section, or material expansion of
  guidance.
- **PATCH**: Clarifications, wording fixes, or non-semantic refinements.

All pull requests, code reviews, and implementation plans MUST verify compliance
with this constitution (via Constitution Check in plans). `/speckit.analyze`
treats any conflict with a `MUST` principle as `CRITICAL`.

**Version**: 1.1.0 | **Ratified**: 2026-12-11 | **Last Amended**: 2026-12-11
