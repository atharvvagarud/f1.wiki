# Temporal Safety & Features

The load-bearing engineering principle of the project: **a prediction at
race state T may use only information legitimately available at T.**
Here T is the exact lap-end time of the state being predicted.
Everything on this page exists to make violating that principle
structurally impossible rather than merely unlikely.

> [!NOTE]
> **Definition**
>
> **T** is the current point in the race being analysed.

## Why it matters

**Temporal leakage** is any use of information from after T in a
prediction at T. A model that glimpses the future produces metrics that look
excellent and mean nothing. Examples: a rival's later lap, a result already
decided, a label smuggled into a feature. Every evaluation claim in this
repository stands or falls on temporal discipline, so the discipline is
enforced by contracts, construction, and adversarial testing, not by care.

## The exact-T contract

- State is clocked at exact lap-end time T (`state_time_s`).
- Each driver is evaluated on their own prefix: only their laps at or
  before T.
- Rival observations must satisfy `state_time_s ≤ T`: same-lap future
  is forbidden, with no nearest-state substitution and no fall-forward.
- Field snapshots carry age provenance: how stale each rival's latest
  observation is, distinguished from the actual race gap.
- Deterministic ordering on `(state_time_s, lap_number, driver_id)` makes
  snapshots reproducible bit-for-bit.

Concrete example: for a lap-10 prediction, a rival's lap-10 time, recorded
seconds after our driver's lap-10 end, is future information and is
excluded; only laps completed at or before T are visible.

![A gate at lap T on a race timeline: past information flows through as allowed while future information piles up blocked](assets/illustrations/temporal-safety.png)

*A prediction at lap T may use information known by T, while later race events remain unavailable.*

## Features and registry

84 predictive features (set v8) span pace, gaps, rates and momentum,
field context, interactions, environment, and pre-race priors. Each has
a frozen definition (name, family, version, dtype, unit, exact source
fields, temporal rule, sync requirement, missingness policy) recorded in
the feature registry. No imputation is silent: missingness is measured
and preserved. Seven label definitions (v1) live behind the label
firewall. Feature calculators take no label input, verified statically.

## Validation mechanisms

- **Leakage + parity audit**: a dedicated adversarial stage attacked the
  complete feature/label pipeline across 20 frozen threat classes
  (same-driver future, cross-driver future, same-lap rival, future
  weather/control, label leakage, row-order dependence, and more),
  mutating sources just past the cutoff and proving earlier predictive
  state bit-identical. No leakage detected (evidence wording, never a
  guarantee).
- **Matrix contract**: the canonical prediction matrix (189,420 states ×
  84 features) is covered by build, immutability, and ablation-config
  contracts.
- **Regression**: temporal, parity, and mutation-invariance suites run in
  every validation tier.

## Related

- [[Prediction System]]
- [[Model Lab & Evaluation|Model-Lab-and-Evaluation]]
- [[Data Platform]]

## Further engineering evidence

- `FROZEN` [Temporal semantics contract](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE2_TEMPORAL_SEMANTICS.md): the authoritative F1 contract.
- `FROZEN` [Feature registry](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE2_FEATURE_REGISTRY.md): definitions and parity skeleton.
- `FROZEN` [Phase-2 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE2_FINAL_REPORT.md): engine freeze, matrix, leakage evidence.
- `FROZEN` [Leakage + parity audit](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE2_LEAKAGE_PARITY_AUDIT.md): 20-class adversarial record.
