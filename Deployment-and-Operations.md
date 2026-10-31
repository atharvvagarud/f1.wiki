# Deployment & Operations

How the frozen system ships and runs: a validated artifact bundle
baked into two boring containers. No database, no queue, no
orchestrator. None was needed, so none exists.

> [!NOTE]
> **Definition**
>
> A **runtime artifact** is a frozen, validated build input staged for
> deployment: model, caches, parameters. The bundle is local-only and
> never committed.

The diagram below shows the path from repository to running application.

![Source repository through build, validated bundle, and backend plus frontend containers to a running application, with the local research dataset in a detached crate](assets/illustrations/deployment-runtime-flow.png)

*The deployable runtime packages the application and required runtime artifacts, while the research dataset remains part of the local scientific environment.*

## Source checkout vs deployable runtime

A source checkout (what `git clone` gives) is not a runnable product.
The deployable runtime is source **plus** the validated bundle:

- `make preflight-source` gates the tracked-declarations contract
  (fresh-clone safe).
- `make preflight` gates the deployable contract: source plus bundle
  plus network-off operation.

GitHub Actions intentionally validates only the ordinary source
contract (Tier-1 + frontend). Heavy deployable validation (bundle,
images, Compose smoke) runs locally, never in CI, because no
CI-accessible bundle distribution exists. A fake workflow would be
worse than none.

## Runtime artifacts

`scripts/prepare_runtime_artifacts.py` stages frozen Phase 1–9+
outputs into `runtime_artifacts/` (1,939 files, ~158 MB): model,
replay caches, simulation parameters, strategy/counterfactual caches.
The packager is deterministic and manifest-driven; `--validate` checks
the contract read-only (hashes, sizes, identity anchors, scope) and is
the first command in every deploy flow. Canonical sources are
byte-identical before and after staging. The bundle is local-only and
never committed.

## Packaging

- **Backend image**: Python 3.11, non-root, read-only, network
  ingestion off; serves :8000. The frozen serving joblib (SHA-pinned,
  verified in CI and at container build) deserializes through the
  existing safe path.
- **Frontend image**: Node 22 production build served on :3000;
  `NEXT_PUBLIC_API_BASE` is required build-time config.
- **Compose**: exactly two services, no volumes: images carry baked
  artifacts, so up/down validates the real bundle rather than host
  leakage.

Validated installs (Python 3.11.15, Node 22) were proven by real
install runs, not README prose.

## Serving provenance and boundaries

Every deployable claim is checkable: serving-model SHA, readiness
gate (all checks passing), endpoint and workflow smoke, Compose
validation record.
Boundaries hold in production as in development: 2025 stays
unserved, telemetry stays out of the canonical path, and the
compatibility shims (`ml/`, `v2/`) ship because live paths require
them.

## Related

- [[Testing, Validation & Performance|Testing-Validation-and-Performance]]
- [[Getting Started]]

## Further engineering evidence

- `FROZEN` [Runtime artifact contract](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE10_P10_1A_RUNTIME_ARTIFACT_CONTRACT.md): packaging contract.
- `FROZEN` [Runtime bootstrap contract](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE10_P10_1B_RUNTIME_BOOTSTRAP_CONTRACT.md): version contracts.
- `FROZEN` [Compose validation](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE10_P10_1E_COMPOSE_RUNTIME_VALIDATION.md): two-service proof.
- `FROZEN` [CI design](https://github.com/atharvvagarud/f1/blob/v2-final/docs/PHASE10_P10_2_CONTINUOUS_INTEGRATION.md): why CI stays source-only.
