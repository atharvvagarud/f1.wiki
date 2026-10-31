# Historical & Spatial Replay

Replay lets a user step through any served historical race and inspect
the exact factual state and the frozen model's cached prediction
at every checkpoint. It is deterministic history navigation, not
simulation: no Monte Carlo, no strategy, no what-if.

## Historical replay

Select a 2018–2024 race, load its canonical timeline, and navigate
chronologically (first/previous/next/last/jump/play/pause, 0.5x–8x).
At each of 9,644 exact checkpoints across 149 races, replay serves:

- the exact factual `RaceState` (roster plus observations available at or
  before the selected point T; never nearest-state substitution, rounding,
  forward-fill, or interpolation presented as inference);
- the frozen winner probabilities precomputed offline for that
  checkpoint and read back read-only.

Factual replay is fast and always available; predictions come
from the cache. Strict historical temporal semantics hold at every
layer, and a dedicated adversarial suite found no leakage.

## Probability timeline

Alongside frame-by-frame navigation, replay exposes the cached
prediction timeline: how the frozen model's snapshot evolved checkpoint
by checkpoint over a race. Like everything in replay, it reads frozen
outputs. It never re-derives or smooths them.

## Spatial track replay

Phase 12 added causal spatial replay to the frozen replay product:
telemetry-derived circuit and pit geometry, a resolver emitting
driver positions from the latest observation at or before replay time
only, an API synchronized to the replay frame, and an SVG renderer
synchronized to the same replay clock, plus historical race-status
context from the same frame. Cross-checked against an independent external circuit source.
Explicitly out of scope: sector polygons, trails, marker selection,
and any prediction or strategy change. Spatial replay visualizes
recorded and reconstructed positions; it invents none.

## Facts vs derived intelligence

Replay draws a hard line it never blurs:

- `OBSERVED` **Recorded facts**: canonical timeline rows, race control events,
  observed positions: what happened.
- `PREDICTED` **Reconstructed/model-derived intelligence**: synchronized frames,
  cached predictions, timelines: computed views over the facts, each
  with stated contracts and limitations.

![A recorded-race timeline with start, pit stop, and incident markers, a scrub cursor at lap T revealing a state card, and a separate blue panel with the prediction for that state](assets/illustrations/historical-replay.png)

*Replay reconstructs a historical race state at a chosen lap and shows the model output associated with that point.*

## Role in validation and analysis

Replay is where the platform's claims become inspectable: every
checkpoint is an auditable (state, prediction) pair, and the timeline
makes model behavior across a race visible. It feeds [[Monte Carlo Simulation]] anchors and strategy analysis only as factual starting
points, never as simulated futures.

## Related

- [[Prediction System]]
- [[Temporal Safety & Features|Temporal-Safety-and-Features]]
- [[Monte Carlo Simulation]]

## Further engineering evidence

- `FROZEN` [Phase-5 final report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE5_FINAL_REPORT.md): replay subsystem freeze.
- `FROZEN` [Phase-12 final report](https://github.com/atharvvagarud/f1/blob/phase12-spatial-replay/docs/PHASE12_FINAL_REPORT.md): spatial replay freeze.
- `FROZEN` [Replay workflow diagram](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/diagrams/replay-workflow.md): pipeline visual.
- `FROZEN` [Technical case study](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/TECHNICAL_CASE_STUDY.md): replay section.
