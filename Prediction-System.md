# Prediction System

Lap-by-lap winner prediction: one exact historical race state in, one
frozen model snapshot out. This page covers the serving path; model
science lives in [[Model Lab & Evaluation|Model-Lab-and-Evaluation]].

> [!NOTE]
> **Definition**
>
> **Independent binary winner probabilities** are per-driver win
> estimates: one probability per driver, each computed independently.
> They do not sum to 1 across the field.

## How a prediction flows

1. A caller anchors an exact race state (`race_id`, driver, lap, lap-end
   time). Arbitrary state JSON is never accepted.
2. The service loads the factual `RaceState` at T, the point being
   analysed, from canonical data.
3. The frozen winner model scores all 20 drivers with the fixed ALL_84
   feature order.
4. The API serves a winner snapshot with explicit semantics notes; the
   frontend renders it with the same notes.

Readiness, observability, and schema contracts wrap the path; the model
artifact's SHA is pinned and verified in CI.

![Three panels for laps 1, 20, and 40, each showing separate numberless gauges for Driver A, B, and C with shifting needles, advancing on new race information](assets/illustrations/lap-prediction.png)

*Winner probabilities are recalculated as new race information changes the current race state.*

## Inputs and outputs

- **Inputs**: exact anchors only. State reconstruction, feature
  computation, and eligibility all derive from the anchor. There is no
  second way to inject state.
- **Outputs**: independent per-driver binary winner probabilities. They
  do **not** sum to 1 across the field and must never be renormalized
  into a categorical race-winner distribution. The API states this on
  every response, and the frontend states it on every surface. That is
  the semantics working as specified, not a bug.

> [!CAUTION]
> Do not renormalize independent per-driver winner probabilities to
> sum to 100%. They are not a categorical race-winner distribution.

## Serving boundary

`POST /v2/predictions/winner-snapshot` is the canonical prediction
endpoint, served by the V2 service over `raceintel/` with the frozen
Model Lab artifact. Alongside it, the retained V1 baseline path
(checkpoint registries, single-model and majority-vote ensemble
inference over legacy datasets) still serves the legacy prediction
route (R4 route family) via the prediction service. It is frozen
compatibility and a live requirement, covered by regression contracts;
it is neither obsolete, migrated, nor retrained.

## Prediction vs simulation

Prediction answers "what does the model say about this state."
One snapshot, deterministic given the anchor. [[Monte Carlo Simulation]]
answers "what happens from here across simulated futures."
Thousands of stochastic trajectories. Different questions, different
semantics, separate evidence records; their numbers are never mixed in
schemas, responses, or UI copy.

## Downstream consumers

The Predict surface (`/`) renders the 20-driver snapshot; Replay
serves cached snapshots per checkpoint; downstream analysis (strategy,
counterfactuals, consensus) reads snapshots as inputs, never as
distributions to renormalize. How snapshots are interpreted is covered
in [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]].

## Related

- [[Model Lab & Evaluation|Model-Lab-and-Evaluation]]
- [[Monte Carlo Simulation]]
- [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]

## Further engineering evidence

- `FROZEN` [Final model card](https://github.com/atharvvagarud/f1/blob/v2-final/docs/MODEL_LAB_FINAL_MODEL_CARD.md): probability semantics, spec.
- `FROZEN` [Technical case study](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/TECHNICAL_CASE_STUDY.md): serving section with mathematics.
- `CURRENT` [Repository README](https://github.com/atharvvagarud/f1/blob/master/README.md): prediction-model summary.
