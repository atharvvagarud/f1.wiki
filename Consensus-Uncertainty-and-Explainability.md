# Consensus, Uncertainty & Explainability

Three lenses on the same question — "how much should I trust this
output?" — each with measured answers and stated boundaries. The
standing principle: explanation layers explain structured outputs;
they never invent race intelligence, and nothing here is causal.

The diagram below shows the three checks a result passes before it is explained.

![Model outputs entering three check cards — two-path agreement, count precision with simulator sensitivity marked not established, and log-odds factors — flowing into one structured explanation](assets/illustrations/uncertainty-explainability.png)

*The system reports uncertainty and explanatory factors from structured model outputs rather than inventing new race facts.*

## Consensus and disagreement (V3.8)

Model × simulation consensus compares the frozen winner model's
snapshot against Monte Carlo outcome distributions over the same
anchor: agreement and disagreement metrics, alignment checks, and a
product API/UI surface. It measures whether two independent
intelligence paths — one predictive, one simulative — see the state
the same way. Frozen with exact metric definitions; the underlying
V3.1–V3.7 science it compares was left untouched.

## Uncertainty, with an honest asymmetry (V3.9)

Uncertainty intelligence ships two measured capabilities and one
explicit non-capability:

- **Model × simulation disagreement** — supported, measured, runtime
  available, product presented; exact parity with the frozen V3.8
  metric definitions revalidated at freeze.
- **Monte Carlo sampling precision** — supported, measured, runtime
  available: exact proportion estimates with standard errors and
  Wilson intervals, boundary cases valid.
- **Simulator sensitivity** — framework defined, provenance
  insufficient, zero executable parameter ranges: **NOT EXECUTABLE**,
  presented in product as NOT ESTABLISHED. No numeric values were
  created. The page deliberately says what is unknown.

## Explainability (Phase 8)

Two frozen explanation types over the frozen winner model:

- **Local checkpoint explanations** — one score, one driver, one
  checkpoint, decomposed exactly in model log-odds
  (`z = intercept + Σ contributions`, residual 0.0): top positive and
  negative feature contributions, served on demand in ~22 ms. No
  retraining, no recalibration, no SHAP, no labels read, no 2025.
- **Global explanations** — permutation-based feature importance over
  the frozen model, explicitly **in-sample** (pre-freeze fit; no fold
  estimators survive, retraining forbidden).
- **Timeline explanations** difference consecutive checkpoints so
  prediction changes across a race are legible.

All of it is associational log-odds — which features pushed the
model's score which way — never causal claims and never probability
increments.

Related: [[Model Lab & Evaluation|Model-Lab-and-Evaluation]] for the model being explained,
[[Monte Carlo Simulation]] for the sampling underneath uncertainty,
[[Strategy Engine]] for uncertainty in comparisons.

## Further engineering evidence

- [V3.8 final freeze](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_8_FINAL_FREEZE.md) — consensus programme freeze.
- [V3.9 uncertainty final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_9_UNCERTAINTY_INTELLIGENCE_FINAL.md) — U1/U2/U3 verdicts.
- [Global explainability](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE8_E3_GLOBAL_EXPLAINABILITY_REPORT.md) — frozen-model analysis.
- [Local explainability](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE8_E4_LOCAL_EXPLAINABILITY_REPORT.md) — exact log-odds decomposition.
