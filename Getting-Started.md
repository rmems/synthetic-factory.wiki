# Getting Started

## Prerequisites

- Python 3.14 or newer (matches GitHub Actions; see `REVIEW.md`).
- No third-party runtime dependencies: `pyproject.toml` declares
  `dependencies = []`. Pipelines and tests use the Python standard library only.
- Git, for cloning the repo and fetching the historical prompt-lane tag.

## Clone and verify

```bash
git clone https://github.com/rmems/synthetic-factory.git
cd synthetic-factory
```

Run the full gate locally (commands from `REVIEW.md`; run from the repo root):

```bash
python -m compileall -q pipelines scripts tests .claude/skills/run-synthetic-factory/driver.py
python3 -m unittest discover -s tests -p 'test_*.py' -q
python3 .claude/skills/run-synthetic-factory/driver.py smoke
python3 pipelines/census.py tests/fixtures/mini-run
```

Notes:

- The full unit suite is large (CLAUDE.md notes on the order of 3,700 tests
  and a 15–30 minute local run; CI budgets 20 minutes). For a fast sanity
  check, the `driver.py smoke` operator check and the census on the mini-run
  fixture are the quickest signals.
- `python3 pipelines/validate_run.py tests/fixtures/mini-run` exits nonzero
  **by design**: the fixture intentionally contains one malformed JSON record
  and its structural validator must fail and identify a JSON parse error
  (see `REVIEW.md`).
- GitHub Actions runs these checks on pull requests and `main`
  (`.github/workflows/python.yml`, `.github/workflows/python-smoke.yml`);
  `qodana.yml` and `hf-release-verify.yml` are the other workflows.
- `python.yml` also has a `lint` job ("ruff correctness gate", #454) that the
  `unittest (Python 3.14)` job requires to succeed. It runs only correctness
  rules, not style, so you can reproduce it locally with:
  `ruff check --select F,E9,PLE,B --ignore PLE0605,B007,B008,B009,B010,B905 pipelines scripts tests .claude/skills/run-synthetic-factory/driver.py`
  (CI pins `ruff==0.16.8`). Fix findings in code rather than adding `noqa`.
- To mirror the CI coverage job, `REVIEW.md` uses a local venv with only
  `coverage==7.15.4` installed and runs the suite under `coverage run`.

- Pipelines modules that used to be package-unimportable (`next_round`,
  `quality_gate_*`, `card_schema*`, `verify_execution*`) now resolve under
  `import pipelines.<name>` (#441). Prefer the package form in new code; the
  CLI form is unchanged. See [Architecture](Architecture) §8.

- Cursor Cloud Agents build from `.cursor/Dockerfile` via
  `.cursor/environment.json`. The install script (`.cursor/install.sh`) is
  idempotent: it compiles the tree and prefetches/builds the Rust `sf-oracle`.
  Unit tests and the operator smoke check run in GitHub Actions, not in that
  snapshot install (#432).

- Relative links and shortcut citations in `README.md` and `docs/` are checked
  by `tests/test_docs_links.py` (#432).

- The optional Rust oracle is built separately:
  `cargo build --locked -p sf-oracle` (see [Architecture](Architecture)).

## First reads

1. `README.md` — project goal, generator lanes and rights, the pipeline
   command reference.
2. `CLAUDE.md` — the agent-oriented operating contract: how to run one test,
   the fail-closed review contracts (behaviors that look like bugs but are
   intentional), and the generator rule.
3. `config/FACTORY-REGISTRY.json` — the reviewed registry every generator must
   be registered in (identity authority is exact `path_id` +
   `payload_factory`, not a slug allowlist).
4. `schemas/` — the Thalamic schema, `provenance.md`, and the rights-policy
   mapping.

## Key commands (read-only unless noted)

```bash
python3 pipelines/census.py outputs/raw/2026-08-17          # JSON counts + mill_mix; no writes
python3 pipelines/validate_run.py outputs/raw/2026-08-17    # shape gate; no manifest unless --write
python3 pipelines/check_records.py outputs/raw/2026-08-17   # reward / spike order / ids
python3 pipelines/promote.py outputs/raw/2026-08-17 outputs/cleaned/2026-08-17
```

None of these commands launches training or uploads anything. `compose` and
`export` write brand-new destinations and refuse to overwrite; see
[Architecture](Architecture).

## Historical prompt lane (do not reintroduce)

The prompt-driven lane (`prompts/01`–`13` plus the factory contracts) produced
the historical corpora and was retired in issue #184. It is preserved at tag
`legacy-prompt-factory-v0.2`:

```bash
git fetch --tags
git show legacy-prompt-factory-v0.2:prompts/01-thalamic-trajectory-factory.md
```

Do not add hosted-model prompt generation on `main`. See
[Architecture](Architecture) for the code-driven direction.

---

## Operator recipes and evidence validation

The checked-in `justfile` is the human-facing operator entry point and wraps the same commands used without Just. Write recipes take an explicit new destination and reject paths that alias the raw tree. Review admission rejects forged or respelled evidence labels and parses review dates strictly. The raster gate applies its one-spike tolerance without stacking that tolerance across checks.

[justfile](https://github.com/rmems/synthetic-factory/blob/c39669bc27ddec33c044a25209b62f057aebf542/justfile) | [pipelines/curate_gate_review.py](https://github.com/rmems/synthetic-factory/blob/c39669bc27ddec33c044a25209b62f057aebf542/pipelines/curate_gate_review.py) | [pipelines/curate_bridge_gate.py](https://github.com/rmems/synthetic-factory/blob/c39669bc27ddec33c044a25209b62f057aebf542/pipelines/curate_bridge_gate.py) | [tests/test_curate_bridge_gate_spike_slack.py](https://github.com/rmems/synthetic-factory/blob/c39669bc27ddec33c044a25209b62f057aebf542/tests/test_curate_bridge_gate_spike_slack.py)
