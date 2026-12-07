# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this is

Microtensor is a Bittensor subnet (mainnet netuid 129, `finney`). Miners fine tune an arena's base model and submit a system (specialist model + optional harness, router and escalation). They run their own evaluation on their own GPU and upload a signed transcript. Validators replay every transcript on CPU, grade it, apply GPU spot checks (exact token match, run by the owner's coordinator or by a validator with the profile's card), zero duplicates, score two pools and set weights. README.md sections 3 to 7 are the spec for the mechanism; read them before changing scoring or the epoch pipeline.

## Commands

```bash
pip install -e ".[validator,dev]"   # validator extra is needed for most modules to import
ruff check .                         # CI gate
ruff format --check .                # CI runs this but does not fail on it
mypy microtensor_subnet              # strict; CI gate
pytest tests -q                      # see note below
pytest tests/path/test_x.py::test_name -q
python -m build --wheel              # CI checks the wheel carries mt, mt-validator, mt-operator and neurons/
docker build -f deploy/Dockerfile.validator .   # also Dockerfile.sandbox, .runner, .replayer
```

`tests/` is in `.gitignore` on purpose: the suite is kept out of the published repository, and CI and the release workflow skip it when the directory is absent. It must still pass locally before a release is tagged. Do not commit a `tests/` directory.

CI also asserts that `scoring.pools.POOL_SHARES` sums to 1, that `RANK_PAYOUT` is non-increasing, that every entry in `artifact.contract.ALLOWED_PACKAGES` is pinned to a version, and that every module under `microtensor_subnet` imports.

## Entry points

All roles go through one argparse CLI, `microtensor_subnet/cli/main.py` (`mt`). Each `cli/*.py` module has a `register(subparsers)` function.

- `mt submit ...`: manifest, validate, pay, commit, reveal, status (`cli/submit.py`)
- `mt miner run|token|upload|replay|appeal`: the miner runs its own evaluation (`cli/miner.py` → `validator/runner.py`)
- `mt epoch loop|run|register-key|relay-token`: the validator (`cli/epoch.py` → `validator/epoch.py`). `mt epoch probe` checks inference operators against withheld items.
- `mt operator ...`: inference operators that serve certified systems (`cli/operator.py` → `serving/`)
- `mt check-model`, `mt envelope check`: miner-side pre-checks
- `mt-validator` and `mt-operator` (`neurons/`) are thin wrappers that put `epoch loop` or `operator run` in front of argv.

## Architecture

- `core/constants.py` holds `RELEASE_VERSION` and `MECHANISM_VERSION`, plus network defaults that can be overridden with `MT_*` environment variables (`MT_NETWORK`, `MT_NETUID`, `MT_SERVER_URL`, `MT_COORDINATOR_URL`, ...). `core/` also holds items, hashing, hardware profiles (`P1`, `P2`, `P3`, `K`, `C` in `core/profiles.py`), transcripts and signed reports.
- `chain/`: the bittensor client, on-chain commitments, epoch and round windows and seeds, metagraph, and weight quantisation. `chain/offline.py` provides an `OfflineClient` with deterministic block hashes, used to run without a chain.
- `artifact/`: the submission contract. `contract.py` defines the sandbox HTTP routes (`/harness/run`, `/system/run`, `/decide`, `/escalation/repair`, ...), file layouts and `ALLOWED_PACKAGES`. `validate.py` loads and checks the manifest.
- `validator/`: the epoch pipeline.
  - `epoch.py` (`MinerModeRunner`) runs one epoch from end to end: load the context, pull from the mirror by sha256, replay, grade, spot checks, duplicates, arena conditions, pool scores, signed report, weights. It also keeps weight state per network and netuid: settled, kept and burn rounds.
  - `runner.py` is the miner side. It runs the submission in pinned containers behind a recording gateway and builds and uploads the transcript.
  - `replay.py` and `sandbox/` replay the frozen harness code with no network and a frozen clock (libfaketime), answering model calls from the transcript and recomputing tool responses.
  - `spotcheck.py` reads the coordinator's signed reports. `rerun/` is the spot check code that a validator with a GPU runs itself.
  - `duplicates.py` compares models and routers with earlier commits. `grade.py`, `score.py` and `compress*.py` hold the arena graders.
- `scoring/`: Wilson lower bounds (`stats.py`), the two pools and the rank payout (`pools.py`: `slm` 60% and `system` 40%, top five paid 40/25/15/12/8, unpaid shares burned to the owner hotkey), arena conditions, and SQL grading (`sql.py`, `sql_child.py`).
- `serving/`: the inference operator host (`host/`), gateway wire protocol (`wire/`), probes, receipts, daily settlement, and `update.py`. `update.py` is the self-updater: it installs only `ghcr.io/microtensor-io/validator` images that are cosign-signed by `images.yml` on main and are newer than `RELEASE_VERSION`.
- `rigs/`: compute mining (GPU pool attestation, sessions and checks). It is excluded from mypy and from most ruff rules in `pyproject.toml`, and it has its own `__version__` and settings. Treat it as a separate subsystem.
- `deploy/`: Dockerfiles and compose files.
  - `Dockerfile.sandbox` and `Dockerfile.replayer` generate their pip pins from `artifact/contract.py:ALLOWED_PACKAGES`, so editing that dict changes what miner code may import.
  - The validator container runs as uid 10001 and bind-mounts `/var/lib/microtensor` at the same path, so replayer containers it starts through the Docker socket see the same files.

## Versioning and rules changes

- `RELEASE_VERSION` moves with every release, including bug fixes. It is the single source of truth for the wheel version (setuptools dynamic attr), the image label and the release tag. `release.yml` refuses a `vX.Y.Z` tag that disagrees with it.
- `MECHANISM_VERSION` moves only when admission or scoring rules change. Validators on different values measure the same round differently, so a change has to activate at the same block on every host. Do not bump it for refactors or fixes.
- Epochs that have already settled are never recomputed under new rules. Keep old behaviour available where a settled epoch depends on it.
- Grading determinism matters across validators: every validator must reach the same score from the same inputs. Avoid anything machine-dependent in grading and scoring paths, such as wall-clock time, unordered iteration or float summation order (the code uses `math.fsum`).
- `bittensor` is pinned `<11` on purpose. See the comment in `pyproject.toml` before raising the cap.

## Conventions

- Python 3.10+, `from __future__ import annotations` at the top of modules, `Final` for module constants, frozen slotted dataclasses, ruff line length 100.
- Comments are rare and explain why, often with the incident that caused a rule (see `pyproject.toml` and `.gitignore`). Follow that style rather than adding docstrings that restate the code.
- Commit subjects are plain sentences describing the behaviour change from the user's point of view, e.g. "Zero miners with no spot check and keep the settled weights when no report comes". They do not use conventional-commit prefixes. A release bump appears as "Bump the release to X.Y.Z".
- Never commit runtime state (`state/`, `*.sqlite`, `*.db`), corpora (`*.jsonl` other than `tasks/reference_fingerprints`), artifacts and caches, `.env` files, or wallets. A corpus in git is one that miners can train against.
