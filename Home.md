# synthetic-factory

![A compact factory of paper examples moves through evidence and deduplication gates to an organized artifact stack](assets/wiki-cover.png)

*Wiki cover illustration by Codex (OpenAI).*

**Registry, schemas, pipelines, and tests for synthetic data generated without a
frontier model producing it.**

This wiki covers the `rmems/synthetic-factory` repository: stdlib-only Python
pipelines under `pipelines/` (direct CLI and package-importable children; #441), a reviewed factory registry in
`config/FACTORY-REGISTRY.json`, schemas and rights-policy mappings in
`schemas/`, and an operator driver at
`.claude/skills/run-synthetic-factory/driver.py`. There is no service to boot
and no third-party runtime dependency. Dataset payloads live outside git and
are published to Hugging Face separately.

The repo is being refocused from prompt-heavy synthetic generation to a
**code-driven pipeline**: AST generation, compilation, tests, analysis, tracing,
repair, verification, and artifact recording. Prompted outputs from proprietary
frontier models are research-only under the project rights policy; the reusable
training data the project aims to produce comes from code and telemetry
artifacts.

## Pages

- [Getting Started](Getting-Started) — prerequisites, setup, and the first
  commands to run.
- [Architecture](Architecture) — the code-driven pipeline stages, the factory
  registry, and the fail-closed rights policy.
- [Glossary](Glossary) — key terms used across the repo and this wiki.

## Ground rules

- The repository is the source of truth; raw JSONL is append-only.
- Historical corpora (Claude Fable 5 / Grok 4.6 families) are research-only:
  `intended_use: research_only`, `project_training_policy: blocked`.
- New records come from registry-registered generators, not hosted-model
  prompting on `main`.
- **No trainer.** Nothing in this repo launches training; pipelines produce
  verified splits and an evaluation protocol on disk.

---

## Latest documentation refresh

- [Operator recipes and evidence validation](Getting-Started#operator-recipes-and-evidence-validation)
- [Devin DeepWiki](https://app.devin.ai/org/your-organization-d33af45a/wiki/rmems/synthetic-factory?branch=main)
- [Repository revision reviewed](https://github.com/rmems/synthetic-factory/tree/c39669bc27ddec33c044a25209b62f057aebf542)

*Wiki updates by Codex (OpenAI).*
