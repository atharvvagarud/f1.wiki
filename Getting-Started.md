# Getting Started

Clone, set up, and run F1 Intelligence locally. Behavior is frozen;
this page covers setup and commands only.

## 1. Prerequisites

- **Python 3.11** (verify it first, since a system `python3` may be a
  non-functional shim or the wrong version).
- **Node 22** for the frontend.
- **Docker + Compose** for the deployable runtime.
- **Git**, with a **full clone**: the test suite's provenance guards read
  tags and commit history, so shallow or tagless checkouts will fail
  Tier-1. `git clone https://github.com/atharvvagarud/f1.git` fetches
  everything needed.

## 2. Python environment

```bash
python3.11 -m venv .venv && source .venv/bin/activate
make PYTHON=/path/to/python3.11 install-python-test   # exact pins + test deps
```

If `PYTHON` is unset, `make` uses `python3`; every Python target starts
with an interpreter preflight that fails fast on a broken interpreter.
When unsure, pass `make PYTHON=<venv-python> <target>` explicitly.

## 3. Frontend setup

```bash
make install-frontend   # reproducible npm ci (never plain npm install)
```

## Daily commands

```bash
make backend-dev     # API with reload
make backend-prod    # API, single process, no reload
make frontend-dev    # Next.js dev server
make build           # frontend production build
```

## 4. Checks and test suites

```bash
make preflight-source   # tracked-declarations gate (fresh-clone safe)
make ci                 # ordinary source-safe CI: Python + frontend
make science            # full scientific regression (~1 h, corpus required)
make preflight          # deployable gate: source + bundle + network-off
```

Collection is pinned at **5,319** tests. Tier-1 (`make ci`) runs the
source-safe subset on a plain checkout; Tier-3 (`make science`) runs the
complete suite and needs the canonical local corpus. See
[[Testing, Validation & Performance|Testing-Validation-and-Performance]] for
the tier split. A green Tier-1 never implies Tier-3.

> [!CAUTION]
> Tier-1 and source-safe CI do not imply Tier-3 scientific validation.
> Each tier answers a different question.

## Four environments, kept distinct

- **Ordinary source checkout**: what `git clone` gives you: source,
  tests, tracked evidence. Enough for Tier-1 and development.
- **Source-safe CI**: what GitHub Actions runs: the Tier-1 subset that
  needs no ignored data.
- **Full local scientific environment**: a checkout plus the canonical
  ignored corpus (`data/v2/`, caches). Required for Tier-3. The corpus
  cannot ship in git, which is why the tiers exist.
- **Deployable runtime artifacts**: the validated bundle
  (`runtime_artifacts/`, 1,939 files) with the frozen model, replay, and
  simulation inputs for Docker. Validate with
  `python scripts/prepare_runtime_artifacts.py --validate`; never commit it.

A fresh clone contains source and tracked evidence, not the ignored
scientific datasets or the runtime bundle. Do not expect Tier-3 or
Docker to work before those local prerequisites exist.

## Repository navigation

- `docs/INDEX.md` is the authoritative map: packages, tests, evidence,
  and docs per domain. Read it before broad file browsing.
- The repo keeps a regenerable knowledge graph (`graphify-out/`,
  ignored); `graphify query "<question>"` answers most "where is X"
  questions.
- Scientific and product behavior are frozen; `docs/` holds the
  engineering record and provenance behind every subsystem.

Deeper runtime and container material belongs to
[[Deployment & Operations|Deployment-and-Operations]].

## Related

- [[Testing, Validation & Performance|Testing-Validation-and-Performance]]
- [[Deployment & Operations|Deployment-and-Operations]]

## Further engineering evidence

- `CURRENT` [Development guide](https://github.com/atharvvagarud/f1/blob/master/docs/development/DEVELOPMENT.md): canonical commands and boundaries.
- `CURRENT` [Domain index](https://github.com/atharvvagarud/f1/blob/master/docs/INDEX.md): code/test/evidence map.
- `CURRENT` [Repository README](https://github.com/atharvvagarud/f1/blob/master/README.md): running locally and testing sections.
