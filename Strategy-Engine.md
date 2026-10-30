# Strategy Engine

The strategy engine compares pit interventions — baseline factual
continuation vs candidate strategies — using paired simulation under an
explicit objective, with sampling uncertainty. It is decision support
under modeled assumptions: it compares, never prescribes, and there is
no optimiser module anywhere.

## Comparison, not prescription

A strategy query fixes a single-driver, single-decision intervention
set (stay out, pit now, pit next lap, compound options) and one
objective: maximize win probability, maximize podium probability, or
minimize expected finish. Baseline and candidates share common random
numbers, so deltas are paired; a B=2000 paired bootstrap turns
sampling noise into a classification: improvement, degradation,
inconclusive, or uncertainty-unavailable. About one second locally for
a 100-simulation comparison. Outputs carry no best/recommended/optimal
labels — by contract, in schemas, responses, and UI copy alike.

![Three named candidate branches — pit now, stay out, pit next lap — leaving one race-state gate while a referee records a paired comparison on a checklist](assets/illustrations/strategy-comparison.png)

*Candidate strategies branch from the same race state and are compared pairwise under modeled assumptions — comparison, not optimization.*

## Two live API families (both intentional)

- **Strategy 2.0 / V3 engine** (`POST /v2/strategies/compare-v3`) is
  canonical: paired MC2 engine over an explicit strategy contract
  (9 actions, complete pairs), validated and frozen.
- **Phase-7 endpoint** (`POST /v2/strategies/compare`) is
  compatibility-retained: a live contract consumed by the pit-wall
  decision adapter and the frontend client — not dead code.

Both families are mounted and consumed; both share the S4 comparison
substrate as canonical runtime infrastructure. They must not be
consolidated as cleanup — that would be a product migration, out of
scope by explicit decision.

## Uncertainty and objectives

Uncertainty here is Monte Carlo sampling uncertainty, quantified by the
paired bootstrap — it measures simulation noise, not model ignorance
or real-world unpredictability. Objectives are chosen per query, and
the comparison is only meaningful within the simulator's scope
(free-air pace dynamics; weather, safety-car, and reliability effects
deferred — see [[Monte Carlo Simulation]]).

Related: [[What-If & Counterfactuals|What-If-and-Counterfactuals]] generalizes controlled
intervention analysis; [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]
covers how uncertainty is presented.

## Further engineering evidence

- [Phase-7 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE7_STRATEGY_FINAL_REPORT.md) — strategy engine freeze.
- [V3.6 validation + freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_6H_FINAL_VALIDATION_AND_FREEZE.md) — Strategy 2.0 freeze.
- [Strategy diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/strategy.md) — comparison visual.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md) — canonical/legacy authority record.
