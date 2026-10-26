# Glossary

Terms as used in `rmems/synthetic-factory` (see `README.md`,
`config/FACTORY-REGISTRY.json`, and `schemas/` for the authoritative
definitions).

## Generator / factory

- **Generator**: the thing that produces records — a registry-registered
  procedural generator, a deterministic in-repo simulator admitted as an
  authoritative oracle, or (historically) a hosted frontier model.
- **Factory**: one reviewed row in the registry, keyed by exact `path_id` and
  `payload_factory`, naming a generator and, where present, its
  provider/channel assignment and rights profile. Four rows have no
  provider/channel (two procedural rows also lack `rights_profile_id`; two
  native-parity rows use `native-parity-research-only-v1`). The Fable 5
  generator appears on five rows, Grok 4.6 on 44.
- **Mill**: the procedural record mill whose output is detected by declared
  payload factory, mill id prefix, and goal family
  (`pipelines/mill_family.py`). `mill_mix` in the census flags records whose
  mill signals belong to a different factory than the directory they were
  published under.

## Rights and provenance

- **Rights policy**: the fail-closed policy from PR #168
  (`pipelines/rights_*.py`, `schemas/rights-policy-v1.mapping.json`) that
  resolves a registry row to `intended_use` and `project_training_policy`.
  Unknown provenance resolves to blocked.
- **Research-only** (`research_only` / `blocked`): frontier hosted-model
  outputs and mill-generated records whose catalogs were authored in Grok
  sessions. Measurable and (where cleared) publishable; never entering SFT,
  DPO, RL, distillation, or any weight update.
- **Training-candidate** (`training_candidate` / `allowed` once the row's
  evidence is in place): procedural generators with human-authored or
  permissively sourced catalogs; admitted simulators; DeepSeek / Nemotron
  lanes after their terms snapshots are pinned.
- **training_ready**: for identity-cleaned or composed records,
  `COMPOSE.json`, and export `provenance.json`, the combined structural and
  rights verdict. Raw-run audits are structural diagnostics only and grant no
  export authority.
- **Model-channel row**: a registry row for a pinned local or OpenRouter
  generator channel; must match `schemas/model-channel-source-policy-v1.json`.
  Its `allowed` value is channel eligibility, not a training-ready claim.
- **Provenance**: recorded origin and transformation history of records
  (`provenance.json`, `provenance.md`). Historical Fable/Grok provenance
  remains reproducible from git history and published Hugging Face artifacts.

## Curation

- **Curation lane**: one of the five ordered transform positions —
  identity, bridge, preferences, coding, rewards — applied by
  `pipelines/compose_curated.py` in a documented order. Six record-level
  transform modules implement them: the coding position dispatches to
  `curate_coding` or `curate_agentic`, not both.
- **Compose manifest** (`manifest/compose-manifest.jsonl`): one entry per
  source record — source hashes, per-lane transform name/version, action,
  reason codes, output hash.
- **Reward sidecar** (`manifest/reward-sidecars.jsonl`): reversible copy of
  every source reward, so reward transforms are auditable.
- **COMPOSE.json**: compose-time record of counts, exclusions by reason code,
  output digests, and the audit result.
- **Eval denylist / do-not-train list**
  (`config/eval-exclusion/eval-denylist.json`, `do-not-train.json`): reviewed
  lists of canonical repositories (and, when present, program and task ids)
  whose records compose excludes, with reason codes `compose.eval_denylisted`
  and `compose.do_not_train_listed` (#494).
- **Repo alias cache** (`config/eval-exclusion/repo-aliases.json`): committed,
  timestamped map of repository renames and transfers that compose uses to
  canonicalize `owner/name` offline; refreshed by
  `scripts/refresh_repo_aliases.py`.
- **Task gate** (`pipelines/task_gate/`): turns mutation proposals into
  verified repair tasks; each proposal gets one of seven verdicts
  (`denylisted`, `parse_error`, `duplicate`, `original_fails`, `timeout`,
  `mutant_passes`, `kept`) (#496). Dedup keys are `task-gate-key/3` over the
  normalized mutant AST, and a normalized copy of a denylisted module is
  denylisted under any id (#530).
- **Sandboxed harness** (`SandboxedHarness`, `--sandbox`): runs the task
  gate's doctests on `code_repair`'s bwrap/Landlock boundary and judges
  HMAC-sealed per-example records in the parent; refuses with
  `TASK_GATE_HARNESS_UNAVAILABLE` rather than falling back (#513).
- **Difficulty band**: the stage after the task gate that runs a student solver
  `attempts_per_task` times on each kept task and labels it `band_kept`,
  `too_easy`, `too_hard`, or `seed_needed` (zero passes) against a required
  `difficulty-band-contract/1` (#512, part of #497).
- **Integration plan** (`curation-integration-plan/v1`): the data-defined
  composition order — a reviewer-readable chain of which lane outputs were
  overlaid in which order.
- **Review sample** (`review-sample.json`, `review-verdicts.json`): the
  stratified human-review sample recorded by `curate_gate.py integrate`, and
  the per-record verdicts a human must supply before promotion.

## Outputs

- **Raw**: dated dumps under `outputs/raw/`; append-only JSONL.
- **Cleaned**: remapped copies under `outputs/cleaned/`; `sim_or_real` is
  never `real`.
- **Curated**: composed, audited, review-sampled destinations under
  `outputs/curated/` (gitignored). Empty as of this writing — no curated
  corpus is published.
- **Export**: the lossless output of `pipelines/export_hf.py` — byte-identical
  payload, viewer Parquet, `train.jsonl` / `eval.jsonl` splits,
  `provenance.json`, and `EVAL_PROTOCOL.md`.
- **release-status.json**: the per-dataset license/release declarations on
  Hugging Face; `python3 pipelines/verify_hf_release.py` fails closed when
  the card, Hub tag, and this file disagree. Its `rights_record` field
  (`"rights.json"` or null) says whether a rights sidecar must be fetched and
  checked (#424).
- **rights.json**: the optional public rights sidecar for a Hub dataset,
  validated by `pipelines/rights_document.py`. Schema `0.1.0` is the
  hosted-frontier route; schema `0.2.0` is the procedural route
  (`source_type: procedural`) bound to a procedural registry row, with
  `release_license: apache-2.0` and `training_ready: false` (#424). It grants
  no training or publish authority.

## Code-driven pipeline

- **Code-driven pipeline**: the refocus direction — AST generation,
  compilation, tests, analysis, tracing, repair, verification, and artifact
  recording — replacing prompt-heavy generation.
- **Catalog** (`catalogs/`): human-authored or permissively sourced program
  sets (e.g. `catalogs/python-repair-v1/`) feeding code-driven generators.
- **Admission**: the gate a code-repair candidate must pass
  (`pipelines/code_repair/admission.py`, `docs/code-repair-admission.md`).
  The registry route is `python-function-repair-factory` under
  `factory-registry-v0.4` (procedural rows since v0.3); the row has no rights
  profile and uses sealed source policy (#432 / code-repair-pilot).
- **Trusted replay**: deterministic re-execution of recorded runs
  (`pipelines/code_repair/trusted_replay.py`). Exact mechanism: TBD.

- **Oracle-grounded family**: generator proposes, oracle measures; reference
  simulators by default, crate-native via `--backend rust` / `sf-oracle`.
- **Tool-world family**: deterministic tool-use environment whose records
  replay from `(pack, seed, actions)`.
- **sf-oracle**: the Rust process adapter in `rust/sf-oracle` speaking the
  `sf-oracle/1` stdin/stdout JSON protocol.

## Misc

- **Spikenaut / Agoge**: the target projects the public dataset family serves
  (e.g. Thalamic Relay Trajectories, Neuromorphic Event-Language Bridge are
  Spikenaut targets; see the dataset table in `README.md`).
- **Preference pair gates**: same-state Thalamic pairs use the same-context
  gate; homogeneous episode pairs use the reviewed trajectory gate; mixed
  side families are excluded with an explicit reason code.
- **No trainer**: the invariant that compose and export never launch training
  and never create or upload a Hugging Face repository.
- **Driver**: `.claude/skills/run-synthetic-factory/driver.py` — the
  operator driver (e.g. `driver.py smoke` for a smoke check).

---


## Dual-import / package child

A `pipelines` module that runs both as `python3 pipelines/x.py` and as
`import pipelines.x` via the assert/join/expose prelude (`CLAUDE.md`). Eight
former direct-only CLIs gained this in #441.

*Last updated: October 22, 2026 · Updated by: Wiki Keeper (Grok Bot) · Code reference: `b5ceeca` (main, #513)*
