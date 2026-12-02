# Data provenance (public snapshot)

**This public repository distributes no datasets, model checkpoints, or proprietary
documentation.** It contains the method, governance, and code only. The private fact
source keeps the run artifacts; the public snapshot is re-exported from it by hand.

| Artifact | Origin | License / use | Distribution |
|---|---|---|---|
| Abaqus scripting documentation | Local licensed Abaqus installation | Proprietary (Dassault Systèmes); private experiment only | **Not distributed.** Only derived facts are recorded in `specs/01-anchored-facts.md`; source files never enter any public tree |
| Teacher-generated SFT corpus (W1+) | Teacher LLM + executable verification gate | Derived data; private experiment only (D-08) | **Not distributed** |
| Held-out evaluation set (W1+) | Held-out function families + handwritten gold | Derived data; private experiment only | **Not distributed**; never enters training |

## Boundary statements

- The evaluation set never enters the training corpus; augmentation is sourced from
  the training split only (D-12).
- Teacher version is pinned; a teacher change is a new data batch, and older corpora
  are marked stale (D-03).
- No API keys or credentials are tracked; they are environment variables (D-09).
- No proprietary software artifacts are distributed with this repository.

## Change log (append-only)

- 2026-12-02 · Public snapshot established. Data stay private; this file records the
  public boundary only.