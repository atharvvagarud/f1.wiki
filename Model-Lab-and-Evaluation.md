# Model Lab & Evaluation

Model Lab is the frozen science infrastructure for developing,
comparing, and selecting winner-prediction models, plus the live
serving seam the production API reads through. Every model claim in the
repository traces to its protocol, splits, and frozen verdicts.

> [!NOTE]
> **At a glance**
>
> - **Answers:** how are winner models compared and selected?
> - **Input:** frozen feature matrix and chronological evaluation protocol.
> - **Output:** retained serving model plus frozen evaluation verdicts.
> - **Main limitation:** the 2025 holdout was evaluated once and stays sealed from serving.

## Purpose

Separate model *science* (which estimator, trained how, evaluated on
what, selected by which rule) from model *serving* (one frozen artifact,
one fixed feature order). Science is reproducible from the record;
serving never retrains.

## Frozen tasks and splits

- Task: per-driver binary winner probability (`is_winner` under
  eligibility), on the ALL_84 temporally-safe feature set.
- Development: expanding-window chronological folds over 2018–2024
  (149 races). Splits are never random.
- Protected holdout: the 2025 season (24 races), evaluated exactly once
  under a predeclared protocol, then sealed. No serving path touches it.

> [!CAUTION]
> The 2025 holdout was evaluated exactly once, then sealed. No serving
> path touches it; serving it would break the holdout seal.

## Race-level vs state-level evaluation

Model Lab computes metrics pooled over states and aggregated
race-macro. Headlines use race-macro aggregation so a 60-lap race does
not outweigh a 40-lap one. Probability metrics (log loss, Brier) are
primary; Top-k summaries are reported alongside, never alone.

## Baselines, calibration, selection

- Baselines span single models, bagged trees, and nonlinear candidates
  under one harness with fixed seeds and fingerprints.
- Calibration (whether predicted probabilities match observed
  frequencies) was tested, not assumed: Platt and isotonic alternatives
  did not improve development probability quality under the predeclared
  rule, so the frozen model ships **RAW and uncalibrated**. No
  calibrator is fitted or applied.
- Selection followed frozen verdicts per stage; the serving model was
  never promoted on intuition.

| Dimension | What it measures | Headline |
|---|---|---|
| Race-macro aggregation | Per-race results pooled without lap-count bias | Headline aggregation form |
| Probability metrics | Probability quality, primary over summaries | Log loss 0.0680, Brier 0.0200 |
| Top-k summaries | Winner ranked in top 1 or top 3 | Top-1 79.6%, Top-3 97.9% |
| Calibration | Whether probabilities match observed frequencies | Ships RAW, uncalibrated |
| Selection rule | Frozen per-stage verdicts, never intuition | Serving model retained at every research stage |

![Three model cards tested on the same races, measured with one shared four-category scorecard, then compared as three completed scorecards](assets/illustrations/model-comparison.png)

*Every model is tested on the same races and measured with the same rules before results are compared.*

## The frozen serving model

LogisticRegression (C=0.01, lbfgs) on ALL_84 RAW, retained as the
serving model through multi-model screening (V3.3), ensemble research
(V3.4), and outcome-distribution work (V3.5). XGBoost survives only as
a diversity / research candidate; HGB and Extra Trees were rejected. No
serving promotion occurred in any V3 stage: the frozen artifact is
unchanged.

Headline 2025 holdout (race-macro): log loss 0.0680, Brier 0.0200,
Top-1 79.6%, Top-3 97.9%.

## Reproducibility

Fixed project seed, fingerprinted model spec, pinned serving SHA
(verified in CI), chronological protocol, and machine-readable
experiment records make every number re-derivable. Retraining is
forbidden: there are no surviving fold estimators.

## Related

- [[Prediction System]]
- [[Temporal Safety & Features|Temporal-Safety-and-Features]]

## Further engineering evidence

- `FROZEN` [Final model card](https://github.com/atharvvagarud/f1/blob/v2-final/docs/MODEL_LAB_FINAL_MODEL_CARD.md): spec, semantics, holdout.
- `FROZEN` [Model Lab final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/MODEL_LAB_FINAL_REPORT.md): development record.
- `FROZEN` [V3.3 multi-model final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_3_FINAL_REPORT.md): serving model retained.
- `FROZEN` [V3.4 ensemble final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_4_FINAL_REPORT.md): ensemble verdicts.
- `FROZEN` [V3.5 outcome-distribution final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_5_FINAL_REPORT.md): threshold-probability verdicts.
