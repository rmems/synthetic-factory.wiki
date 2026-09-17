# Architecture

The factory is a code-driven pipeline: registry-registered procedural
generators and deterministic in-repo simulators produce records; pipelines
validate, curate, and export them; a fail-closed rights policy gates what any
record may ever be used for. There is no network service to boot and no
trainer — the pipeline ends at verified splits and an evaluation protocol on
disk.

## 1. Factory registry (identity authority)

Every factory is one reviewed row in `config/FACTORY-REGISTRY.json`
(`factory-registry-v0.3`), keyed by exact `path_id` and `payload_factory`,
naming its generator, provider/channel assignment, and rights profile.
Identity authority is this file, not a slug allowlist. Onboarding a generator
requires adding a registry row **and** its exact
`(generator, generator_version)` provider/channel assignment to
`_REVIEWED_GENERATOR_RIGHTS` in `pipelines/curate_identity.py`; both reviews
are required. The rights mapping lives in
`schemas/rights-policy-v1.mapping.json` and is enforced by
`pipelines/rights_*.py`.

## 2. Generator lanes and rights (fail-closed)

- **Research-only** (`research_only` / `blocked`): frontier hosted-model
  outputs (Claude Fable 5, GPT-5.6-Sol, Grok 4.6, Muse Spark) and records
  whose catalogs were authored in Grok sessions. Measurable, comparable, and
  (where redistribution is cleared) publishable — never entering SFT, DPO,
  RL, distillation, or any other weight update.
- **Training-candidate** (`training_candidate` / `allowed`): registry-registered procedural generators with
  human-authored or permissively sourced catalogs; deterministic in-repo
  simulators admitted as authoritative oracles; DeepSeek / Nemotron lanes only
  after their terms snapshots are pinned. The one training-candidate row in the
  registry today is `python-function-repair-factory` (`python-repair-mutator`
  2.0.0, catalog `python-repair-v1`, evidence: TheAlgorithms/Python MIT commit
  `2067ce6dfb3b0426a88c7a40531e355a5c703cff`), which carries
  `project_training_policy: allowed`.

Unknown provenance resolves to blocked. `training_ready` in an audit,
`COMPOSE.json`, or `provenance.json` is the structural-and-quality verdict
only — it never means training-eligible, which is
`project_training_policy: allowed`. Exactly one registry row carries that
value today (`python-function-repair-factory`); the remaining 51 rows are
`blocked`.

## 3. Code-driven generation

The refocus direction replaces prompted generation with code: AST generation,
compilation, tests, analysis, tracing, repair, verification, and artifact
recording. Concrete in-repo machinery for this direction:

- `catalogs/python-repair-v1/` — a catalog (`CATALOG.json`, `programs.jsonl`,
  `references.json`, `LICENSE.upstream`) feeding the repair workflow.
- `pipelines/code_repair/` — the code-repair pipeline: catalog build/load,
  generation, mutation, execution harness, sandbox, replay, admission,
  verification, export, lineage, and publication artifacts.
- `pipelines/verify_execution.py` — execution verification for produced code.
- `docs/code-repair-admission.md`, `docs/code-repair-pilot.md`,
  `docs/code-repair-replay.md`, `docs/code-repair-run-v2.md`,
  `docs/verify-execution.md` — the design and pilot notes.

Details of each stage: TBD (write-ups for the AST and tracing stages are not
in the repo yet).

## 4. Validation and census

- `pipelines/census.py` — JSON counts plus `mill_mix`: records whose mill
  signals (declared payload factory, mill id prefix, goal family via
  `pipelines/mill_family.py`) belong to a different factory than the
  directory they were published under. Never keys on `leftover` appearing in
  a record id or on a destination-specific field being absent.
- `pipelines/validate_run.py` — shape gate (validators for episodes,
  preferences, rewards, spikes, thalamic records, safety, provenance, and
  more).
- `pipelines/check_records.py` — reward / spike order / id checks.

`curate_agentic.py` quarantines cross-factory records rather than composing
them into a cleaned tree. A single file or one-factory source remains dry-run
only; cleaned output fails closed until the source provides multi-factory
ownership context.

## 5. Curation (five lanes, one order)

`pipelines/compose_curated.py` applies the five ordered curation lanes —
identity, bridge, preferences, coding, rewards — in one documented order into
a **brand-new** destination (never overwrites). The coding position dispatches
ordinary episodes to `curate_coding` and registered multi-agent or safety-case
records to `curate_agentic`; it does not run both or add a sixth pass. Tag
normalization is not composed yet.

Compose writes:

| Path | Contents |
|---|---|
| `records/<factory>/<file>.jsonl` | curated payload — the only subtree the audit reads |
| `manifest/compose-manifest.jsonl` | one entry per source record: source hashes, per-lane transform name/version, action, reason codes, output hash |
| `manifest/reward-sidecars.jsonl` | reversible copies of every source reward |
| `COMPOSE.json` | counts, exclusions by reason code, output digests, audit result |

`pipelines/curate_gate.py` is the final curation step: it composes the six
lane outputs into one brand-new cleaned destination, runs the structural
validator, the strict deep checker, and the strict training audit, records a
stratified human-review sample, and promotes to a brand-new curated path only
when `training_ready` is true and every sampled record has a verdict. Both
subcommands refuse a destination that already exists.

The composition order is data, not code: it lives in an integration plan
(`curation-integration-plan/v1`) so a reviewer can read the exact chain that
produced a corpus. Lane outputs are overlaid in plan order — bridge timing,
identity/provenance, preference purity, reward ontology, coding observability,
tag taxonomy — and every supersession is recorded in the manifest.

## 6. Export (curated → train/eval split)

`pipelines/export_hf.py` turns a curated corpus into a lossless export plus a
tiny split. It refuses unless the training audit reports `training_ready:
true`, replays the deterministic compose contract from every current source
line, requires exact agreement with stages/exclusions/mappings/sidecars, and
refuses symlink and hard-link aliases.

Export writes `data/curated/…` (byte-identical payload),
`data/viewer/records.parquet`, `data/splits/train.jsonl`,
`data/splits/eval.jsonl`, `provenance.json` (carrying `training_ready` from
the audit), and a one-page `EVAL_PROTOCOL.md`. The split is deterministic for
one immutable post-curation snapshot. The eval side is held out from a future
trainer; it is not tuning-independent evidence for the curation rules that
produced the snapshot.

## 7. Outputs layout

- `outputs/raw/` — dated dumps; append-only raw JSONL.
- `outputs/cleaned/` — remapped copies; `sim_or_real` is never `real`.
- `outputs/curated/` — gitignored compose destinations; **currently empty** —
  no curated corpus is published yet, because curation still depends on
  deterministic curation, strict audit, and sampled review.
- `experiments/` — harvest notes and mid-run snapshots.

Dataset payloads are published separately on Hugging Face; this repo does not
carry full raw, cleaned, candidate, or curated corpora.

## 8. What the pipeline deliberately does not do

- No trainer: neither compose nor export launches local or cloud training,
  creates, or uploads a Hugging Face repository. Running a trainer is a
  separate, explicitly approved decision, and only training-candidate rows
  (`project_training_policy: allowed`) may ever reach one.
- No hosted-model prompt generation on `main`: the historical prompt lane
  was retired in issue #184 and is preserved at tag
  `legacy-prompt-factory-v0.2`.
