# Changelog

All notable changes follow Keep a Changelog. This module uses semantic
versioning once released.

## Unreleased

### Documentation

- Clarify tenant intent versus authorization, propagation/carrier ownership,
  namespace key custody and framing, callback error/panic policy, group and
  administrative lifetimes, and PostgreSQL commit/cleanup boundaries in source
  contracts and narrowly affected guidance.

### Changed

- Run CI with this repository's own `scripts/check.sh` and standard tools
  pinned in `tools/go.mod`: `go vet`, race-enabled tests, glippy, govulncheck,
  gosec, gitleaks and apidiff, with PostgreSQL as a service container. The
  repository no longer depends on go-library-tools; `.golib.yaml`,
  `modules.json`, `packages.json`, the Makefile, the cspell setup, the API
  text baselines, the development security diagnostic and the
  `.verification` evidence are removed.

## 2.0.3 - 2026-10-22

### Changed

- Publish the current source and documentation with a fresh immutable tag.
- Build with Go 1.27.3 to address GO-2026-6809 in `crypto/x509`.
  Consumers should use Go 1.27.3 or newer.

## 2.0.2 - 2026-10-07

### Maintenance

- Adopt the patched shared verification workflow while retaining the
  configured v1.8.4 tooling and unchanged public Tenancy runtime.

## 2.0.1 - 2026-10-05

### Fixed

- Correct the executable OpenSearch public consumer fixture to compose the
  published adapter's bounded lifecycle, write, cursor-search, and physical
  response-validation contracts with fixture-scoped authority. The patch
  publishes the corrected fixture without changing the Tenancy runtime API;
  public qualification continues to use the immutable v2.0.0 runtime.

## 2.0.0 - 2026-10-05

### Changed

- Prepare the intentional JSON-RPC injection contract change under the v2
  `github.com/faustbrian/go-tenancy/v2` module path. Consumers must update root
  and subpackage imports only after v2 is published; v1 retains its existing
  behavior.
- Reject JSON-RPC injection when re-encoding would exceed the codec's configured
  metadata byte limit.
- Reject oversized integration logical keys before constructing their
  length-delimited namespace input, including the boundary and its length
  prefixes in the 4,096-byte allowance.

## 1.1.2 - 2026-10-02

### Maintenance

- Update pgx from v5.10.0 to v5.11.0, raising the selected driver floor for
  consumer module graphs. The driver changes DSN parsing/default resolution
  and Go 1.27 database/sql scanning. Review caller-owned DSN escaping and
  timestamp location settings; custom `pgx.Rows` implementations must
  provide `TypeMap`. The tenancy database/sql API remains unchanged.

## 1.1.0 - 2026-09-05

### Added

- Add `Group.Drain(ctx)` as the explicit graceful lifecycle operation: it stops
  intake, waits for accepted work without cancelling it, and then releases the
  group-owned task context.

### Changed

- Declare graceful `drain` alongside compatible `close` and forceful
  `shutdown` in the module lifecycle metadata.
- Make terminal group completion win over an already-cancelled per-call wait
  context so repeated and concurrent lifecycle calls return consistently.
- Release the group-owned context when accepted work eventually finishes after
  a graceful wait times out, without cancelling that work early.
- Define mixed lifecycle precedence: concurrent calls join one terminal state,
  and any `Shutdown` makes active graceful drains forceful.
- Adopt the checksum-verified `go-library-tools` v1.4.0 CLI, complete the
  module's schema-v2 cohesion metadata, and expose `make cohesion` while
  retaining repository-owned API and mutation evidence.
- Pin reusable CI to the immutable v1.4.0 W14-enforcement workflow so cohesion
  and specification validation are authoritative alongside the existing
  repository gates.
- Delegate CI concurrency control exclusively to the reusable workflow so the
  caller cannot cancel its own shared verification job.

### Deprecated

- Deprecate `Group.Close(ctx)` in favor of `Group.Drain(ctx)`. Existing calls
  remain source compatible and preserve the same drain-then-release behavior.
  Removal cannot occur before `v2.0.0`, the documented support window, and
  migration of every identified `Group.Close` consumer.

### Documentation

- Link directly to the immutable v1.4.0 Foundations family guidance.
- Link tenancy consumers to the versioned Golib ecosystem design language and
  publish package-selection guidance for the core, HTTP, JSON-RPC, PostgreSQL,
  and test-support packages.
- Remove the archived monorepo documentation link; package guidance remains in
  the repository-owned documentation.

## 1.0.0 - 2026-08-25

### Changed

- Resolve clean-consumer and integration compositions exclusively through
  versioned standalone modules instead of former monorepo replacements.
- Resolve the policy analyzer as a versioned standalone tool and keep its
  fixtures runnable without a monorepo workspace or ripgrep.

- Exclude intentional nested modules from root local-proxy archives so local,
  bootstrap, CI, and public module checksums describe the same source
  boundary.

- Track the pinned documentation-tool lockfile so clean CI checkouts install
  the exact validated cspell dependency.

- Reconcile standalone dependency checksums against deterministic current
  module archives so CI, local verification, and release consumers resolve
  identical content.

- Harden standalone documentation validation with deterministic spelling and
  link checks, package-specific documentation gates, and repository-local
  contributor guidance.

### Documentation

- Link the package README to the repository-wide Golib documentation portal.

### Changed

- Publish the module from its standalone `github.com/faustbrian/go-tenancy` identity while preserving its documented API and behavior.
- Prove that HTTP tenant extraction ignores unrelated headers even when their
  values resemble valid tenant identifiers.
- Emit provider-safe `tn2_` lowercase hexadecimal namespaces. Existing `tn1_`
  keys require the documented bounded dual-read and backfill migration.
- Reject system and unscoped values at first-party integration namespace
  boundaries.
- Reject cyclic administrative pagination and bound the total pages inspected
  by one iteration.
- Propagate tenant scope to PostgreSQL connection acquisition and verify it
  again after callbacks so scope left changed rolls back before commit.
- Reject conflicting background-task scopes synchronously instead of silently
  dropping work when no asynchronous error handler is configured.
- Preserve submission values, deadlines, and cancellation in background tasks
  while retaining group-owned shutdown cancellation.
- Generate paired permissive-grant and restrictive PostgreSQL RLS policies so
  the plan grants scoped rows while another permissive policy cannot bypass
  tenant isolation. Existing consumers must migrate from standalone `Create`
  and `Drop` execution to the documented paired statement order.
- Graceful background group closure releases its owned derived context after
  all submitted work has drained.
- Pin both supported OpenSearch integration images by digest so isolation
  evidence cannot drift behind a mutable version tag.

### Added

- Validated, opaque, case-sensitive tenant identifiers with bounded wire
  serialization and redacted diagnostic formatting.
- Immutable tenant, system, and intentionally unscoped operation scopes with
  explicit administrative reasons and system capabilities.
- Conflict-safe context propagation and fail-closed tenant and scope assertions.
- Keyed, collision-resistant namespaces for cache, idempotency, rate-limit,
  search, queue, scheduler, event, workflow, and telemetry boundaries.
- Trust-gated HTTP, JSON-RPC, queue, outbox, Kafka, CloudEvents, audit,
  correlation, idempotency, workflow, event-sourcing, and telemetry propagation
  contracts with deterministic missing, duplicate, conflict, spoofing,
  malformed, overwrite, and size failures.
- Bounded tenant-scoped background groups with explicit graceful close,
  cancellation, shutdown, and task-error ownership.
- Audited, bounded, cancellable, and resumable cross-tenant iteration that
  derives every tenant operation independently from an unscoped base context.
- Explicit PostgreSQL predicates, transaction-local tenant settings with
  readback and pool-reset safety, and migration-owned fail-closed RLS plans.
- Reusable `tenancytest` scope helpers plus property, concurrency, fuzz, and
  allocation benchmark coverage for tenant isolation boundaries.
- Hostile wire fuzzing for HTTP headers and raw JSON-RPC metadata.
- Stateful replay, retry, confused-deputy, namespace, concurrent stress, and
  configurable soak fixtures across every owned integration boundary.
- Redacted default and Go-syntax diagnostics for identities, metadata,
  administrative reasons, capabilities, and complete scopes.
- Redact identities, metadata, administrative reasons, capabilities, and
  complete scopes when passed directly to `log/slog`.
- Compose opaque tenant telemetry namespaces through real OpenTelemetry spans
  and structured logs without raw tenant attributes or values.
- Complete trust, integration, PostgreSQL, administration, migration, security,
  analyzer-boundary, hardening, FAQ, and clean-consumer guidance and tooling.
- Add an executable blocking analyzer policy for direct first-party provider
  construction, replacement contexts, and tenant metric labels, with a narrow
  reviewed-adapter exception fixture.
- Add external-consumer compositions for cache, search, queue/event replay,
  workflow retry, audit attribution, telemetry cardinality, and durable
  administrative fan-out with partial failure and idempotent resume.
- Add a live Redis Streams composition proving tenant identity survives reclaim,
  retry, and dead-letter persistence without cross-tenant queue visibility.
- Add a live PostgreSQL composition proving tenant-bound workflow retry and
  resume plus durable support audit attribution through first-party stores.
- Add a streamed PostgreSQL primary/replica promotion fixture proving an open
  tenant transaction fails during proxy cutover and the same connection pool
  reconnects without retaining scope or exposing another tenant.
- Add an exhaustive owned-surface inventory covering identity, context,
  propagation, namespace, persistence, provider, analyzer, error, diagnostic,
  and administrative escape-hatch boundaries.
- MIT licensing and a private vulnerability-reporting and support boundary.
