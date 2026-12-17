# Contributing

## Before Editing

1. Read [`AGENTS.md`](AGENTS.md) and the affected module's docs.
2. Run the standalone Go baseline below.
3. Identify direct consumers when changing a public contract.
4. Preserve unrelated work and generated/corpus provenance.

## Changes

Keep commits focused and conventional. Update every affected changelog with
the behavior and migration impact. Public API changes require compatibility
evidence and documentation. Specification behavior requires a decision record,
fixture coverage, and interoperability evidence.

New direct dependencies and dependency updates must follow the
[dependency governance policy](AGENTS.md#dependencies-and-supply-chain). Package-local
update bots are forbidden; the root policy owns every module and action update.

Specification-backed changes must follow the
[specification governance contract](AGENTS.md#design), update
the affected stable decision entries, and complete the Specification Decisions
section of the pull request template. An unresolved interpretation or stale
source pin is release-blocking; peer behavior cannot silently select policy.

Mutation testing is optional and local, not a required PR status.

Do not add package-local workflows, permanent replacements, machine-specific
paths, bypass flags, broad mutation exclusions, or aggregate quality metrics
that hide a failing package.

## Verification

Use the Go version in `.go-version`; the module minimum remains Go 1.27.0.
Test independently of sibling checkouts:

```bash
GOWORK=off go test ./...
```

Ordinary tests run deterministic fuzz seeds and saved corpus regressions, not
active exploration. This untagged command does not exercise live PostgreSQL.
Real RLS/pool-isolation proof requires `POSTGRES_URL`, the `integration` tag
and a principal able to create temporary roles and tables; a skipped live test
is not isolation evidence. See [PostgreSQL guidance](docs/postgresql.md).

`scripts/check.sh` runs the same checks as CI: `go vet`, `go test -race`, the
glippy lint configured in `.glippy.toml`, govulncheck and gosec. `go vet` and
`go test` use the `integration` build tag. Tool versions are pinned in
`tools/go.mod`, so the Go toolchain is the only prerequisite. Run one step with
`scripts/check.sh test` (or `vet`, `lint`, `vuln`, `gosec`).
`API_BASE=<commit> scripts/check.sh api` fails on incompatible API changes
since that commit; CI runs it against the pull request's base. CI provides a
PostgreSQL service and runs a 10000-iteration fuzz smoke for each of the four
fuzz targets.

Short active exploration selects one target:

```bash
GOMAXPROCS=2 GOWORK=off go test -run '^$' -fuzz '^FuzzPropagationExtraction$' -fuzztime=2s -parallel=1 -timeout=2m .
```

Routing, propagation, lifecycle and persistence changes still need their affected
isolation, refusal, cancellation and real-service assertions. Public-consumer
qualification (the `public_consumers` workflow input) and proxy failover remain
explicit service-backed campaigns; see [hardening guidance](docs/hardening.md).
Report skipped, unavailable and failed boundaries; local checks are not
hosted-CI or release proof.

glippy accepts the existing findings recorded in `.glippy-baseline.json`; new
findings fail. Fix a finding, or suppress it inline with
`//glippy:ignore <rule> <reason>`. Regenerate the baseline after fixing
findings with:

```bash
GOWORK=off go tool -modfile=tools/go.mod glippy lint --config=.glippy.toml --generate-baseline=.glippy-baseline.json ./...
```

Secret scanning runs gitleaks with `.gitleaks.toml`. Reviewed false positives
go in `.gitleaksignore` as exact finding fingerprints.

## Adding A Module

Follow [repository structure policy](AGENTS.md#repository-structure). New modules
require an explicit purpose, ownership boundary, dependency review, full
quality gates, documentation, changelog, license, security policy and
compatibility plan.
