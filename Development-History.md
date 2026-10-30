# Development History

The one chronological page: major eras of the project from university
prototype to frozen, published race-intelligence platform. Each era
ended in a tagged freeze; the tags below are immutable entry points
to the evidence.

## Eras

| Era | Milestone | What happened |
|---|---|---|
| University prototype | — | Winner-prediction coursework project; later the frozen regression baseline (`ml/`, legacy datasets) |
| V2 foundation | `foundation-v2-complete` | Repository refactor into the V2 programme; R0–R9 baseline and readiness |
| Data platform | `v2-data-platform-phase1` | Tier-A/Tier-B ingestion, canonical datasets, D0–D11 validation |
| Temporal features | `v2-temporal-feature-engine-phase2` | Exact-T engine, 84-feature registry, leakage audit, canonical matrix |
| Model Lab | `v2-model-lab-phase3` | Experiment framework, champion selection, frozen serving artifact |
| Race-state prediction | `v2-race-state-prediction-phase4` | RaceState reconstruction, prediction service, V2 API contract |
| Historical replay | `v2-historical-replay-phase5` | Deterministic replay over exact checkpoints |
| Monte Carlo | `v2-monte-carlo-phase6` | Stochastic simulation engine and product integration |
| Frontend foundation | `v2-frontend-foundation` | Product UI shell and design system |
| Strategy | `v2-strategy-engine-phase7` | Paired counterfactual comparison engine |
| Replay intelligence | `v2-replay-intelligence-phase8` | Caches, explainability, timeline intelligence |
| Models & About | `v2-models-about-phase9` | Evidence dossiers and product surfaces |
| Productionization | `v2-productionization-phase10` | Runtime bundle, containers, Compose, source CI |
| V2 freeze | `v2-final` | Audited release candidate: holdout, validation, benchmark, case study |
| Post-V2 cleanup | `post-v2-clean-baseline` | Structural consolidation, V1 archive, hygiene programme (C0–C6) |
| Spatial replay | `phase12-spatial-replay` | Causal track replay integrated into the product |
| V3 research programme | `v3.1` → `v3.11` | Race dynamics, MC2, multi-model lab, ensembles, outcome models, Strategy 2.0, counterfactuals, consensus, uncertainty, pit wall, coverage forensics |
| V3 freeze | `v3-final` | Terminal programme freeze; all V3 verdicts recorded |
| Post-V3 engineering | — (untagged, by decision) | Client consolidation, API seam, guard-pin derivation — quality only, zero science change |
| Publication | `master` | MIT license merge, full validation, GitHub publication, source-CI remediation; CI green |

Browse any milestone: [v2-final tree](https://github.com/atharvvagarud/f1/tree/v2-final),
[v3-final tree](https://github.com/atharvvagarud/f1/tree/v3-final).

## Current state

The programme is complete and frozen: science sealed, product
shipped, repository published, CI green, documentation split into the
versioned record (`docs/`) and this explanatory Wiki. There is no
pending cleanup track and no unfinished migration — what remains is
maintenance of a finished system.

## Further engineering evidence

- [V3 programme synthesis](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_FINAL_PROGRAMME_SYNTHESIS.md) — the V3 story in one record.
- [V2 freeze record](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE11_P11_7_FINAL_V2_FREEZE.md) — the V2 story's endpoint.
- [Post-V2 consolidation audit](https://github.com/atharvvagarud/f1/blob/post-v2-clean-baseline/docs/POST_V2_C0_REPOSITORY_CONSOLIDATION_AUDIT.md) — cleanup-programme rationale.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md) — stage-by-stage lineage map.
