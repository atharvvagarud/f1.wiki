# Strategy Engine

The strategy engine compares pit interventions (baseline factual
continuation vs candidate strategies) using paired simulation under an
explicit objective, with sampling uncertainty. It is decision support
under modeled assumptions: it compares, never prescribes, and there is
no optimizer module anywhere.

> [!IMPORTANT]
> Strategy compares candidate decisions. It does not perform a global
> strategy search or prescribe one best strategy.

## Comparison, not prescription

A strategy query fixes a single-driver, single-decision intervention
set (stay out, pit now, pit next lap, compound options) and one
objective: maximize win probability, maximize podium probability, or
minimize expected finish. Baseline and candidates share common random
numbers, so deltas are paired; a B=2000 paired bootstrap turns
sampling noise into a classification: improvement, degradation,
inconclusive, or uncertainty-unavailable. A 100-simulation comparison
takes about one second locally. Outputs carry no best/recommended/optimal
labels, by contract, in schemas, responses, and UI copy alike.

![One race-state gate branching into pit now, stay out, and pit next lap options, with two result cards held side by side for pairwise comparison](assets/illustrations/strategy-comparison.png)

*Candidate decisions start from the same race state so their modeled outcomes can be compared fairly.*

## Two live API families

- **Strategy 2.0 / V3 engine** (`POST /v2/strategies/compare-v3`) is
  canonical: paired MC2 engine over an explicit strategy contract
  (9 actions, complete pairs), validated and frozen.
- **Phase-7 endpoint** (`POST /v2/strategies/compare`) is
  compatibility-retained: a live contract consumed by the pit-wall
  decision adapter and the frontend client. Not dead code.

Both families are mounted and consumed; both share the S4 comparison
substrate as canonical runtime infrastructure. They must not be
consolidated as cleanup. That would be a product migration, out of
scope by explicit decision.

## Uncertainty and objectives

Uncertainty here is Monte Carlo sampling uncertainty, quantified by the
paired bootstrap. It measures simulation noise, not model ignorance
or real-world unpredictability. Objectives are chosen per query, and
the comparison is only meaningful within the simulator's scope
(free-air pace dynamics; weather, safety-car, and reliability effects
deferred; see [[Monte Carlo Simulation]]).

Related: [[What-If & Counterfactuals|What-If-and-Counterfactuals]] generalizes controlled
intervention analysis; [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]
covers how uncertainty is presented.

## Further engineering evidence

- [Phase-7 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE7_STRATEGY_FINAL_REPORT.md): strategy engine freeze.
- [V3.6 validation + freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_6H_FINAL_VALIDATION_AND_FREEZE.md): Strategy 2.0 freeze.
- [Strategy diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/strategy.md): comparison visual.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md): canonical/legacy authority record.
