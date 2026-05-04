# SouperSport

SouperSport is a research‑driven programming language project focused on  
**explicit execution semantics, deterministic behavior where claimed, and  
long‑term system comprehensibility**.

The project explores what becomes possible when execution meaning is treated  
as a first‑class concern rather than an emergent property of tooling or runtime behavior.

---

## Project scope

SouperSport is not a general‑purpose programming language.

It is an effort to design a semantic model in which:

- execution is explicit rather than implicit  
- state transitions are visible and intentional  
- determinism is claimed only where it can be proven  
- meaningful execution traces exist as semantic artifacts  

The goal is not convenience or expressiveness, but **reasoning, explanation,  
and long‑term correctness** in complex systems.

---

## Current status

The project has reached a **V1 semantic baseline**.

Core semantic laws and constraints are stable, and a minimal deterministic  
reference executor exists to validate those semantics.

The reference executor is intentionally minimal and exists to demonstrate:

- deterministic execution from declared, canonical inputs  
- explicit state‑transition traces  
- rule‑driven evaluation  
- provenance binding and reproducibility  

SouperSport is **not** a production language or toolchain.  
Work remains design‑focused.

---

## Canonical resources

- **Project website** (overview and entry point):  
  https://soupersport.dev

- **Canonical repository** (specifications, executor, and history):  
  https://github.com/SouperSport/soupersport

All normative definitions, semantic guarantees, and executable artifacts  
originate in the canonical repository.

---

SouperSport favors explicitness over inference, refusal over ambiguity,  
and semantic clarity over convenience.
