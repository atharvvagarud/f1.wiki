# Monte Carlo Simulation

Monte Carlo (MC2) turns a factual race state into thousands of
stochastic race continuations and aggregates them into outcome
distributions. It answers "what happens from here across simulated
futures." A different question from prediction, with different
semantics and its own evidence record. MC2 is the name of the Monte
Carlo engine used throughout the codebase and evidence.

> [!NOTE]
> **At a glance**
>
> - **Answers:** how often do modeled race continuations produce each outcome?
> - **Input:** one factual race state.
> - **Output:** conditional outcome frequencies.
> - **Main limitation:** modeled possibilities, not causal forecasts.

## How a simulation runs

1. Anchor an exact historical state (`race_id`, driver, lap, lap-end
   time), the same factual `RaceState` replay serves.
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

![One current race state spraying into many simulated continuations that settle into four uneven bars for Driver A, B, and C wins and other drivers](assets/illustrations/monte-carlo-branching.png)

*Starting from one observed race state, the simulator samples many possible continuations and measures how often different outcomes occur.*

[Open the interactive Monte Carlo explainer](https://atharvvagarud.github.io/f1-explainers/monte-carlo-futures-drum.html)

An illustrative toy simulator, not F1 Intelligence output, showing why more simulated futures produce steadier outcome shares.

## Output interpretation

Simulation outputs are `SIMULATED` outcome frequencies under modeled
assumptions: not predictions, not forecasts, never causal truth
about what would have happened. They are valid for comparing scenarios
and understanding modeled uncertainty, and invalid for anything the
deferred dynamics govern. These conditional frequencies describe how
often each outcome occurred across the sampled continuations, given
the starting state and the modeled assumptions.

> [!WARNING]
> The simulator does not model weather, safety cars, reliability,
> traffic, or compound pace effects. Outputs are invalid for anything
> these deferred dynamics govern.

## Scope boundaries

The simulator models free-air, constructor-shared pace dynamics. It
does **not** model weather, safety cars, reliability, traffic, or
compound pace effects. Coverage is partial: production MC2
classifies 3,678 of 9,644 candidate states as eligible (38.14%); the
rest are unsupported, not approximated. A dedicated coverage-expansion
research programme investigated admitting more states, then stopped:
no causal reconstruction or regime modeling was integrated, and
eligibility did not change. Unsupported states stay
unsupported rather than silently degraded.

> [!WARNING]
> Coverage is partial: 3,678 of 9,644 candidate states are eligible
> (38.14%). This terminal result did not change eligibility.

| Supported | Not supported |
|---|---|
| Free-air pace dynamics | Weather effects |
| Constructor-shared pace | Safety-car and reliability effects |
| Mutually exclusive finishing orders per trial | Traffic and compound pace effects |
| Eligible states only | Ineligible states (unsupported, not approximated) |

## Performance engineering

A deterministic performance programme cut batch latency
(state-parallel execution, kernel-overhead reduction, exact-order
event queue, scalar interpolation) with bit-exact parity to the
scientific anchor at every step. The changes were implementation-only,
with zero semantic drift. The detailed stage reports remain evidence in Git.

## Reproducibility

Frozen parameters, deterministic RNG identity, exact eligibility
contracts, and a frozen checkpoint catalogue mean any historical
simulation result re-derives exactly. The V3.2 scientific report and
freeze record preserve the full history.

## Related

- [[Strategy Engine]]
- [[What-If & Counterfactuals|What-If-and-Counterfactuals]]

## Further engineering evidence

- `FROZEN` [Phase-6 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE6_FINAL_REPORT.md): simulation engine freeze.
- `FROZEN` [V3.2 final scientific report](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_2_FINAL_SCIENTIFIC_REPORT.md): MC2 science freeze.
- `FROZEN` [MC2 performance final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/MC2_PERFORMANCE_ENGINEERING_FINAL.md): parity-preserving speedup.
- `FROZEN` [V3.11 coverage final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_11_MC2_COVERAGE_EXPANSION_FINAL.md): terminal coverage verdict.
- `FROZEN` [Monte Carlo diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/monte-carlo.md): pipeline visual.
