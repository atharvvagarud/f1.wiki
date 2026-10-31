# Architecture

How the codebase is organized and where things live. Historical phase
reports describe the same system under its pre-consolidation `v2/`
namespace; this page describes it as it is.

## Responsibilities

| Component | Owns | Boundary |
|---|---|---|
| `raceintel/` | Canonical domain implementation | Imports nothing from `api/`, `ml/`, or `scripts/` |
| `api/` | HTTP/service boundary, the only FastAPI layer | One-way dependency into `raceintel/` |
| `frontend/` | Product UI | Renders backend data; never reconstructs science logic |
| `ml/` | Frozen legacy serving behind legacy routes | Live requirement; never retrain, migrate, or merge |
| `v2/` | Pickle-compatibility shim, re-exports only | Not removable while the artifact embeds it |
| `scripts/` | Orchestration, CI gates, benchmarks | New reusable logic belongs in `raceintel/` |
| `tests/` | Phase suites, freeze and provenance guards | Collection pinned at 5,319 nodes |
| `results/` | Scientific evidence and generated outputs | Machine-readable record (JSON, ledgers, cards) |
| `docs/` | Source-coupled docs and versioned record | Engineering record lives here |
| Data and runtime surfaces | Canonical corpus and deployable bundle | Local-only and ignored; tracked legacy CSVs stay (serving requirement) |

`api/` mounts `/health`, `/ready`, frozen legacy prediction routes, and
the versioned `/v2/...` public contract (13 routers: core, replay,
simulation, strategy ×2, explanation ×2, telemetry, spatial,
counterfactual, consensus, uncertainty). `frontend/` serves 11 routes:
Predict, Replay, Simulator, Strategy, Models, About, Counterfactuals,
Consensus, Uncertainty, Spatial, Pit-Wall. Route families are listed on
[[API, Frontend & Design|API-Frontend-and-Design]].

## Layers

```text
frozen F1 data (FastF1 / Jolpica, network-gated)
        │
raceintel/data + raceintel/pipeline        data platform
        │
raceintel/features + raceintel/labels      temporal engine + targets
        │
raceintel/model_lab                        frozen winner model
        │
raceintel/race_state + raceintel/replay    factual states + replay
raceintel/simulation + raceintel/strategy  futures + comparisons
raceintel/counterfactual, consensus,
  uncertainty, spatial, explainability     analysis domains
        │
api/  ──────────────────────────────  FastAPI service boundary
        │
frontend/  ─────────────────────────  Next.js product
```

Deployment: two containers (backend :8000, frontend :3000) over a
validated artifact bundle. No database, queue, or orchestrator.

## Package responsibilities

`raceintel/` is the canonical implementation. Every domain package is
production code unless noted:

| Package | Responsibility |
|---|---|
| `raceintel/data/` | Ingestion, Tier-A/Tier-B layers |
| `raceintel/pipeline/` | D-stage builders (pipeline stages D6–D11, see [[Data Platform]]) plus schemas |
| `raceintel/features/` | Temporal feature engine, registry, matrix build |
| `raceintel/labels/` | Target construction (label side channel) |
| `raceintel/race_state/` | RaceState and reconstruction |
| `raceintel/replay/` | Replay, cached predictions, probability timelines |
| `raceintel/simulation/` | Empirical estimator, Monte Carlo engine, RNG, params |
| `raceintel/strategy/` | Candidates, paired comparison, objectives, uncertainty |
| `raceintel/counterfactual/` | What-if scenario engine |
| `raceintel/consensus/` | Model–simulation agreement |
| `raceintel/uncertainty/` | Uncertainty presentation |
| `raceintel/spatial/` | Track geometry and spatial replay |
| `raceintel/explainability/` | Global, local, and timeline explanations |
| `raceintel/model_lab/` | Frozen model development plus live serving seam |
| `raceintel/experiments/` | Feature-set experiments |
| kernel (`config`, `contracts`, `errors`, …) | Shared contracts, paths, CLI entry point |

## Retained compatibility

`ml/` is frozen legacy serving compatibility behind the legacy
prediction routes. It is a live requirement, not dead code: do not
retrain, migrate, or merge it. `v2/` is a minimal pickle-compatibility
shim (re-exports only), kept because the frozen serving artifact embeds
a `v2.*` class path. It is not an implementation, and it is not
removable while the artifact embeds it (see ADR-0002).

## Diagrams and history

The [system architecture diagram](https://github.com/atharvvagarud/f1/blob/v3-final/docs/case-study/diagrams/architecture.md)
(Mermaid source, rendered on GitHub) shows the frozen v2 scientific flow
and the two-service deployment. V3 analysis domains hang off the same
base. Cleanup-history detail is intentionally absent here; the
post-V3 record lives in repository evidence.

## Related

- [[API, Frontend & Design|API-Frontend-and-Design]]
- [[Getting Started]]
- [[Data Platform]]

## Further engineering evidence

- `CURRENT` [Current architecture](https://github.com/atharvvagarud/f1/blob/master/docs/architecture/CURRENT_ARCHITECTURE.md): canonical repo-side map.
- `CURRENT` [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md): per-domain code/test/evidence pointers.
- `CURRENT` [ADR-0002](https://github.com/atharvvagarud/f1/blob/master/docs/adr/ADR-0002-v2-shim-retention.md): why `v2/` is retained.
- `FROZEN` [V3 programme synthesis](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_FINAL_PROGRAMME_SYNTHESIS.md): frozen V3 record.
