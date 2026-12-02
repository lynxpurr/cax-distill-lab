# Glossary

- **CAx** — computer-aided technologies: CAD, CAE, CAM, and adjacent engineering software. Used here as the umbrella over the engines the lab can extend to. Engine #1 is Abaqus (CAE).
- **Distillation (this project)** — black-box *instruction* distillation: a teacher LLM produces task samples under document-retrieval anchoring; an executable verification gate filters them; a student model is fine-tuned on the survivors. No logits or KL divergence are involved (PLAN D-02). This is not knowledge distillation in the logit sense.
- **Teacher / student** — the teacher is an API LLM with a pinned model version (a version change is a new data batch); the student is the open model being fine-tuned.
- **Executable verification gate** — L1: the generated script runs headlessly with zero errors; L2: structural assertions pass; L3: key numerical results match the gold within tolerance. All three are required for a pass (specs/12).
- **Arm A / B / C** — A: base model + BM25 retrieval; B: distilled model, no retrieval; C: distilled model + BM25. B and C share one checkpoint (D-13).
- **Engine instance** — one CAx engine's adaptation of the same method (Abaqus is #1). The lab-level method is engine-agnostic; engines are added one at a time.
- **FEM-lab / FT-lab** — neutral aliases for private sibling methodology labs referenced in historical notes. Their repositories and artifacts are not part of this public snapshot.
- **Held-out** — tasks never seen in training. Every verdict is read on held-out tasks; training-time readings are not evidence.
- **Preregistration** — the pass/fail rule and both outcomes are written before a wave runs, and the wording is not edited afterward. The evidence ledger is append-only.
- **Wave (W0–W4)** — the project's unit of work and gate: W0 feasibility, W1 data pipeline, W2 baselines, W3 three-arm verdict, W4 optional extensions.