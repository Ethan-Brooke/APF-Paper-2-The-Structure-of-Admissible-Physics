# Finite Admissibility and the Failure of Global Description

> **Published editions and repository scope — reviewed 2026-12-24.** This repository contains companion materials for APF Paper 2. For the published text, exact-edition citations, and links to its supplements, start with [the Reading Room entry](https://admissibilityphysics.com/papers/paper-2/). The catalog currently lists main-paper version **7.5**, [DOI 10.5281/zenodo.22819524](https://doi.org/10.5281/zenodo.22819524).
>
> For the wider corpus, use the [reading guide](https://admissibilityphysics.com/start-here.html), [topic routes](https://admissibilityphysics.com/topics.html), and [complete Reading Room](https://admissibilityphysics.com/reading-room.html). Bundled manuscripts, code and historical notes may predate this edition. Executable checks report computations, and their results must be interpreted at their stated scope.


## How far can a local description go?

The quantum construction specifies a single setting for its tests. Extending its conclusions to arbitrary physical settings would require a further argument.

[The Quantum Chain V1.9](https://github.com/Ethan-Brooke/The-Quantum-Chain) verifies the reconstruction in Lean 4 for one system drawn in Spencer-Brown’s calculus. The trace rule gives each answer’s share of the recording cost. Its interpretation as a probability remains open.

[Animated walkthrough](https://admissibilityphysics.com/) · [Try the record experiment](https://admissibilityphysics.com/#record-test) · [What V1.9 proves](https://admissibilityphysics.com/quantum-chain/#proof) · [How to cite this work](ai_context/CITING.md)

[AI reading entry point](START_HERE.md) · [Preserved previous README](history/github-refresh-2026-12-06/README.md)

## Companion snapshot notes

The following notes describe the checked-in companion edition. Use the published-edition links above for current claims and the complete corpus.

### Interactive Mathematical Appendix to Paper 2 of the Admissibility Physics Framework

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.18439274.svg)](https://doi.org/10.5281/zenodo.18439274) [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ethan-Brooke/APF-Paper-2-The-Structure-of-Admissible-Physics/blob/main/APF_Reviewer_Walkthrough.ipynb)

[Interactive Derivation DAG](https://ethan-brooke.github.io/APF-Paper-2-The-Structure-of-Admissible-Physics/) · [Theorem Map](#theorem-mapping-table) · [Reviewers' Guide](REVIEWERS_GUIDE.md) · [The full APF corpus](#the-full-apf-corpus) · [Citation](#citation)

> **AI agents:** start with [`START_HERE.md`](START_HERE.md) — operational checklist that loads the framework context in 5–10 minutes. The corpus inventory and full file map are in [`ai_context/repo_map.json`](ai_context/repo_map.json).

---

## Why this codebase exists

Non-closure theorem: the admissibility algebra admits no single representation valid across all admissibility regimes. Nonabelian carrier ranking (SU(3)×SU(2), with the one-U(1) closure proved a-posteriori for the selected matter content); the conditional 1,680-template classification theorem — relative to the declared representation list, multiplicity caps, and filter inputs, the unique minimum-capacity survivor is the 45-Weyl-fermion Standard Model template; capacity partition C_total = 61 = 45 + 4 + 12, read cosmologically as 42 + 19 (Omega_Lambda = 42/61, Omega_m = 19/61).

This repository is the executable, version-locked certificate layer for those claims.

This is a **version-locked release**: the scan's numerical content is locked at the **numerical kernel commit `5bc6193`** of the canonical APF codebase (**v24.3.423**, 2026-07-14; 3,912 bank-registered entries, native `verify_all --bank-audit` 3912/3912, gap 0), with later engine commits limited to count-neutral proof-scope corrigenda (the trail is recorded in the release manifest, `release_audit/scan_inputs.json`); check functions are vendored at the corrigenda-trail head. Each theorem in the manuscript traces to a named `check_*` function in `apf/core.py` or `apf/ec_inventory_reading.py`, callable independently and returning a structured result.

The bundled code requires Python 3.8+ and nothing else — the standard library only.

## How to verify

Three paths, in order of increasing friction:

**1. Colab notebook — zero install.** [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Ethan-Brooke/APF-Paper-2-The-Structure-of-Admissible-Physics/blob/main/APF_Reviewer_Walkthrough.ipynb) Every key theorem is derived inline, with annotated cells you can inspect and modify. Run all cells — the full verification takes under a minute.

**2. Browser — zero install.** Open the [Interactive Derivation DAG](https://ethan-brooke.github.io/APF-Paper-2-The-Structure-of-Admissible-Physics/). Explore the dependency graph. Hover any node for its mathematical statement, key result, and shortest derivation chain to A1. Use **Animate dependency order** to explore the graph. The animation does not execute scientific checks.

**3. Local execution.**

```bash
git clone https://github.com/Ethan-Brooke/APF-Paper-2-The-Structure-of-Admissible-Physics.git
cd APF-Paper-2-The-Structure-of-Admissible-Physics
python verify_all.py
```

Expected output ends:

```
  20 passed, 0 failed, 20 total — <1s
```

`python verify_all.py --paper2-core` is the fast path (the 6 classification-core checks). `python run_checks.py` is a kept convenience alias. No `pip install` is needed — the standard library suffices; `pip install -e .` works if you want the package importable elsewhere.

**The canonical scan executable.** The fermion-content scan — every count in the Supplement I waterfall table — is generated by ONE designated script:

```bash
python fermion_scan_standalone.py               # full audit trail, exact arithmetic
python fermion_scan_standalone.py --emit-audit  # + write release_audit/
```

**4. Individual inspection.**

```python
from apf.bank import get_check
r = get_check('check_L_nc')()
print(r['key_result'])
```

For reviewers, a [dedicated guide](REVIEWERS_GUIDE.md) walks through the logical architecture, the structural assumptions, and the anticipated objections.

---

## The version-locked release and its audit files

The reproducibility contract in Technical Supplement I (v5.4) names five audit files a complete release must carry. They live in [`release_audit/`](release_audit/), generated by `python fermion_scan_standalone.py --emit-audit` at this release's version lock:

| File | Contents |
|---|---|
| `scan_inputs.json` | representation tables, multiplicity caps, filter definitions, equivalence relation, version lock (numerical kernel + corrigenda trail) |
| `scan_outputs.csv` | all 1,680 canonical templates (DOF, CPT class) |
| `filter_waterfall.csv` | F1–F7 survivor counts under the canonical F6 predicate, plus the predicate triple as robustness rows |
| `near_misses.csv` | templates failing only the last nontrivial filter — the 42-DOF stripped generation — plus the non-minimal survivors |
| `certificate.sha256` | SHA-256 of each file and of the ordered bundle |

Two further files extend the contract: `kill_index.csv` (per-candidate first-failing filter for every one of the 1,680 templates) and `chirality_audit.csv` (the true-chirality statistic per canonical survivor — the audit-layer report promised at filter F3, reported rather than consumed as a filter).

The canonical F6 predicate is **full-system non-degeneracy** (10 survivors pre-CPT, 5 post-CPT); the spectator-reduction (8/4) and uniform-dimension (4/2) variants are reported as robustness statistics. The winner — the 45-Weyl-fermion Standard Model template — is identical under all three. Waterfall: 1680 → 348 → 324 → 24 → 12 → 10 → 5 → 1.

---

## Theorem mapping table

This table maps every result in the manuscript to its executable verification.

| Check | Type | Summary |
|-------|------|---------|
| `check_L_nc` | Lemma | L_nc: Non-Closure from Admissibility Physics + Locality. |
| `check_L_irr` | Lemma | L_irr: Irreversibility from Admissibility Physics. |
| `check_T3` | Theorem | T3: Locality -> Gauge Structure. |
| `check_Theorem_R` | Theorem | Theorem_R: Representation Requirements from Admissibility. |
| `check_L_Cauchy_uniqueness` | Lemma |  |
| `check_L_gauge_template_uniqueness` | Lemma | L_gauge_template_uniqueness: SU(N_c)×SU(2)×U(1) is the Unique Gauge Template. |
| `check_L_anomaly_free` | Lemma | L_anomaly_free: Gauge Anomaly Cancellation Cross-Check [P]. |
| `check_L_count` | Lemma | L_count: Capacity Counting — 1 structural enforcement channel = 1 unit. |
| `check_P_exhaust` | Other | P_exhaust: Predicate Exhaustion (MECE Partition of Capacity). |
| `check_L_singlet_Gram` | Lemma | L_singlet_Gram: Singlet Gram Matrix is Rank-1 [P]. |
| `check_L_equip` | Lemma | L_equip: Horizon Equipartition — capacity fractions = energy density fractions. |
| `check_L_saturation_partition` | Lemma | L_saturation_partition: Type-Count Partition is Saturation-Independent [P]. |
| `check_L_self_exclusion` | Lemma | L_self_exclusion: Self-Correlation Excluded from Microstate Counting [P]. |
| `check_T_vacuum_stability` | Theorem | T_vacuum_stability: Vacuum is Absolutely Stable [P]. |
| `check_L_cost_gauge` | Lemma | L_cost_gauge: n(G) = dim(G), hence C(G) = dim(G)·ε — under the operational-encoding and disjoint-anchor-realizability premises, named in the statement. |
| `check_T_sep` | Theorem | T_sep: Separability — module decomposition ⟺ additive enforcement cost. |
| `check_L_loc` | Lemma | L_loc: Locality derived from A1 + M + NT, not assumed. |
| `check_T_field` | Theorem | T_field: Fermion content — the ordered-tuple scan (uniform-dimension F6 path) + the five exclusion proofs, P4 at the corrected class-dominance form (class minimum 54 > 45, witness battery executed). |
| `check_L_F6_not_from_EC` | Lemma | L_F6_not_from_EC: the canonical full-system waterfall (10/5) + the EC/F6 logical-independence computation (all four quadrants witnessed). |
| `check_L_EC_inventory_reading` | Reading | L_EC_inventory_reading: the EC inventory reading (R-EC-inv) — kinematic type-inventory completeness, A1-motivated, not A1-derived; the consistency counter-construction owned in-check. |

Check functions reside in `apf/core.py` (18) and `apf/ec_inventory_reading.py` (2). Every function listed above can be called independently and returns a structured result including its logical dependencies and the mathematical content it verifies.

---

## The derivation chain

```
  Level 0: L_nc · L_irr · T3 · L_loc · T_sep · L_cost_gauge · Theorem_R · L_Cauchy_uniqueness · L_gauge_template_uniqueness · L_anomaly_free · T_field · L_F6_not_from_EC · L_EC_inventory_reading · L_count · P_exhaust · L_singlet_Gram · L_equip · L_saturation_partition · L_self_exclusion · T_vacuum_stability
```

The [interactive DAG](https://ethan-brooke.github.io/APF-Paper-2-The-Structure-of-Admissible-Physics/) shows the full graph with hover details and animated verification.

---

## Repository structure

```
├── README.md                              ← you are here
├── START_HERE.md                          ← AI operational checklist; read-first for AI agents
├── REVIEWERS_GUIDE.md                     ← physics-first walkthrough for peer reviewers
├── interactive_dag.html                   ← interactive D3.js derivation DAG (also served at docs/ via GitHub Pages)
├── repo_map.json                          ← machine-readable map of this repo (root copy of ai_context/repo_map.json)
├── theorems.json                          ← theorem catalog (root copy of ai_context/theorems.json)
├── derivation_graph.json                  ← theorem DAG as JSON (root copy of ai_context/derivation_graph.json)
├── ai_context/                            ← AI onboarding pack (corpus map, theorems, glossary, etc.)
│   ├── AGENTS.md                          ← authoritative entry point for AI agents
│   ├── FRAMEWORK_OVERVIEW.md              ← APF in 5 minutes
│   ├── GLOSSARY.md                        ← axioms, PLEC primitives, epistemic tags
│   ├── AUDIT_DISCIPLINE.md                ← engagement posture for critique/proposal
│   ├── OPEN_PROBLEMS.md                   ← catalog of open problems + verdicts
│   ├── repo_map.json                      ← machine-readable map of this repo
│   ├── theorems.json                      ← machine-readable theorem catalog
│   ├── derivation_graph.json              ← theorem DAG as JSON
│   └── wiki/                              ← bundled APF wiki (concepts, papers, codebase)
├── apf/
│   ├── core.py                            ← 18 theorem check functions (numerical kernel 5bc6193; corrigenda-trail head)
│   ├── ec_inventory_reading.py            ← the canonical F6 waterfall + EC/F6 independence (2 checks)
│   ├── apf_utils.py                       ← exact arithmetic + helpers
│   └── bank.py                            ← registry and runner (20 checks)
├── release_audit/                         ← the audit-file bundle (scan_inputs.json, scan_outputs.csv,
│                                            filter_waterfall.csv, near_misses.csv, kill_index.csv,
│                                            chirality_audit.csv, certificate.sha256)
├── fermion_scan_standalone.py             ← THE CANONICAL SCAN EXECUTABLE (v4.3; emits release_audit/)
├── docs/
│   └── index.html                         ← interactive derivation DAG (GitHub Pages)
├── APF_Reviewer_Walkthrough.ipynb         ← Colab notebook
├── verify_all.py                          ← full-registry verifier (--paper2-core fast path)
├── run_checks.py                          ← convenience alias
├── pyproject.toml                         ← package metadata
├── zenodo.json                            ← archival metadata
├── Paper_2_Structure_of_Admissible_Physics_v7.3.tex                          ← the paper
├── Paper_2_Structure_of_Admissible_Physics_Supplement_v5.4.tex               ← Technical Supplement I — The Classification Core
├── Paper_2_Foundational_Gauge_Program_Supplement_v1.0.tex                    ← Technical Supplement II — The Foundational Gauge Program

└── LICENSE                                ← MIT
```

---

## What this paper derives and what it does not

**Derived:** (see Theorem mapping table above)

**Not derived here:** Specific results outside this paper's scope live in companion papers — see the corpus table below for the full corpus (Papers 0-42).

---

## Citation

```bibtex
@software{apf-paper2,
  title   = {The Structure of Admissible Physics: Non-Closure, Gauge Origin, Capacity Counting, and the 61-Type Partition},
  author  = {Brooke, Ethan},
  year    = {2026},
  doi     = {10.5281/zenodo.18439274},
  url     = {https://github.com/Ethan-Brooke/APF-Paper-2-The-Structure-of-Admissible-Physics}
}
```

For the full citation lineage (concept-DOI vs version-DOI, related identifiers, bibtex for all corpus papers), see [`ai_context/CITING.md`](ai_context/CITING.md).

---

<!-- FOOTER:start -->
---

## Published corpus

Use the [complete Reading Room](https://admissibilityphysics.com/reading-room.html) for the current public catalog and exact-edition citations.

## Author

Ethan Brooke — Independent Researcher, San Anselmo, California, USA.

- ORCID: [0009-0001-2261-4682](https://orcid.org/0009-0001-2261-4682)
- LinkedIn: [linkedin.com/in/ethanbrooke](https://www.linkedin.com/in/ethanbrooke/)
- GitHub: [github.com/Ethan-Brooke](https://github.com/Ethan-Brooke)
- Contact: brooke.ethan@gmail.com

MIT — see [LICENSE](LICENSE).
<!-- FOOTER:end -->
