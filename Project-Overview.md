# Project Overview

F1 Intelligence began as lap-by-lap Formula 1 winner prediction and grew
into a race-intelligence platform: prediction, historical replay,
simulation, strategy analysis, and explanation, all served from the same
frozen artifacts over one frozen dataset.

## From prediction to race intelligence

The foundation is a frozen winner model: per-driver win probabilities at
any exact historical race state. Around it the platform layers:

- **Lap-by-lap race state**: factual snapshots of every race, clocked at
  exact lap-end times, forming the base everything else reads.
- **Prediction**: one frozen model snapshot per state: independent
  per-driver binary probabilities that never sum to 1 and are never
  renormalized into a race distribution.
- **Replay**: scrub 149 races at 9,644 exact checkpoints; each checkpoint
  serves the model's cached prediction plus explanations.
- **Monte Carlo simulation**: thousands of stochastic trajectories from a
  factual anchor, aggregated into win/podium/finish distributions. Simulated
  outcome frequencies answer a different question from winner
  predictions, and the two are never mixed.
- **Strategy comparison**: baseline vs candidate pit interventions,
  compared with paired random numbers ([[Strategy Engine]]) and
  bootstrapped uncertainty. The system compares; it never prescribes.
- **What-if and counterfactual analysis**: alternative scenarios explored
  against the same frozen substrate.
- **Consensus and uncertainty**: model–simulation agreement views and
  sampling-uncertainty presentation.
- **Explainability**: exact log-odds decomposition of any prediction plus
  checkpoint-to-checkpoint change explanations ([[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]).
  Associational, never causal.
- **Spatial replay and pit wall**: track-geometry replay and an integrated
  race-intelligence workspace combining telemetry, replay, and strategy.
- **Evaluation and validation**: a frozen 2025 one-shot holdout (Top-1
  79.6%, Top-3 97.9%), three separated validation tiers, and published
  limitations. 2025 is evaluated but never served: every 2025 serving path
  returns `unknown_race`.

The map below shows how these systems connect through one shared substrate.

![Race data, race state, and prediction boxes on a spine, with five bubbles below (replay past races, simulate futures, compare strategies, test what-ifs, explain outputs) all reading from one shared rail](assets/illustrations/project-system-map.png)

*Race data becomes a temporally safe race state that feeds prediction, replay, simulation, strategy analysis and explanation.*

## Predictive, simulative, analytical

The platform keeps three question types apart:

- **Predictive**: "what does the model say about this state?" One state in,
  one frozen snapshot out.
- **Simulative**: "what happens from here across simulated futures?"
  Thousands of trajectories come out, excluding deferred dynamics (no weather,
  safety-car, reliability, traffic, or compound pace effects).
- **Analytical**: replay, explanation, comparison, and inspection of the
  above, each with its own evidence record.

## Scientific-integrity principles

- **Temporal safety**: at race time T ([[Temporal Safety & Features|Temporal-Safety-and-Features]]),
  only information observable at or before T may be used. Enforced by
  construction and attacked by a 20-threat adversarial suite.
- **No future-information leakage**: labels live in a side channel;
  development used chronological folds, never random splits.
- **Reproducibility**: frozen artifacts, pinned collection (5,319 tests),
  deterministic seeds, machine-readable evidence.
- **No fake metrics**: holdout evaluated exactly once, then sealed;
  endpoint timings never presented as inference latency; in-sample evidence
  labeled in-sample.
- **Honest simulation**: frequencies presented as frequencies, with
  limitations stated plainly.

## Product surfaces

Eleven routes served from the same frozen artifacts: Predict, Replay,
Simulator, Strategy, Models, About (the original six), plus
Counterfactuals, Consensus, Uncertainty, Spatial, and the Pit-Wall
workspace. Deployment is deliberately boring: two containers, a validated
artifact bundle, no database, no queue, no cluster.

## Related

- [[Architecture]]
- [[Data Platform]]
- [[Testing, Validation & Performance|Testing-Validation-and-Performance]]

## Further engineering evidence

- `FROZEN` [Technical case study](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/TECHNICAL_CASE_STUDY.md): full system depth.
- `FROZEN` [V3 programme synthesis](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_FINAL_PROGRAMME_SYNTHESIS.md): frozen record of the V3 research programme.
- `FROZEN` [Performance benchmark](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE11_P11_3_FINAL_PERFORMANCE_BENCHMARK.md): latency methodology and numbers.
- `CURRENT` [Repository README](https://github.com/atharvvagarud/f1/blob/master/README.md): key results table.
