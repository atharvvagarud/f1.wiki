# Strategy Engine

The strategy engine compares pit interventions (baseline factual
continuation vs candidate strategies) using paired simulation under an
explicit objective, with sampling uncertainty. It is decision support
under modeled assumptions: it compares, never prescribes, and there is
no optimizer module anywhere.

> [!NOTE]
> **At a glance**
>
> - **Answers:** how do candidate pit decisions compare from the same race state?
> - **Input:** one race state, candidate intervention set, objective.
> - **Output:** paired comparison and bootstrap verdict.
> - **Main limitation:** valid only within simulator scope.

> [!IMPORTANT]
> Strategy compares candidate decisions. It does not perform a global
> strategy search or prescribe one best strategy.

## Comparison, not prescription

A strategy query fixes a single-driver, single-decision intervention
set (stay out, pit now, pit next lap, compound options) and one
objective:

| Objective | Meaning |
|---|---|
| Maximize win probability | Highest simulator win-frequency point estimate |
| Maximize podium probability | Highest simulator podium-frequency point estimate |
| Minimize expected finish | Lowest expected finishing position |

Each comparison follows one pipeline:

1. Fix the candidate set and one objective.
2. Run baseline and candidates with shared random numbers, so deltas are paired.
3. Classify the paired result with a 2,000-resample paired bootstrap:

| Verdict | Meaning |
|---|---|
| Improvement | 95% interval sits fully above zero; candidate beats baseline beyond sampling noise |
| Degradation | 95% interval sits fully below zero; baseline beats candidate beyond sampling noise |
| Inconclusive | 95% interval covers zero; branches not separated |
| Uncertainty unavailable | Bootstrap interval withheld; no significance claim |

A 100-simulation comparison takes about one second locally. Outputs carry no best/recommended/optimal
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

Both families are mounted and consumed; both use the shared comparison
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

## Related

- [[What-If & Counterfactuals|What-If-and-Counterfactuals]]
- [[Monte Carlo Simulation]]
- [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]

## Further engineering evidence

- `FROZEN` [Phase-7 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE7_STRATEGY_FINAL_REPORT.md): strategy engine freeze.
- `FROZEN` [V3.6 validation + freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_6H_FINAL_VALIDATION_AND_FREEZE.md): Strategy 2.0 freeze.
- `FROZEN` [Strategy diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/strategy.md): comparison visual.
- `CURRENT` [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md): canonical/legacy authority record.
