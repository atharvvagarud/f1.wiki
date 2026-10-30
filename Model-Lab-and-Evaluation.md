# Model Lab & Evaluation

Model Lab is the frozen science infrastructure for developing,
comparing, and selecting winner-prediction models — plus the live
serving seam the production API reads through. Every model claim in the
repository traces to its protocol, splits, and frozen verdicts.

## Purpose

Separate model *science* (which estimator, trained how, evaluated on
what, selected by which rule) from model *serving* (one frozen artifact,
one fixed feature order). Science is reproducible from the record;
serving never retrains.

## Frozen tasks and splits

- Task: per-driver binary winner probability (`is_winner` under
  eligibility), on the ALL_84 temporally-safe feature set.
- Development: expanding-window chronological folds over 2018–2024
  (149 races) — never random splits.
- Protected holdout: the 2025 season (24 races), evaluated exactly once
  under a predeclared protocol, then sealed. No serving path touches it.

## Race-level vs state-level evaluation

Metrics are computed both pooled over states and aggregated
race-macro; headlines use race-macro aggregation so a 60-lap race does
not outweigh a 40-lap one. Probability metrics (log loss, Brier) are
primary; Top-k summaries are reported alongside, never alone.

## Baselines, calibration, selection

- Baselines span single models, bagged trees, and nonlinear candidates
  under one harness with fixed seeds and fingerprints.
- Calibration was tested, not assumed: Platt and isotonic alternatives
  did not improve development probability quality under the predeclared
  rule, so the frozen model ships **RAW and uncalibrated** — no
  calibrator fitted or applied.
- Selection followed frozen verdicts per stage; the serving champion was
  never promoted on vibes.

![Three candidate models flowing through the same frozen splits and metrics checkpoint into a compare station that retains one box on evidence](assets/illustrations/model-comparison.png)

*Candidate models run through the same frozen splits and metrics, so the retained model is chosen on evidence.*

## The frozen champion

LogisticRegression (C=0.01, lbfgs) on ALL_84 RAW — retained as champion
through multi-model screening (V3.3), ensemble research (V3.4), and
outcome-distribution work (V3.5). XGBoost survives only as a diversity /
research candidate; HGB and Extra Trees were rejected. No serving
promotion occurred in any V3 stage: the frozen artifact is unchanged.

Headline 2025 holdout (race-macro): log loss 0.0680, Brier 0.0200,
Top-1 79.6%, Top-3 97.9%.

## Reproducibility

Fixed project seed, fingerprinted model spec, pinned serving SHA
(verified in CI), chronological protocol, and machine-readable
experiment records make every number re-derivable. Retraining is
forbidden: there are no surviving fold estimators, and the freeze is
the freeze.

Upstream: [[Temporal Safety & Features|Temporal-Safety-and-Features]] guarantees the matrix being
evaluated. Downstream: [[Prediction System]] serves the frozen winner.

## Further engineering evidence

- [Final model card](https://github.com/atharvvagarud/f1/blob/v2-final/docs/MODEL_LAB_FINAL_MODEL_CARD.md) — spec, semantics, holdout.
- [Model Lab final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/MODEL_LAB_FINAL_REPORT.md) — development record.
- [V3.3 multi-model final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_3_FINAL_REPORT.md) — champion retained.
- [V3.4 ensemble final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_4_FINAL_REPORT.md) — ensemble verdicts.
- [V3.5 outcome-distribution final](https://github.com/atharvvagarud/f1/blob/v3-final/docs/V3_5_FINAL_REPORT.md) — threshold-probability verdicts.
