# F1 Intelligence Wiki

F1 Intelligence is a frozen, reproducible Formula 1 race-intelligence
platform: lap-by-lap winner prediction, historical replay, Monte Carlo
simulation, and strategy comparison over frozen F1 data — with
temporal-leakage safety enforced by construction.

## What the platform does

| Capability | In brief |
|---|---|
| Predict | Per-driver win probabilities from a frozen model at any exact race anchor |
| Replay | Step through 149 races (2018–2024) at 9,644 exact checkpoints with cached predictions |
| Simulate | Up to 10,000 stochastic race trajectories from any factual state |
| Compare | Baseline-vs-candidate pit interventions with paired uncertainty |
| Explain | Exact log-odds decomposition of any served prediction |
| Explore | Counterfactuals, consensus, uncertainty, spatial track replay, pit-wall workspace |

## Where to start

1. [[Project Overview]] — what the system is and why it is built this way.
2. [[Getting Started]] — clone, set up, and run it locally.
3. [[Architecture]] — how the codebase is organized and where things live.
4. Domain pages (below) — one system at a time, each with links to evidence.

## Wiki vs repository docs

**This Wiki** is human-facing explanation and navigation. It distills the
system; it is not the record.

**Repository `docs/`** is the versioned engineering and scientific record:
phase reports, freeze reports and manifests, experiment records, ADRs, and
provenance. Nothing here replaces it — every Wiki page links back to the
repository evidence it synthesizes.

Newcomers: learn the system here. Contributors and auditors: verify claims
against `docs/` and `results/` in the repository.

## All pages

- [[Project Overview]]
- [[Getting Started]]
- [[Architecture]]
- Data Platform _(planned)_
- Temporal Safety & Features _(planned)_
- Prediction System _(planned)_
- Model Lab & Evaluation _(planned)_
- Historical & Spatial Replay _(planned)_
- Monte Carlo Simulation _(planned)_
- Strategy Engine _(planned)_
- What-If & Counterfactuals _(planned)_
- Consensus, Uncertainty & Explainability _(planned)_
- API, Frontend & Design _(planned)_
- Testing, Validation & Performance _(planned)_
- Deployment & Operations _(planned)_
- Development History _(planned)_

## Further engineering evidence

- [Repository README](https://github.com/atharvvagarud/f1/blob/master/README.md) — product, results, running locally.
- [Technical case study](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/TECHNICAL_CASE_STUDY.md) — full depth with evidence and mathematics.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md) — authoritative map of code, tests, evidence, and docs.
