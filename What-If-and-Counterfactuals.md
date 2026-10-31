# What-If & Counterfactuals

What-if analysis explores alternative race scenarios as controlled
counterfactual interventions: change one thing about a factual state,
simulate both branches under identical discipline, and compare. The
governing question is which alternate futures can be simulated *without*
using information from after T (the point being analysed), inventing
unsupported mechanics, or overstating causal validity.

> [!NOTE]
> **At a glance**
>
> - **Answers:** what does a controlled alternate scenario produce?
> - **Input:** one factual race state plus one intervention.
> - **Output:** comparison between modeled branches.
> - **Main limitation:** both post-intervention branches are modeled, not historical fact.

> [!NOTE]
> **Definition**
>
> A **counterfactual** is a modeled alternate race continuation produced
> by changing one intervention at T and simulating forward under stated
> assumptions.

## Baseline vs intervention

Every analysis fixes an `OBSERVED` factual baseline (a causal
historical race state at T) and one or more interventions (strategy
changes, scenario variations). Both branches run through the same
execution engine with paired discipline; outputs are `COUNTERFACTUAL`
branch-vs-branch comparisons with stated orientation (e.g.,
position-gain direction is contractually fixed, not inferred per
case).

Each analysis follows one process:

1. Establish the factual baseline at T.
2. Apply one intervention.
3. Compare the two modeled branches.

## Controlled scenario analysis

Interventions are constrained by contract. Eligible scenario types,
validity rules, and transition semantics are frozen, and the runtime
exposes availability checks so callers learn what is analyzable before
paying for simulation. An empirical check evaluated whether refinement
was warranted and concluded it was not. The frozen engine remains
validated; the unneeded extension was explicitly skipped rather than
half-built.

![A solid recorded-race line to point T splitting into dashed baseline and changed-scenario branches ending in two blank result cards for comparison](assets/illustrations/counterfactual-comparison.png)

*What-if analysis changes one intervention after an observed race state and compares two modeled continuations.*

## Interpretation

Counterfactual outputs are **modeled alternate outcomes under stated
assumptions**: "under the simulator's dynamics, branch B beats branch
A by X." They are never statements about what definitely would have happened.
They inherit every simulator limitation (deferred weather, safety-car,
reliability, traffic dynamics), plus one counterfactual caveat. The
further a scenario strays from supported mechanics, the less its
numbers mean. The contracts say what is supported; outside them, the
system declines rather than improvises.

> [!CAUTION]
> Post-T branches are modeled alternatives. Neither continuation is
> historical fact.

## Related

- [[Strategy Engine]]
- [[Monte Carlo Simulation]]

## Further engineering evidence

- `FROZEN` [V3.7 counterfactual contract](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_7A_COUNTERFACTUAL_LANDSCAPE_AND_SCIENTIFIC_CONTRACT.md): landscape and scientific contract.
- `FROZEN` [V3.7 validation + freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_7H_FINAL_VALIDATION_FREEZE.md): engine freeze, empirical check.
- `FROZEN` [V3.7 execution engine](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_7C_COUNTERFACTUAL_EXECUTION_ENGINE.md): execution semantics.
