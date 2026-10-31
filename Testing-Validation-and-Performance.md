# Testing, Validation & Performance

Three validation tiers plus product performance evidence — kept
separate on purpose, because they answer different questions. A green
lower tier never implies a higher one.

## Collection and tiers

Total collection is pinned at **5,319** pytest nodes; the pin itself is
guarded, so suite drift fails loudly instead of silently.

| Tier | Command | What it asks | Scope |
|---|---|---|---|
| Tier-1 source CI | `make ci` | Is the source tree sound and deployable? | 4,232 selected; 1,087 corpus-dependent manifest entries deselected; clean-checkout capable |
| Tier-2 deployable | `make preflight` + Compose | Does the packaged runtime serve correctly? | Validated bundle, containers, readiness, smoke |
| Tier-3 science | `make science` | Does the frozen science still reproduce? | Complete suite, no deselection; canonical corpus required (~1 h) |

Frozen Tier-3 reference: **5,310 passed, 5 skipped, 4 xfailed,
0 failed.** Skips are file-presence guards (corpus absent vs present),
reported as measured.

## Why source CI excludes corpus tests

The canonical scientific corpus (processed Parquet, caches) is local
and ignored — it cannot ship in git, and a plain GitHub checkout does
not have it. Source CI therefore selects only tests that pass without
it (provenance guards, contracts, unit and API suites), while full
local science retains everything. The split is architectural, not a
testing gap: corpus-dependent tests are deselected from Tier-1 by an
evidence-backed manifest and still run in Tier-3. (Note the counting
carefully: 1,087 manifest *entries* deselect 1,092 pytest *items*,
because a few entries cover parametrizations.)

![One source-code box splitting into GitHub CI running repository-only tests and full local validation running the complete suite with the research dataset](assets/illustrations/validation-environments.png)

*GitHub CI validates what can run from a clean checkout, while the full local environment also runs tests that require the research dataset.*

## Frontend validation

Mirrored contract: source-safe node suites (44 files collected,
592 assertions passed), TypeScript, ESLint, and a production Next.js
build — all green, all required.

## Provenance guards

Part of the suite guards the repository against itself: frozen SHAs
and tags must resolve, freeze manifests must be intact, serving-model
identity must match, collection must not drift, and machine-readable
evidence must reconcile. These run wherever history and tags are
present — which is why CI checks out full history.

## Performance evidence

Local container HTTP (Apple M4, concurrency 1), frozen methodology:

| Operation | p50 | p95 |
|---|---|---|
| 20-driver prediction snapshot | 102.2 ms | 109.4 ms |
| Replay cache hit | 1.0 ms | 1.7 ms |
| Explanation | 22.5 ms | 24.7 ms |
| 10,000-trial simulation | ≈16.5 s | ≈16.6 s |
| Strategy comparison | ≈1.09 s | ≈1.13 s |

Loopback evidence only — not cloud latency, not throughput, not
browser timing — and endpoint duration is never presented as model
inference latency.

Related: [[Deployment & Operations|Deployment-and-Operations]] for the deployable tier and
runtime artifacts.

## Further engineering evidence

- [P11-2 validation record](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE11_P11_2_FINAL_SCIENTIFIC_ENGINEERING_VALIDATION.md) — release-candidate validation.
- [P11-7 V2 freeze](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE11_P11_7_FINAL_V2_FREEZE.md) — frozen release record.
- [Performance benchmark](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE11_P11_3_FINAL_PERFORMANCE_BENCHMARK.md) — latency methodology.
- [CI design](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE10_P10_2_CONTINUOUS_INTEGRATION.md) — source-CI contract.
