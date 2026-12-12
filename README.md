# CAx Distill Lab

**Black-box instruction distillation for CAx (CAD/CAE/CAM) script assistants.** A teacher LLM generates task samples under document-retrieval anchoring; an executable verification gate filters them; a small open model is fine-tuned on what survives. **Engine #1: Abaqus.**

[中文](README.zh.md)

> **What "distill" means here:** black-box *instruction* distillation — teacher text in, verified SFT data out. No logits, no KL divergence. It is not knowledge distillation in the logit sense.

## Status

Phase 1, engine #1 (Abaqus): **closed (W0–W6; final waves 2026-12-08, closeout decisions 2026-12-12)** — data pipeline, H1 baseline, three-arm distillation, contract robustness, unseen-world generalization, and a capacity/scale comparison. This public repository is a snapshot of the method, the governance template, and the evaluation design. Datasets, model checkpoints, and proprietary documentation are **not** distributed.

| Engine | Status | Notes |
|---|---|---|
| Abaqus (Python scripting) | Phase 1 closed (W0–W6) | First engine instance; headless execution is the truth source |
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

## Results so far

Benchmark: 30 held-out tasks (20 cube + 10 geometry families), strict L1∧L2∧L3 first-shot, no LLM judge.

| Arm | Model | Available |
|---|---|---|
| A | general LLM + BM25 (best of 5 models × 4 retrieval conditions) | 2/30 (6.7%) |
| B | distilled 8B (QLoRA) | 5/30 (16.7%) |
| C | distilled 8B + BM25 | 9/30 (30.0%) |

A contract-robustness iteration then added ambiguous wording and omitted step names to the training data (the assistant scripts were already verified; no teacher calls). On the same benchmark, B and C reach 30/30 (100%), while in-distribution holdout is 78% and explicit-contract tasks are 60/60. This is a benchmark-specific result: the benchmark's prompt formats are covered by the augmentation.

**Phase 1 final readout (W5, unseen world).** On 40 unseen-family tasks, distillation generalizes *contract robustness* — the unseen-wording family passes 10/10, including English — but not *structure*: unseen unit systems, long ODB chains, and new geometry families start at 32.5% zero-shot and reach 87.5% only after deterministic per-family augmentation (no teacher calls). Truly novel geometry families outside the training design space stay at 0/8. Conclusion: the engine prices coverage *per family*.

**Phase 1 final readout (W6, capacity and data scale).** Five arms on the same corpus, recipe, and step count (4B bf16 LoRA at 100/50/25% of the data, 8B QLoRA, 14B QLoRA): E5 coverage rises monotonically with capacity (85% → 87.5% → 92.5%); the ambiguity guard is *data-bound, not capacity-bound* (it degrades with less data, not with a smaller model); the first stable nonzero on truly-novel families appears only at 14B (3/8); and coverage is robust to data scale — 25% of the corpus already reaches the 8B level. Promoted checkpoint: r3 (8B QLoRA); the 14B arm is recorded as the capacity-frontier artifact and the phase-2 carrier. Total training cost: ~28 GPU-hours across 10 adapters on a single 16 GB card.

Caveats: L3 compares to a reference ODB within 1e-6 relative tolerance, so alternative valid modeling choices can fail; the novel-family evaluation is small (n=8); all arms are single-seed; the 8B and 14B arms are both 4-bit QLoRA, so the 14B potential is not fully realized.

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