# Consensus, Uncertainty & Explainability

Three lenses on one question: "how much should I trust this
output?" Each gives measured answers with stated boundaries. The
standing principle: explanation layers explain structured outputs;
they never invent race intelligence, and nothing here is causal.

> [!NOTE]
> **At a glance**
>
> - **Answers:** how much should a reader trust and interpret an output?
> - **Input:** structured model and simulation outputs.
> - **Output:** consensus measures, uncertainty bounds, explanatory factors.
> - **Main limitation:** explanations are associational; simulator sensitivity is NOT ESTABLISHED.

The diagram below shows the three checks a result passes before it is explained.

![Model outputs entering three check cards (two-path agreement, count precision with simulator sensitivity marked not established, and log-odds factors) flowing into one structured explanation](assets/illustrations/uncertainty-explainability.png)

*The system reports uncertainty and explanatory factors from structured model outputs rather than inventing new race facts.*

| Lens | Question it answers | Status |
|---|---|---|
| Consensus | Do the model and the simulator see the state the same way? | Supported, frozen (V3.8) |
| Uncertainty | How precise are the sampled estimates? | Supported for disagreement and sampling precision; sensitivity NOT ESTABLISHED (V3.9) |
| Explainability | Which factors pushed the model's score? | Supported, associational only (Phase 8) |

V3.8 and V3.9 are programme markers in the development record, not separate product versions.

## Consensus and disagreement (V3.8)

Model × simulation consensus compares the frozen winner model's
snapshot against Monte Carlo outcome distributions over the same
anchor: agreement and disagreement metrics, alignment checks, and a
product API/UI surface. It measures whether two independent
intelligence paths, one predictive and one simulative, see the state
the same way. Frozen with exact metric definitions; the underlying
V3.1–V3.7 science it compares was left untouched.

## Uncertainty and its limits (V3.9)

Uncertainty intelligence ships two measured capabilities and one
explicit non-capability:

- **Model × simulation disagreement**: supported, measured, runtime
  available, product presented; exact parity with the frozen V3.8
  metric definitions revalidated at freeze.
- **Monte Carlo sampling precision**: supported, measured, runtime
  available: exact proportion estimates with standard errors and
  Wilson intervals, boundary cases valid.
- **Simulator sensitivity**: framework defined, provenance
  insufficient, zero executable parameter ranges: **NOT EXECUTABLE**,
  presented in product as NOT ESTABLISHED. No numeric values were
  created. What is unknown is stated, not hidden.

## Explainability (Phase 8)

Two frozen explanation types over the frozen winner model:

- **Local checkpoint explanations**: one score, one driver, one
  checkpoint, decomposed exactly in model log-odds
  (`z = intercept + Σ contributions`, residual 0.0): top positive and
  negative feature contributions, served on demand in ~22 ms. No
  retraining, no recalibration, no SHAP, no labels read, no 2025.
- **Global explanations**: permutation-based feature importance
  (importance measured by shuffling each feature) over
  the frozen model, explicitly **in-sample** (pre-freeze fit; no fold
  estimators survive, retraining forbidden).

> [!WARNING]
> Global explanations are explicitly in-sample: fitted pre-freeze, with
> no surviving fold estimators. Retraining is forbidden.
- **Timeline explanations** difference consecutive checkpoints so
  prediction changes across a race are visible.

All of it is associational log-odds: which features pushed the
model's score which way. Never causal claims, never probability
increments.

> [!IMPORTANT]
> Explanations describe structured model outputs. They never invent new
> race facts or establish causal effects.

## Related

- [[Model Lab & Evaluation|Model-Lab-and-Evaluation]]
- [[Monte Carlo Simulation]]
- [[Strategy Engine]]

## Further engineering evidence

- `FROZEN` [V3.8 final freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_8_FINAL_FREEZE.md): consensus programme freeze.
- `FROZEN` [V3.9 uncertainty final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_9_UNCERTAINTY_INTELLIGENCE_FINAL.md): U1/U2/U3 verdicts.
- `FROZEN` [Global explainability](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE8_E3_GLOBAL_EXPLAINABILITY_REPORT.md): frozen-model analysis.
- `FROZEN` [Local explainability](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE8_E4_LOCAL_EXPLAINABILITY_REPORT.md): exact log-odds decomposition.
