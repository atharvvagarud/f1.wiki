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

![A current race state branching into five labeled capabilities: predict who is likely to win, replay what happened by this lap, simulate what could happen next, compare how decisions perform, explain why the output changed](https://raw.githubusercontent.com/wiki/atharvvagarud/f1/assets/illustrations/platform-overview.png)

*One race state feeds prediction, replay, simulation, strategy comparison and explanation.*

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
- [[Data Platform]]
- [[Temporal Safety & Features|Temporal-Safety-and-Features]]
- [[Prediction System]]
- [[Model Lab & Evaluation|Model-Lab-and-Evaluation]]
- [[Historical & Spatial Replay|Historical-and-Spatial-Replay]]
- [[Monte Carlo Simulation]]
- [[Strategy Engine]]
- [[What-If & Counterfactuals|What-If-and-Counterfactuals]]
- [[Consensus, Uncertainty & Explainability|Consensus-Uncertainty-and-Explainability]]
- [[API, Frontend & Design|API-Frontend-and-Design]]
- [[Testing, Validation & Performance|Testing-Validation-and-Performance]]
- [[Deployment & Operations|Deployment-and-Operations]]
- [[Development History]]

## Further engineering evidence

- [Repository README](https://github.com/atharvvagarud/f1/blob/master/README.md) — product, results, running locally.
- [Technical case study](https://github.com/atharvvagarud/f1/blob/v2-final/docs/case-study/TECHNICAL_CASE_STUDY.md) — full depth with evidence and mathematics.
- [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md) — authoritative map of code, tests, evidence, and docs.
