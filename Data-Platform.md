# Data Platform

The data platform turns raw historical F1 sources into typed, versioned,
leakage-safe canonical datasets. Features, models, replay, and simulation
read these datasets and nothing else.

## Purpose

Produce one authoritative, reproducible representation of F1 history:
every race, lap, pit stop, and context row with stable identities,
explicit time semantics, and machine-readable availability contracts, so
that no consumer can accidentally use information from the future.

## Sources

| Source | Role |
|---|---|
| FastF1 (pinned) | Rich lap-level timing, tyres, pits, weather, race control, results for 2018–2025 Race sessions |
| Jolpica / Ergast-compatible API | Historical metadata 1950–2025 (seasons, circuits, drivers, constructors, races, results, standings) |
| Legacy V1 checkpoint CSVs | Frozen regression baseline only: never a V2 input |

Source limitations (2018 sparsity, partial races, stale weather windows)
are recorded per stage in the dataset report, not smoothed over.

## Canonical datasets

Two tiers, one grain:

- **Tier-A (2018–2025)**: 173 championship Race sessions normalized into
  typed Parquet: races, results, driver laps, pit stops, stints, weather,
  race control, then enriched into **189,420 canonical driver-lap states**.
- **Tier-B (1950–2025)**: 76 seasons, 1,149 races, 25,784 result rows of
  historical metadata for identity cross-checks and past-only context.

Grain: one row per `(race_id, driver_id, lap_number)`, one driver, one
race, one observed lap, preserved exactly through every enrichment
stage. Clock: each row carries `state_time_s`, the lap-end session time;
every predictive-eligible field must be computable from information
observable at or before it.

> [!NOTE]
> **Definition**
>
> **Race state** is one consistent snapshot of a race at a point in
> time, built only from information available then. `RaceState` is
> the code object that carries it.

Canonical entities live under `data/v2/processed/` with per-season
partitions (`season=<YYYY>/`): raw entities, the derived
`driver_lap_state` family (pipeline stages D6 → D7 → D9), and
physically separated `race_driver_labels`. Telemetry was evaluated and deliberately deferred
from the canonical dataset (ADR-0001); that entity stays inactive.

![Three stages: raw race data with timing, positions, and events; a check-and-align step sorting records by format, order, and known time; and one clean race-state card for lap T](assets/illustrations/race-data-to-state.png)

*Raw race information is checked, aligned in time and converted into the state used by downstream models.*

## Contracts and reproducibility

- Availability classes (`PRE_RACE` … `LABEL_ONLY`) are machine-readable
  in `raceintel/contracts.py` and the pipeline schemas, as code, not prose.
- Ingestion is resumable and idempotent; every stage carries manifests,
  coverage counts, integrity checks, and provenance.
- Labels live in a side channel: feature builders take no label input,
  and nothing is imputed silently (missingness is measured and preserved).

## What lives where

| Surface | Contents | In git? |
|---|---|---|
| Raw/source caches | FastF1/Jolpica responses, caches | No: local, ignored |
| Canonical corpus | `data/v2/` processed Parquet, manifests, reports | No: local, ignored |
| Tracked legacy inputs | `data/processed/`, `data/interim/` CSVs | Yes: serving-path requirement |
| Evidence/results | Dataset reports, validation records, manifests | Yes: frozen record |

A fresh clone contains source and tracked evidence, not the full local
corpus. That split is architectural, and it is why source CI and full
science validation are separate tiers.

## Related

- [[Temporal Safety & Features|Temporal-Safety-and-Features]]
- [[Prediction System]]
- [[Model Lab & Evaluation|Model-Lab-and-Evaluation]]

## Further engineering evidence

- `CURRENT` [Data platform README](https://github.com/atharvvagarud/f1/blob/master/data/README.md): current entities, grain, clock, commands.
- `FROZEN` [Data platform architecture](https://github.com/atharvvagarud/f1/blob/v2-final/docs/DATA_PLATFORM_ARCHITECTURE.md): frozen D1–D11 record.
- `FROZEN` [Canonical dataset report](https://github.com/atharvvagarud/f1/blob/v2-final/docs/DATASET_V2_REPORT.md): measured coverage, quality, provenance.
- `FROZEN` [Phase-1 final validation](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE1_FINAL_VALIDATION.md): 44 findings, 0 failed.
