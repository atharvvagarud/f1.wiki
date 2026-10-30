# Monte Carlo Simulation

Monte Carlo (MC2) turns a factual race state into thousands of
stochastic race continuations and aggregates them into outcome
distributions. It answers "what happens from here across simulated
futures" — a different question from prediction, with different
semantics and its own evidence record.

## How a simulation runs

1. Anchor an exact historical state (`race_id`, driver, lap, lap-end
   time) — the same factual `RaceState` replay serves.
2. Adapt it to a simulation state with empirical parameters estimated
   through 2024 (frozen parameter vintage) and a deterministic seed.
3. Run N stochastic trajectories with mutually exclusive finishing
   orders per trial.
4. Aggregate into win/podium frequencies, expected finish, and position
   distributions.

Up to 10,000 trials per request (production default 5,000 futures per
state); a 10,000-trial run completes in about 16.5 s on local
container infrastructure. Deterministic seeds make every run exactly
reproducible.

![One observed race state fanned into many simulated paths settling into uneven conditional-frequency bars, labeled modeled, not definite](assets/illustrations/monte-carlo-branching.png)

*Monte Carlo starts from one observed race state and samples many modeled continuations; the resulting frequencies describe uncertainty under those assumptions.*

## Output interpretation

Simulation outputs are **simulated outcome frequencies under modeled
assumptions** — not predictions, not forecasts, and never causal truth
about what would have happened. They are valid for comparing scenarios
and understanding modeled uncertainty, and invalid for anything the
deferred dynamics govern.

## Scope boundaries (stated, not implied)

The simulator models free-air, constructor-shared pace dynamics. It
does **not** model weather, safety cars, reliability, traffic, or
compound pace effects. Coverage is honestly partial: production MC2
classifies 3,678 of 9,644 candidate states as eligible (38.14%); the
rest are unsupported, not approximated. A dedicated coverage-expansion
research programme investigated admitting more states and concluded
terminally: expansion stopped, no causal reconstruction or regime
modeling integrated, no eligibility change. Unsupported states stay
unsupported rather than silently degraded.

## Performance engineering

A deterministic performance programme cut batch latency
(state-parallel execution, kernel-overhead reduction, exact-order
event queue, scalar interpolation) with bit-exact parity to the
scientific anchor at every step — implementation-only changes, zero
semantic drift. The detailed stage reports remain evidence in Git.

## Reproducibility

Frozen parameters, deterministic RNG identity, exact eligibility
contracts, and a frozen checkpoint catalogue mean any historical
simulation result re-derives exactly. The V3.2 scientific report and
freeze record pin the whole story.

Related: [[Strategy Engine]] and [[What-If & Counterfactuals|What-If-and-Counterfactuals]] consume
simulated futures as paired comparisons, never as ground truth.

## Further engineering evidence

- [Phase-6 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE6_FINAL_REPORT.md) — simulation engine freeze.
- [V3.2 final scientific report](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_2_FINAL_SCIENTIFIC_REPORT.md) — MC2 science freeze.
- [MC2 performance final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/MC2_PERFORMANCE_ENGINEERING_FINAL.md) — parity-preserving speedup.
- [V3.11 coverage final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_11_MC2_COVERAGE_EXPANSION_FINAL.md) — terminal coverage verdict.
- [Monte Carlo diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/monte-carlo.md) — pipeline visual.
