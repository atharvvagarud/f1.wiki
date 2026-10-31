# API, Frontend & Design

The product surface: a versioned HTTP API composing domain services,
and a Next.js UI rendering backend data under a strict design system.
Neither layer reconstructs race intelligence — both present what the
backend serves, with the same semantics notes attached.

The flow below follows one interaction from the user through the layers and back.

![Five numbered steps carrying a request down from user to structured result, with a single return arrow showing the interface presenting the result back up](assets/illustrations/api-frontend-flow.png)

*The frontend requests race intelligence through the API and renders the structured result returned by the backend.*

## API responsibility

`api/` is the HTTP/service boundary and the only layer importing
FastAPI. One composition seam, `register_routers(app)` in
`api/main.py`, mounts everything in explicit inclusion order:

| Family | Routes |
|---|---|
| System | `/health`, `/ready` |
| Legacy prediction | Frozen `/predict/*` routes (R4 path) |
| Core v2 | Races, states, winner snapshots |
| Replay | Frames, predictions, timelines, telemetry |
| Simulation | Race simulations |
| Strategy | `compare` (compat) + `compare-v3` (canonical) |
| Explanation | Single and timeline explanations |
| Analysis | Telemetry, spatial, counterfactuals, consensus, uncertainty |

Structure per domain is routes → service → schemas over `raceintel/`;
dependency direction is one-way into the science packages. This page
is a map, not a reference — endpoint details live in code and schemas.

## Frontend responsibility

Eleven product routes (Predict, Replay, Simulator, Strategy, Models,
About, Counterfactuals, Consensus, Uncertainty, Spatial, Pit-Wall)
plus static evidence dossiers. The frontend renders backend data; it
never reconstructs simulation or race-state logic, and every surface
repeats the backend's semantics notes (independent probabilities,
associational explanations, compared-not-prescribed strategy) rather
than softening them.

## Design system

One named direction governs all product UI: **brutalist motorsport
telemetry** — a dense race-control terminal, structural and factual,
readable under pressure. The frozen design system specifies colors,
typography, layout, elevation, shapes, and components (buttons, chips,
cards, inputs, navigation, tables); the root design tokens pin the
exact palette and type scale. Presentation-only by contract: no UI
work alters prediction, replay, or simulation semantics.

Related: [[Architecture]] for layer boundaries, [[Prediction System]]
and [[Monte Carlo Simulation]] for what the API serves,
[[Testing, Validation & Performance|Testing-Validation-and-Performance]] for the frontend gates
(node tests, typecheck, lint, production build).

## Further engineering evidence

- [Frontend design system](https://github.com/atharvvagarud/f1/blob/master/docs/FRONTEND_DESIGN_SYSTEM.md) — frozen design authority.
- [Design tokens](https://github.com/atharvvagarud/f1/blob/master/DESIGN.md) — palette and type scale.
- [Frontend README](https://github.com/atharvvagarud/f1/blob/master/frontend/README.md) — product UI contract.
- [Phase-9 final freeze](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE9_FINAL_FREEZE_REPORT.md) — Models/About surfaces freeze.
