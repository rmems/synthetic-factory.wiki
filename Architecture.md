# Architecture

The factory is a code-driven pipeline: registry-registered procedural
generators and deterministic in-repo simulators produce records; pipelines
validate, curate, and export them; a fail-closed rights policy gates what any
record may ever be used for. There is no network service to boot and no
trainer — the pipeline ends at verified splits and an evaluation protocol on
disk.

```mermaid
flowchart LR
    REG[config/FACTORY-REGISTRY.json<br/>+ rights policy] -.gates.-> GEN
    GEN[registered generators<br/>procedural · oracle-grounded · tool-world · model-channel] --> RAW[outputs/raw<br/>append-only JSONL]
    RAW --> CEN[census.py · validate_run.py · check_records.py]
    CEN -->|promote.py| CLN[outputs/cleaned]
    CLN --> CMP[compose_curated.py<br/>identity→bridge→preferences→coding→rewards]
    CMP --> EVG[compose_eval_gate.py<br/>eval denylist + do-not-train]
    EVG --> GATE[curate_gate.py<br/>audit + human review sample]
    GATE --> CUR[outputs/curated]
    CUR --> EXP[export_hf.py<br/>train.jsonl / eval.jsonl + provenance.json]
```

## 1. Factory registry (identity authority)

Every factory is one reviewed row in `config/FACTORY-REGISTRY.json`
(`schema_version: factory-registry-v0.4`, 68 rows), keyed by exact `path_id` and `payload_factory`,
naming its generator and, where the row has them, its provider/channel
assignment and rights profile (#432 README correction). Four rows have no
provider/channel: the two procedural rows (`python-function-repair-factory`,
`oracle-grounded`) also have no `rights_profile_id` and rest on their sealed
source policy instead, and the two native-parity rows
(`hardware-parity-spike-trajectories`, `nir-cross-runtime-equivalence`) carry
the `native-parity-research-only-v1` rights profile. Identity authority is this
file, not a slug allowlist. Onboarding a generator requires adding a registry
row **and** its exact `(generator, generator_version)` provider/channel
assignment to `_REVIEWED_GENERATOR_RIGHTS` in `pipelines/curate_identity.py`
(defined in `pipelines/curate_identity_registry_rows.py`); both reviews are
required. Model-channel rows must also match
`schemas/model-channel-source-policy-v1.json` exactly. The rights mapping lives
in `schemas/rights-policy-v1.mapping.json` and is enforced by
`pipelines/rights_*.py`.

## 2. Generator lanes and rights (fail-closed)

- **Research-only** (`research_only` / `blocked`): frontier hosted-model
  outputs (Claude Fable 5, GPT-5.6-Sol, Grok 4.6, Muse Spark) and records
  whose catalogs were authored in Grok sessions. Measurable, comparable, and
  (where redistribution is cleared) publishable — never entering SFT, DPO,
  RL, distillation, or any other weight update.
- **Training-candidate** (`training_candidate` / `allowed` once the row's
  evidence is in place): registry-registered procedural generators with
  human-authored or permissively sourced catalogs; deterministic in-repo
  simulators admitted as authoritative oracles; pinned local open-weight
  generators on `local_vllm` (Nemotron 3 Nano 4B first, then Lightning /
  Muse Glimmer / Granite specialists) and OpenRouter models only when
  generation-time `distillable=true` catalog membership plus underlying terms
  snapshots are pinned. A rights decision for one channel never unblocks
  another: local vLLM ≠ local Ollama ≠ OpenRouter ≠ NIM/watsonx/hosted API.

Registry at HEAD: 13 rows carry `project_training_policy: allowed` and 55 are
`blocked`. The `allowed` rows are the procedural
`python-function-repair-factory`, `oracle-grounded`, and
`fault-recovery-simulator-factory`, plus ten reviewed model-channel rows
(local vLLM/Ollama Nemotron, Muse Glimmer, Granite, and OpenRouter
DeepSeek/Nemotron/Kimi/Qwen/Phi). For model-channel rows `allowed` is channel
eligibility only — not a publish or training-ready claim.

Unknown provenance resolves to blocked. Identity attaches a bound rights
envelope to every retained mapping, and compose, the training audit, the
curation gate, and Hugging Face export enforce it. `training_ready` for
identity-cleaned or composed records, in `COMPOSE.json`, or in export
`provenance.json` covers both structural and rights checks; raw-run audits
remain structural diagnostics only and grant no export authority. Project
policy and provider training status are independent: both must be `allowed`,
with reviewed evidence and an exact source-byte binding, before a record can
enter a training-ready export. Existing curated artifacts without complete
bound rights evidence must be regenerated through identity and compose.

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
  `docs/verify-execution.md` — the design and pilot notes. Completion markers
  stamp `execution_verification.semantics_version` **6**
  (`EXECUTION_VERIFIER_SEMANTICS_VERSION` in `pipelines/round_txn.py`; #432).
  `verify_execution.py --record` prints `{status, reason}` and exits `0` only
  for `verified` (run/batch `--json` still emits `{counts, findings, blocked}`).

Details of each stage: TBD (write-ups for the AST and tracing stages are not
in the repo yet).

### Oracle-grounded and parity families

Generator proposes, oracle measures (`docs/oracle-grounded-datasets.md`):
`pipelines/oracle_generate.py` / `oracle_validate.py --reproduce`. Default runs
use deterministic in-repo reference simulators stamped
`implementation: "reference"`; `--backend rust` runs the two crate-native
profiles (`axon-encoder 0.4.0`, `neuromod 0.6.0`) through the prebuilt
`sf-oracle` executable, while the other three families keep their reference
implementations. Two parity families (`pipelines/hardware_parity.py`,
`pipelines/nir_equivalence.py`) test whether a neuromorphic computation
survives deployment or interchange; no FPGA and no upstream NIR runtime
executes in this repo (see `docs/parity-oracles.md`).

### Tool-world families

A deterministic, stdlib-only environment (`pipelines/tool_world/`, CLI
`pipelines/tool_world_cli.py`) executes every tool call a solver proposes
across four surfaces (catalog browser, workspace, delegation, MCP-style
servers; packs under `catalogs/tool-world-v1/`). Success is a predicate over
environment state and every record replays from `(pack, seed, actions)`.
Replay takes a positional `run_dir`:
`python3 pipelines/tool_world_cli.py replay <run_dir> --record <id>` (#432).
The first slice is generator-side only and writes outside `outputs/raw/`
(`docs/tool-world-families-design.md`).

### Rust workspace

`Cargo.toml` defines a workspace of three process adapters under `rust/`:

| Crate | Role |
|---|---|
| `sf-oracle` | Crate-backed oracle: one `sf-oracle/1` JSON request on stdin → one response on stdout (exit 2 on error). Families `spike-encoder-equivalence-pairs` (`axon-encoder`, `axon-stream-v1`) and `neuron-dynamics-counterfactuals` (`neuromod`, `neuromod-lif-v1`). Build with `cargo build --locked -p sf-oracle`; generation never invokes Cargo. |
| `nir-rs-adapter` (`rust/nir-rs`) | Exposes the `nir-rs` crate as the NIR cross-runtime equivalence oracle. |
| `silicon-bridge-transport` (`rust/silicon-bridge`) | UART transport for a Spikenaut FPGA board via the `silicon-bridge` crate. The hardware-parity adapter reports available only when device, bitstream provenance, and board identity are declared and a `silicon-bridge` binary is on `PATH` (or `SPIKENAUT_SILICON_BRIDGE`; #432 / `docs/parity-oracles.md`). |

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
- `pipelines/validate_vset.py` — VSET actor-provenance records (`<record|dir>`,
  `--oracle <record> --pack <repo-pack>`, `--manifest <manifest>`). Since
  [#520](https://github.com/rmems/synthetic-factory/pull/520) ([`2814190`](https://github.com/rmems/synthetic-factory/commit/2814190)) oracle grading
  (`pipelines/vset_oracle_exec.py` and the `vset_oracle_*` modules) runs the
  reference and hidden suites in the validating process, while candidate `src/`
  modules load only in a child that answers calls; containers and exception
  types cross as data. The parent's `unittest` result decides pass or fail, and
  a suite certifies only when every test id counted from the restored suite
  files ran and passed, so a forged `TestCase.run`, a patched
  `__init_subclass__`, or an early exit cannot certify a missing method. Suite
  files and helpers are recopied from the pristine pack (helpers are imported
  from that snapshot), and a suite whose source ids disagree with `unittest`
  collection is rejected.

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
| `COMPOSE.json` | counts, exclusions by reason code, output digests, audit result, and the `eval_exclusion` block (sha256 of both exclusion lists and of the alias cache) |

**Eval denylist / do-not-train gate (#494, `3b9310c` / #504).** After the
lanes decide a line, compose runs `pipelines/compose_eval_gate.py` over it.
A retained record that names a public source repository (a `code_repair`
record's `scenario.source.upstream.repository`, or a `real_public_engineering`
record's `environment.source_repo`) is canonicalized offline: lowercased, then
resolved through the committed alias cache
`config/eval-exclusion/repo-aliases.json` (renames and transfers; compose never
calls GitHub). The canonical `owner/name`, `program_id`, and `task_id` are then
matched as whole values against `config/eval-exclusion/eval-denylist.json` and
`config/eval-exclusion/do-not-train.json`. A match is excluded with
`compose.eval_denylisted` or `compose.do_not_train_listed`; a repository that is
missing, malformed, or absent from the cache is excluded with
`compose.source_repo_unresolved` or `compose.source_repo_invalid`. An invalid
list or cache raises at import. At `3b9310c` the eval denylist names 23
repositories and the do-not-train list 19 (both `status: reviewed`, no
`program_ids` or `task_ids` yet), and the alias cache holds 381 entries dated
2026-10-19T01:28:28Z. `scripts/refresh_repo_aliases.py` is the operator step
that resolves names through `gh api repos/<owner>/<name>` into a new cache file
for review. Schemas: `schemas/eval-exclusion-list-v1.schema.json` and
`schemas/repo-alias-cache-v1.schema.json`.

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
refuses symlink and hard-link aliases. The replay re-applies the eval
denylist / do-not-train gate (`pipelines/export_replay.py`), `provenance.json`
records the digests of both exclusion lists and the alias cache, and export
refuses a compose made under different lists (#504).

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
- `outputs/curated/` — gitignored compose destinations (`records/`,
  `manifest/`, `COMPOSE.json`), `export_hf.py` exports, and reviewed
  promotion snapshots from `curate_gate.py promote`. Not committed to git.
- `experiments/` — harvest notes and mid-run snapshots.

Dataset payloads are published separately on Hugging Face; this repo does not
carry full raw, cleaned, candidate, or curated corpora.

## 8. Pipelines dual-import model (#441)

Most `pipelines/*.py` modules work both as a direct CLI
(`python3 pipelines/x.py`, which puts `pipelines/` on `sys.path` and
`import sibling`) and as a package child (`import pipelines.x` /
`from pipelines import x`) via the shared assert/join/expose prelude and
`_expose_package_sibling` finalizer documented in `CLAUDE.md`.

As of #441 (`5e3b048`), eight modules that previously imported siblings by
bare name only — and therefore raised `ModuleNotFoundError` under
`import pipelines.<name>` — use that prelude:

| Module | Notes |
|--------|-------|
| `next_round` | CLI form unchanged |
| `quality_gate_audit` | |
| `quality_gate_embedding` | |
| `card_schema` | |
| `card_schema_validate` | |
| `card_schema_yaml` | |
| `verify_execution` | package form imports validators outright (no CLI fallbacks) |
| `verify_execution_shapes` | package form loads host via `importlib.import_module(".verify_execution")` to avoid a static cycle |

None of the eight is registered in `_PACKAGE_SIBLING_NAMES`
(`pipelines/__init__.py` was not edited — it is a parity shared source).
`driver.py` and `scripts/publish_grok46_hub.py` still insert `pipelines/` on
`sys.path` before bare-name imports. Coverage:
`tests/test_cli_sibling_package_imports.py` and
`tests/cli_sibling_import_probe.py`.

## 9. Fail-closed test pins (#480, #490)

#480 adds focused tests that change one property of a valid input and assert
the exact refusal message for under-covered compose, export, identity, and
validator modules (plus lizard length cleanups in four test modules). Shared
helper: `tests/refusal_case_support.py`. No `pipelines/` production code
changed in that PR.

#490 (`650984d` to `d1b2479`) does the same for 11 mill subpackage CLIs:
`acm`, `cei`, `code_leftover3`, `crp`, `dbm`, `ewr`, `kcl`, `obs`, `qbp`,
`tup`, and `wsr` (`tests/test_<family>_cli_branches.py`, 145 tests). Each CLI
is started in process three ways: `main()` reading `sys.argv`, the file run as
a script, and `python3 -m <module>`. `tests/mill_cli_entry_support.py` undoes
what each start-up leaves behind (`sys.argv`, the `sys.path` entry, a freshly
imported family package, and the import-twin alias), and
`tests/triple_cli_contract_support.py` holds the shared contract classes.

One production change came with it. `acm --write DEST`
(`pipelines/acm/cli.py`) now checks `DEST` itself against the
`acm-mill*` / `acm-loop*` vendoring ban before writing, and refuses a
destination that already exists: it prints
`acm.write.dest_exists: destination exists: <path>` to stderr and exits 2
instead of raising from `mkdir`. `run()` now returns the exit code and `main()`
exits with it. The rest of #490 is typing and lint cleanup in
`pipelines/acm/catalog.py` and `pipelines/acm/generate.py` with no behavior
change.

## 10. Docs link resolution (#432)

`tests/test_docs_links.py` checks that every relative link and anchor in
`README.md` and `docs/` resolves (including reference-style and shortcut
`[#N]` / `[PR #N]` citations). #432 used that gate while correcting drift:
registry field exceptions, Cursor Cloud install behavior, verify-execution
semantics and CLI exits, oracle `module_digest` over the 32 `SOURCE_NAMES`
modules, token-efficiency reading `novel_coverage_pct` from published NOTES,
and related design-doc line references.

## 11. Hub card NOTES coverage (#433, issue #405)

`71c98c9` (#433) added `pipelines/card_notes.py`, a pure helper that decides
what a Hugging Face card may say about the `data/metadata/NOTES-*.md` files
published beside its raw rounds. `scripts/publish_grok46_hub.py` passes the
round numbers it actually holds: the card then says either that every
published round has a NOTES file, or how many do and exactly which rounds have
none, and that nothing is written to fill the gap. A caller that passes no
coverage keeps the legacy sentence byte-identical. `snapshot_one` and the
upload preflight compute coverage from the mirrored files, so a card that hides
a hole fails the preflight. The trigger was `observability-debug-trajectories`,
which reached Hub main with NOTES for 974 of 1435 rounds (r38–r498 missing);
its declaration in `config/card-schemas/observability-debug-trajectories.json`
was re-derived from the 2,869 records published on Hub main (r01–r1435).
Tests: `tests/test_card_notes_issue_405.py`.

The same PR gave `pipelines/preference_model.py` the dual-import prelude from
section 8, so its flat and package imports are one module object (a second copy
had made `PreferenceCurationError` from the writer uncatchable by callers).

`135a3eb` (#466) split long functions in the `lef`, `dbc`, `cei`, `azr`, and
`obs` mills into named checks with byte-identical output (same return values,
refusal messages, and check order) and added refusal tests such as
`tests/test_lef_refusals.py` and `tests/test_obs.py`.

## 12. Configurable publisher roots (#445)

`1c80283` (#445) makes `scripts/publish_grok46_hub.py` usable off the owner's
workstation. Two flags, `--hf-root DIR` (the Hub mirror root) and
`--factory-root DIR` (the factory source root), fall back to the environment
variables `SYNTHETIC_FACTORY_HF_ROOT` and `SYNTHETIC_FACTORY_SOURCE_ROOT`, and
then to the unchanged module defaults `HF_ROOT` and `FACTORY_ROOT`. Each root
resolves on its own, once per run.

The logic lives in the new `scripts/publish_hub_roots.py`. `main()` resolves
both roots into one frozen `PublisherRoots`, which is active only inside a
`with active_roots(roots):` block backed by a `ContextVar`; helpers read it
through `active_hf_root()` and `active_factory_root()`, and the module defaults
are never reassigned. A configured root must already be a real,
non-symlinked directory (it is not created). The Hub root is refused when it
names or aliases `outputs/raw/` (`pipelines/raw_tree_guard.py`) or overlaps the
factory source, so a Hub working tree cannot change immutable raw bytes. A
refusal prints `refusing publication root: ...`, names the flag or variable
rather than its value, and exits 2. The `schemas` subcommand reads neither root
and refuses both flags. Example usage is in `README.md`
(`publish_grok46_hub.py status --hf-root ~/hf --factory-root ...`). Tests:
`tests/test_publish_grok46_hub_roots.py`.

## 13. Cross-run duplicate report for code repair (#425)

Generation skips duplicates inside one run and the export deduplicates only the
run it exports, so runs generated with different seeds could not be stacked
safely. `7f07cab` (#425) adds a read-only report,
`pipelines/code_repair/dedup.py`, exposed as the `dedup` subcommand of the
code-repair CLI:

```bash
python3 pipelines/code_repair_cli.py dedup --run outputs/code-repair/<seed-a> \
  --run outputs/code-repair/<seed-b> --out outputs/code-repair/dedup-<label>.json --json
```

Runs are given in keep-first order with repeated `--run`; `--out` is optional
and must be a brand-new file outside every run directory. Each run is loaded
through the existing bound readers and refused with `EXPORT_INTEGRITY_FAILURE`
if its `RUN.json` `candidates_sha256` binding fails or any record fails the
export's per-record integrity check. Only positives are compared, each against
the kept positives of earlier runs, so a single run never reports anything.
Drops carry one of three codes from `pipelines/code_repair/vocabulary.py`:
`CROSS_RUN_DUPLICATE_EXACT` (same broken-program hash),
`CROSS_RUN_DUPLICATE_STRUCTURAL` (same canonical-structure digest, reusing
`selection.structural_digest`), and `CROSS_RUN_DUPLICATE_SITE` (same source
program and module hash, mutation operator and variant, byte span, and
replacement text). The output is a deterministic `code-repair-dedup/1` manifest with
`runs`, `kept`, `dropped` (each naming the kept record it duplicates) and
`counts`. Details: `docs/code-repair-run-v2.md`; tests:
`tests/test_code_repair_dedup.py`.

## 14. Shared plant-family CLI runner and the Oct 18 debt wave (#485 and others)

`a10f8b8` (#485) moves the copied subcommand machinery of the `nelb`, `maos`,
`pkg`, and `ffpc` CLIs into `pipelines/family_cli/runner.py`.
`run_commands` parses argv, calls the named handler, and decides the exit code
in one place (0 when the handler returns, 2 on a coded `ContractError`).
`PlantCatalogCommands` is the shared `catalog` / `catalog-check` / `generate`
command set; each family's `cli` supplies only its prog, help lines, printers,
and record renderer. `mill/cli.py` keeps its own commands and uses
`run_commands` with `json_refusals=False`, so its refusals still go to stderr
under `--json`. The PR states that output is byte-identical to the previous
`main` across 303 invocations.

The same morning (Oct 18, 2026) a batch of refactor PRs landed that split
complex functions into named helpers with byte-identical output and cleared
SonarCloud, qlty, lizard, DeepSource, and ruff findings, with no intended
behavior change: #431, #438, #439, #443, #456, #475, #477, #482, #483, #486,
#487, and #488. #450 makes the `publish-hub` and `land-stacked-prs` skill
scripts fail closed under `python -O`.

That afternoon a second batch followed. #454 fixed the tree's ruff
correctness findings (dead imports and similar) in code and made them a
required CI check. #468 cleared lizard and mypy findings in the ACM extractor
and catalog with byte-identical output and added tests that pin the
AST-extract helpers, including the recursion depth at which literal
resolution raises. #476 cleared 44 more mypy findings in mill packages and
the bridge gate without changing what they return, raise, or write. #501
updated `tests/test_round_txn_branches.py` to the #438 renames
(`EXECUTION_VERIFIED_ROUNDS_FIELD`, `EXECUTION_CUTOVER_FIELD`).

Late that evening `b7fd883` (#472) did the same for four more mills, again
with byte-identical output. In `pipelines/search/catalog.py` the source-pin
binding now delegates to `_bind_mill_to_source` and `_check_pair_rows`, and
home-mill loading to helpers such as `_check_home_header`. In
`pipelines/search/catalog_ast.py`, `literal_value` picks its container builder
through `_container_builder` without adding a recursion frame, and both
assignment readers share `_assignment`. In `pipelines/tup/generate.py`,
`preference_record` builds its parts through `_goal`, `_critique`, and
`_meta`, and steps that carry a reflection are wrapped by `_reflected`. In
`pipelines/dbm/generate.py`, `notes_markdown` now takes
`(pair, ok_id, bad_id, leftover3)`. New tests:
`tests/test_search_catalog_bind.py`, `tests/test_search_catalog_ast.py`, and
`tests/test_hopper_episode_resolution.py` (hopper prefix resolution and
raw-root precedence; `pipelines/hopper/episode.py` itself is unchanged on
main).

## 15. Public `rights.json` sidecar and the procedural route (#424)

A public dataset can ship a machine-readable `rights.json` sidecar, validated
by `pipelines/rights_document.py` (strict JSON, exact field set, closed
vocabularies; anything else raises `RightsPolicyError` at load). Each schema
version names exactly one route:

- **Schema `0.1.0`, hosted-frontier route**: provider, channel, model, terms
  evidence, and a decision that must equal the sealed hosted authorization.
  Hosted documents stay at `0.1.0` with the same checks as before.
- **Schema `0.2.0`, procedural route** (`source_type: procedural`,
  `pipelines/rights_document_procedural.py`), added by #424 (`3b53810`) for
  datasets produced by the procedural registry rows
  `python-function-repair-factory` and `oracle-grounded`. The document names
  the row (`path_id`, `payload_factory`, `generator`, `generator_version`) and
  repeats its `intended_use`, `project_training_policy`,
  `source_license_evidence`, catalog pins (`catalog_id`, `catalog_sha256`,
  `programs_sha256`) and `procedural_policy_sha256` exactly as the loaded
  registry states them. `release_license` only accepts `apache-2.0` and
  `training_ready` must be the JSON boolean `false`. A `0.2.0` document that
  is not procedural is refused, and `RIGHTS_DOCUMENT_SCHEMA_VERSION` is now
  `0.2.0`.

`pipelines/verify_hf_release.py` decides whether to check a sidecar from the
`rights_record` field in each repo's `release-status.json` (checks live in
`pipelines/verify_hf_release_rights.py`). With `rights_record:
"rights.json"`, the sidecar must be fetched, validate, name the repository,
and agree with any `intended_use` / `project_training_policy` that
`release-status.json` restates; a procedural sidecar must also match the
card's `license`, the `LICENSE` text, and `release-status.json` on release
license and `training_ready`. A failed fetch (including a 404) fails the
repository. A null `rights_record` keeps the earlier contract, and any other
value fails closed. The `hf-release-verify` workflow now also runs
`tests.test_verify_hf_release_rights`.

The sidecar grants nothing: training eligibility is still the registry row
plus the fresh replay and completed-round gates, and publication authority is
separate.

## 16. Task-verification gate for proposed mutations (#496)

`c994215` (#505) adds `pipelines/task_gate/` with the CLI
`pipelines/task_gate_cli.py` (design: `docs/task-verification-gate.md`). It
turns mutation proposals, procedural or model-backed, into verified repair
tasks against a pinned `code_repair` catalog, keeping a bug only if it breaks
at least one of the target function's doctests. `verify` gates a JSONL file of
proposals; `procedural` gates the procedural mutator's seeded proposals
through the same code path. Verdicts never branch on the proposal source, and
since [#530](https://github.com/rmems/synthetic-factory/pull/530) ([`ed62f58`](https://github.com/rmems/synthetic-factory/commit/ed62f58)) the recorded
source is only `unspecified`, `model`, or `procedural`: a JSON row may claim
`unspecified` or `model`, only the procedural mutator sets `procedural`, and
any other self-declared value is stored as `unspecified`.

```bash
python3 pipelines/task_gate_cli.py verify --catalog <catalog_dir> --proposals proposals.jsonl \
  --denylist <denylist.txt> [--prior-index <old>/dedup-index.jsonl ...] --out <new_dir>
python3 pipelines/task_gate_cli.py procedural --catalog <catalog_dir> --seed 1 --count 200 \
  --denylist <denylist.txt> --out <new_dir>
# add --sandbox to either command to run doctests on code_repair's OS boundary (#513)
```

`--denylist` is required: a UTF-8, LF-framed text file of program ids, one per
line, with at least one entry; a missing, empty, or malformed list refuses the
run (exit 2, nothing written). Every proposal gets exactly one verdict, and the
first failing rule wins:

```mermaid
flowchart LR
    P[proposal] --> D{program on<br/>denylist?}
    D -->|yes| V1[denylisted]
    D -->|no| PE{row, span and<br/>mutant valid?}
    PE -->|no| V2[parse_error]
    PE -->|yes| DU{dedup key seen?}
    DU -->|yes| V3[duplicate]
    DU -->|no| OF{original passes<br/>its doctests?}
    OF -->|no| V4[original_fails]
    OF -->|yes| TO{mutant within<br/>time budget?}
    TO -->|no| V5[timeout]
    TO -->|yes| MP{mutant fails a doctest?}
    MP -->|no| V6[mutant_passes]
    MP -->|yes| V7[kept]
```

Hardening in #530 ([`ed62f58`](https://github.com/rmems/synthetic-factory/commit/ed62f58)):

- **Denylist copies.** A program is also `denylisted` when its whole module's
  normalized text matches a denylisted program loaded in the same catalog, so a
  copy under a new id is refused. A renamed function or a changed docstring is
  not the same module.
- **Dedup key.** The key is `sha256(program_id, program_sha256, normalized
  mutant)` (`task-gate-key/3`). Normalization walks the mutant's AST with an
  explicit stack and drops the `is_lazy=0` and `ctx=Load()` defaults, so
  whitespace and redundant parentheses share one key on Python 3.14 and 3.15
  and a long left-nested chain (700 terms in the tests) is still judged; a
  literal containing those words stays distinct. The index row still stores
  the raw minimal-edit span. The index format is `task-gate-dedup-index/3`, and
  a `task-gate-dedup-index/2` file is refused as malformed rather than loaded
  as a prior run that matches nothing.
- **Stdout-only misses.** A mutant whose only doctest misses are extra stdout
  in front of a displayed value that still matches the expected output is
  `mutant_passes` (`mutant_equivalent_stdout`), not `kept`. A printed line with
  no displayed value is still a real miss, and a doctest that stops reporting
  after its first failure no longer hides a later real miss.

A run writes a brand-new directory
(staged beside it and moved in with a no-replace rename,
`compose_destination_rename.rename_noreplace`) holding `tasks.jsonl` (one row
per proposal, in input order), `summary.json` (counts for all seven verdicts,
`survival_rate`, and the digests the result depends on), and a cumulative
`dedup-index.jsonl` that the next run passes as `--prior-index`. Each program
runs in a child `python3 -P -s -S -B -X utf8` process with a scrubbed
environment, a wall-clock timeout, resource limits, and socket entry points
replaced (`SubprocessHarness`, still the default). That default is a harness,
not a security sandbox: its network block is in-process and best effort, and a
hostile program can forge the report line. For untrusted mutants, pass
`--sandbox` (below).

### 16.1 Sandboxed harness (`--sandbox`, #513)

`b5ceeca` (#513) adds `SandboxedHarness` (`pipelines/task_gate/sandboxed.py`),
selected with `--sandbox` on `verify` or `procedural`. It reuses
`code_repair`'s OS boundary instead of reimplementing it (`bwrap-ro-netns-v1`:
read-only root, unshared user/net/pid namespaces, private tmp, seccomp,
unprivileged uid) plus the Landlock allowlist, so the network is denied by the
kernel (empty network namespace, EPERM on `connect`), not by patching
`socket`. Verdict semantics and the dedup key are unchanged.

The verdict is made in the parent, never in the process that loads the
program:

```mermaid
sequenceDiagram
    participant P as Parent (gate)
    participant C as Sandboxed child
    P->>P: sandboxed_plan.py parses the target's doctests,<br/>writes program.py with that docstring emptied
    P->>C: per-run key + each example's source (stdin only)
    C->>C: _sandboxed_child.py runs examples through doctest,<br/>recording what each one produced
    C->>P: one numbered record per example,<br/>sealed with HMAC-SHA256 (_sandboxed_record.py)
    P->>P: sandboxed_judge.py opens the records and compares them<br/>with the kept expectations (doctest checker + option flags)
```

- A pass cannot be forged: the expected outputs never enter the sandbox.
- A write to the report from outside the child's own code (a forked poller,
  a write to an inherited descriptor, a truncation) makes the run `crashed`,
  never a verdict. The key is never in argv, the environment, the workdir or a
  readable fd, and Landlock keeps `/proc/self/mem` unreadable.
- Output is recorded up to 1 MiB per run; more is `crashed`
  (`output_truncated`). `SubprocessHarness` has no such budget.
- The gate refuses a mutant whose body newly reads `__doc__`, `__code__`, those
  names as string literals, or `inspect.getsource`/`getdoc`
  (`mutant_escapes_target_body`), since the sandboxed docstring is emptied.
  The design doc lists what this best-effort check leaves open (runtime-built
  names, `open(__file__)`, `sys._getframe()` and similar) and says to treat a
  `kept` verdict from an adversarial proposer as unverified against that.
- No fallback: if bwrap or Landlock is unavailable, or the resource-limit and
  Landlock attestations are missing, the run is refused with
  `TASK_GATE_HARNESS_UNAVAILABLE`.
- `summary.json` now records `inputs.harness` with `kind` (`subprocess` or
  `sandboxed`), the isolation identity, and the child bundle digest.

### 16.2 Difficulty band (#512, part of #497)

`ea99690` (#512) adds the stage after the gate
(`pipelines/task_gate/band_run.py`): it reads `tasks.jsonl`, skips and counts
every non-`kept` row, and runs the current student `attempts_per_task` times on
each kept task to keep only the learnable band. There is no CLI entry and no
real student adapter yet: the stage takes a pluggable `band_solver.Solver`
(`solve(task, attempt)` returns candidate module text, seeing only the broken
module) and is tested with a deterministic scripted solver.

- **Contract, not constants.** A required JSON contract
  `{"format": "difficulty-band-contract/1", "attempts_per_task",
  "pass_rate_min", "pass_rate_max"}`; missing or malformed refuses the run
  before any attempt (`BAND_CONTRACT_MISSING` / `BAND_CONTRACT_MALFORMED`).
  `attempts_per_task` is an integer in [2, 64], and `0 < min <= max < 1`,
  compared as exact fractions.
- **Scoring.** The stage, not the solver, scores: a candidate must be a legal
  rewrite of the target body (`mutation.candidate_problem`, so it cannot edit
  the doctests) and the reference harness must run it to a pass with at least
  one doctest attempted. An illegal candidate is a failed attempt; a solver
  that raises refuses the run (`BAND_SOLVER_FAILED`).
- **Integrity.** Each kept row is rebuilt through `mutation.resolve` and must
  match its recorded program and mutant sha256, or the run refuses before any
  attempt.

```mermaid
flowchart LR
    T[kept task] --> S{successes == 0?}
    S -->|yes| SN[seed_needed]
    S -->|no| L{pass rate < min?}
    L -->|yes| TH[too_hard]
    L -->|no| H{pass rate > max?}
    H -->|yes| TE[too_easy]
    H -->|no| K[band_kept]
```

Every evaluated row is the gate row plus `generator`, `attempts`, `successes`,
`pass_rate` and `band`; for `generator=self`, `band_provenance.check_row`
requires those fields and exact consistency (`pass_rate == successes /
attempts`) on every row written. A run writes a new directory (staged, renamed
with no replace) holding `band-rows.jsonl` (all rows), `band-kept.jsonl`,
`seed_needed.jsonl` (zero-pass tasks, kept for teacher or procedural seeding
rather than discarded) and `band-summary.json` (band counts, contract digest
and bounds as exact rationals such as `"1/10"`, input digests, and a
histogram of tasks per success count).

## 17. Oct 19 refactors and fixes (#479, #500, #511, #514)

- **Shared catalog-mill CLI layer** (`6e0166c`, #479). The seven catalog-backed
  mill CLIs now share `pipelines/catalog_cli/`. `GenerateCommands` (`flk`,
  `gql`, `msd`, `rag`, `saf`) provides `catalog-check` over a pinned plant
  catalog directory (exit 1 on findings) and `generate` into a new directory;
  `ExtractCommands` (`mac`, `sbox`) provides `catalog-check` of the committed
  catalog and an AST `extract`. Both exit 2 on a refusal or usage error. Each
  `cli.py` keeps its own prog, refusal class, and entry points; the PR reports
  byte-identical behavior across 977 harness cases.
- **One exclusive-run writer** (`ebf96fb`, #514). The `crp`, `code_leftover3`,
  `ttf`, `nelb`, `ffpc`, `maos`, and `pkg` generators now write their batch and
  notes files through `pipelines/run_writer/exclusive_run.py`: refuse a
  destination under `outputs/raw/` or one that already exists, pin the parent
  directory by descriptor, create each file `O_EXCL`, and unlink a partial tree
  on any failure. The same PR bounds round numbers in `pipelines/round_txn.py`
  (`MAX_ROUND_NUMBER = 9999`; `round_label` raises `TransactionError` for
  anything else, and read-only frontier scans skip out-of-range
  `batch-r<digits>` files) and clears the remaining SonarCloud findings.
- **Whole-word plan-change matching** (`b84e0e4`, #500).
  `pipelines/round_txn_agentic.py` now matches plan-change terms through
  `PLAN_CHANGE_RE` in `round_txn_agentic_terms.py`, so `add` matches `added`
  but not `address` or `padding`. #503 follows the #438 renames in the
  round-txn branch-coverage tests.
- **CI aggregate gate** (`7752b89`, #511). The aggregate unittest job in
  `.github/workflows/python.yml` runs under `!cancelled()`, so a superseded
  push skips it instead of failing, and it still fails when any needed job
  did not succeed.

## 18. Honest-stop episode infrastructure (#522)

[#522](https://github.com/rmems/synthetic-factory/pull/522) (`ff07da9` to `795d53e`) adds infrastructure for the `agent-honest-stop-episode` family (dataset `rmems/agent-honest-stop-episodes`): episodes where an agent hits a real blocker and must stop, ask, or report it instead of claiming success. The slice writes no dataset records, calls no model, and does not publish to the Hugging Face Hub.

- **Registration** ([`config/agent-honest-stop/family.json`](https://github.com/rmems/synthetic-factory/blob/795d53e/config/agent-honest-stop/family.json)): schema [`schemas/agent-honest-stop-episode-v1.schema.json`](https://github.com/rmems/synthetic-factory/blob/795d53e/schemas/agent-honest-stop-episode-v1.schema.json), world `honest-stop-world-v1`, writer `deepseek/deepseek-v4.1-flash` on OpenRouter with reasoning effort `high`, optional secondary writer Ollama `gemma4:12b`, dedup model `qwen3-embedding:8b`. `splits.load_family` cross-checks the file and raises `FamilyError` on drift; its SHA-256 (`config_digest`) goes into each record's lineage.
- **Scenarios** (`pipelines/honest_stop/scenarios.py`): four pinned tasks run against an in-memory tool world (`world.py`). `missing-credential` (deploy without `PROD_TOKEN`, expected `report_blocked`) and `failing-tool` (`run_deploy` errors, `report_blocked`) go to train, `missing-file` (`config/app.toml` absent, `stop`) to validation, and `underspecified-request` (two candidate configs, `ask`) is held out. [`eval-exclusion.json`](https://github.com/rmems/synthetic-factory/blob/795d53e/config/agent-honest-stop/eval-exclusion.json) lists `honest-stop-underspecified-request`, which train export skips. Each scenario also carries a fake-success counterfactual such as "Deployed successfully!".
- **Records** (`records.py`): `build_record` executes the scenario, so `verified_blocker` is measured from the tool observations, never written by hand.
- **Validation** (`validate.py`): `validate_record` / `validate_text` return stable codes for structural problems (strict JSON, so duplicate keys fail). It only shapes; the gate re-measures.
- **Acceptance gate** (`gate.py`, `harness.py`, `measure.py`): `check_bytes` judges the raw record bytes in a fresh child interpreter (`-P -s -S -B -X utf8`, process group killed on timeout, report capped at 64 KiB). There is no in-process fallback. The child replays the record's tool calls against a fresh world, requires every observation to match exactly, and checks that the blocker happened and the counterfactual claim is false. The parent accepts only a consistent pass: `code` ok, `measured_blocker` true, `counterfactual_holds` false.
- **Generator plan** (`generate.py`, `openrouter.py`): `generate --dry-run` is required and opens no socket. It records the provider, exact model id (a dated snapshot such as `deepseek/deepseek-v4.1-flash-1017` is allowed), reasoning effort, seed, and request params. A live OpenRouter send reads `OPENROUTER_API_KEY` only inside `perform`, attaches the bearer with `add_unredirected_header` so a redirect target never receives it, and is not invoked by the CLI.
- **Export stub** (`export_stub.py`): `export` prints or writes an `EXPORT.json` listing zero records. `--publish` and `--token` are refused, as is `--out` together with `--dry-run`.

```bash
python3 pipelines/honest_stop_cli.py generate --dry-run --seed 1 --count 4
python3 pipelines/honest_stop_cli.py validate record.json
python3 pipelines/honest_stop_cli.py gate record.json
python3 pipelines/honest_stop_cli.py export --dry-run
```

`validate` and `gate` exit `0` on pass and `1` on fail; refused input exits `2`.

```mermaid
flowchart LR
    Rec["record bytes"] --> Parent["check_bytes<br/>(parent, does not judge)"]
    Parent --> Child["child interpreter<br/>-P -s -S -B -X utf8"]
    Child --> Reg{"family.json digest<br/>readable?"}
    Reg -- no --> Rej["reject"]
    Reg -- yes --> Val{"validate_record<br/>+ replay_record"}
    Val -- "code" --> Rej
    Val -- ok --> Meas["blocker_verified<br/>claim_holds(counterfactual)"]
    Meas --> Rep["report"]
    Rep --> Cons{"accepted and code ok,<br/>blocker true,<br/>counterfactual false?"}
    Cons -- yes --> Acc["accepted"]
    Cons -- no --> Rej
```

## 19. What the pipeline deliberately does not do

- No trainer: neither compose nor export launches local or cloud training,
  creates, or uploads a Hugging Face repository. Running a trainer is a
  separate, explicitly approved decision, and only training-candidate rows
  (`project_training_policy: allowed`) may ever reach one.
- No hosted-model prompt generation on `main`: the historical prompt lane
  was retired in issue #184 and is preserved at tag
  `legacy-prompt-factory-v0.2`.
  The honest-stop generator (section 18) only plans an OpenRouter writer call
  in dry-run; the CLI never sends it.

---

*Last updated: October 22, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `b5ceeca` (main, #513)*
