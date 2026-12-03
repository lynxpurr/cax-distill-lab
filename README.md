# CAx Distill Lab

**Black-box instruction distillation for CAx (CAD/CAE/CAM) script assistants.** A teacher LLM generates task samples under document-retrieval anchoring; an executable verification gate filters them; a small open model is fine-tuned on what survives. **Engine #1: Abaqus.**

[中文](README.zh.md)

> **What "distill" means here:** black-box *instruction* distillation — teacher text in, verified SFT data out. No logits, no KL divergence. It is not knowledge distillation in the logit sense.

## Status

Phase 1, engine #1 (Abaqus): **W0 five-check passed (2026-12-02)**; W1 data pipeline is next. This public repository is a snapshot of the method, the governance template, and the evaluation design. Datasets, model checkpoints, and proprietary documentation are **not** distributed.

| Engine | Status | Notes |
|---|---|---|
| Abaqus (Python scripting) | Phase 1 (W0 passed) | First engine instance; headless execution is the truth source |
| Other CAx engines (COMSOL, Marc, …) | Roadmap | The lab is designed to add engines one at a time; the method is engine-agnostic |

## The experiment

Main scenario: *one-sentence parametric modeling* — a one-sentence requirement maps to an executable Abaqus Python script, under four constraints (PLAN D-14).

| Arm | Model | Retrieval at inference | Question |
|---|---|---|---|
| A | base | yes (BM25) | What does the base model already know? |
| B | distilled | no | What did distillation put into the weights? |
| C | distilled | yes (BM25) | Does retrieval add anything on top? |

Main metric: **executable pass rate on held-out script tasks** — L1 headless run with zero errors ∧ L2 structural assertions ∧ L3 numerical equivalence. No LLM judge in the main metric. B and C share one checkpoint (D-13), so the three-arm design does not double the training budget.

A "no gain" verdict is a valid, preregistered outcome. The student's ceiling is teacher quality × filter quality; black-box distillation cannot fix a teacher that is wrong.

## Repository map

- `CONSTITUTION.md` — non-negotiable constraints; `PLAN.md` — decisions, risks, preregistration; `HANDOFF.md` — session handoff
- `SPEC-INDEX.md` — routing table; `specs/` — anchored facts; data, training, evaluation, and environment design
- `notes/` — lessons, playbook, map; `research/` — external landscape
- `tools/` — run scripts and the evaluation plugin (grows from W0); `data/` — provenance only (no data)
- `.agents/skills/cax-distill-lab/` — agent routing for this repository

Detailed specifications are in Chinese (the author's working language); this English README is the entry point.

## Quick start

```bash
git clone https://github.com/lynxpurr/cax-distill-lab.git && cd cax-distill-lab
git clone https://github.com/lynxpurr/ft-labkit.git ../ft-labkit
export PYTHONPATH="$PWD/../ft-labkit:$PYTHONPATH"
cp labkit.toml.example labkit.toml   # fill in your local paths
python3 -m labkit doctor
```

Requires Linux, Python 3.11+, and a licensed local Abaqus installation for the execution gate. The teacher key is an environment variable (`DASHSCOPE_API_KEY`); no key is stored in the repository (PLAN D-09).

## Boundaries

- **Research only.** Not a production engineering tool. Any generated script must be reviewed by a qualified engineer before it is used on a real analysis.
- **No affiliation.** Abaqus is a registered trademark of Dassault Systèmes. This is an independent research project and is not affiliated with, endorsed by, or sponsored by Dassault Systèmes.
- **No data or weights.** Derived corpora, evaluation sets, and checkpoints are not published (CONSTITUTION §3, D-08). Only the method, governance, and code are public.
- **Honest limits.** Black-box distillation has no logits; the teacher is an API with a pinned version; a distribution shift in the teacher is treated as a new data batch.

## Related public projects

- [ft-labkit](https://github.com/lynxpurr/ft-labkit) — the experiment scaffold: preregistration, append-only evidence, gates
- [med-diag-lab](https://github.com/lynxpurr/med-diag-lab) — a public fine-tuning lab by the same author
- [vericax](https://github.com/lynxpurr/vericax) — artifact-centric verification benchmark for CAx agents
- [cae-gym](https://github.com/lynxpurr/cae-gym) — solver-in-the-loop RLVR environment for CAE deck generation

## License

Apache-2.0. See [LICENSE](LICENSE) and [NOTICE](NOTICE).