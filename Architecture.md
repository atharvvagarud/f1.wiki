# Architecture

How the codebase is organized and where things live. Historical phase
reports describe the same system under its pre-consolidation `v2/`
namespace; this page describes it as it is.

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
| `raceintel/pipeline/` | D-stage builders (D6–D11) plus schemas |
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

## Boundaries that matter

- **`api/`** is the HTTP/service boundary and the only layer importing
  FastAPI: `/health`, `/ready`, frozen legacy prediction routes, and the
  versioned `/v2/...` public contract (13 routers: core, replay,
  simulation, strategy ×2, explanation ×2, telemetry, spatial,
  counterfactual, consensus, uncertainty). Dependency direction is
  one-way: `api/` → `raceintel/`; `raceintel/` imports nothing from
  `api/`, `ml/`, or `scripts/`.
- **`frontend/`** is the product UI (11 routes: Predict, Replay,
  Simulator, Strategy, Models, About, Counterfactuals, Consensus,
  Uncertainty, Spatial, Pit-Wall). It renders backend data and never
  reconstructs simulation or race-state logic.
- **`ml/`** is frozen legacy serving compatibility behind the legacy
  prediction routes. It is a live requirement, not dead code. Do not retrain,
  migrate, or merge it.
- **`v2/`** is a minimal pickle-compatibility shim (re-exports only),
  kept because the frozen serving artifact embeds a `v2.*` class path.
  It is not an implementation, and it is not removable while the artifact
  embeds it (see ADR-0002).
- **`scripts/`** holds orchestration, CI gates, benchmarks, and frozen
  historical/research entry points. New reusable domain or science logic
  belongs in `raceintel/`, not here.
- **`tests/`** holds the regression contracts (5,319 collected nodes):
  phase-named suites plus freeze, temporal-safety, and provenance guards.
- **`results/`** holds scientific evidence and generated research outputs
  (machine-readable JSON, ledgers, scientific cards).
- **`docs/`** holds source-coupled documentation plus the versioned
  engineering and scientific record (reports, freezes, ADRs, provenance).
- **Data/runtime surfaces**: the canonical corpus (`data/v2/`) and the
  deployable bundle (`runtime_artifacts/`) are local-only and ignored;
  tracked legacy CSVs under `data/` stay because the serving path and
  regression suite require them.

## Diagrams and history

The [system architecture diagram](https://github.com/atharvvagarud/f1/blob/v3-final/docs/case-study/diagrams/architecture.md)
(Mermaid source, rendered on GitHub) shows the frozen v2 scientific flow
and the two-service deployment. V3 analysis domains hang off the same
base. Cleanup-history detail is intentionally absent here; the
post-V3 record lives in repository evidence.

## Further engineering evidence

- [Current architecture](https://github.com/atharvvagarud/f1/blob/master/docs/architecture/CURRENT_ARCHITECTURE.md): canonical repo-side map.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md): per-domain code/test/evidence pointers.
- [ADR-0002](https://github.com/atharvvagarud/f1/blob/master/docs/adr/ADR-0002-v2-shim-retention.md): why `v2/` is retained.
- [V3 programme synthesis](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_FINAL_PROGRAMME_SYNTHESIS.md): frozen V3 record.
