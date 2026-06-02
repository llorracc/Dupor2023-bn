# REMARK Tier Evaluation — Dupor2023-bn

**Date:** 2026-06-02
**Evaluated against:** econ-ark/REMARK `STANDARD.md` (Tiers 1–3)
**Phases performed:** 1 (structural), 2 (metadata / paper-fidelity), 3 (executed
`reproduce.sh`). A remediation step — removing inherited HAFiscal material — was
also carried out; see the end.

## TL;DR

As submitted, this repository did **not** meet even REMARK Tier 1, and it was
**not a reproduction of any paper**. Its genuine content is a *ballpark study*
of Dupor et al. (2023): literature and model-summary notebooks plus a household
Bellman-problem exercise. Everything else was the **econ-ark/HAFiscal template,
unmodified** — including a `reproduce.sh` that (Phase 3) fails immediately
because HAFiscal's `Code/` tree is absent. That inherited material has since
been removed; the repository is now a clean ballpark study — still not a REMARK,
but no longer mislabeled.

## What this repository is (and isn't)

- **Studied paper:** Dupor, Karabarbounis, Kudlyak & Saif Mehkari (2023),
  "Regional Consumption Responses and the Aggregate Fiscal Multiplier,"
  *Review of Economic Studies* 90(6):2982–3021.
- **Genuine content:** `ballpark-notebooks/` (intro, summary, prior/subsequent
  literature, Bellman-stages, household-replication) and `matsya-exercise/`
  (a staged partial-equilibrium household Bellman problem from the paper's §4).
- **Not present:** any numerical reproduction of the paper's results.

## Phase 1–2 findings (as submitted)

Every base / Tier-2 / Tier-3 *file* existed, but the REMARK machinery and
metadata all belonged to **HAFiscal**, not this paper:

| Requirement | As-submitted status |
|---|---|
| Tagged release (semver) | ❌ none (`git tag` empty) |
| `Dockerfile` | HAFiscal's |
| `reproduce.sh` reproduces results | ❌ HAFiscal's script; targets a missing `Code/` tree |
| `LICENSE` | ✅ Apache-2.0 |
| `binder/environment.yml` | HAFiscal's |
| `README.md` (≥50 / ≥100) | 53 lines, but HAFiscal's "Welfare and Spending Effects…" text |
| `REMARK.md` (+ tier) | `remark-name: HAFiscal`, no tier field |
| `CITATION.cff` (valid, this repo) | verbatim HAFiscal incl. DOI `10.5281/zenodo.17861977` |
| `codemeta.json` / `.zenodo.json` | verbatim HAFiscal (same DOI) |

**Tier as submitted: below Tier 1.**

## Phase 3 — reproducibility execution (2026-06-02)

`reproduce.sh` was run via its documented minimal path on macOS (Apple Silicon):

```
$ ./reproduce.sh --comp min
```

**Result: FAILED — exit code 1, after ~33 s.** The UV environment built
successfully (Python 3.9.23), then the computation step died immediately:

```
./reproduce/reproduce_computed_min.sh: line 16: cd:
  .../Dupor2023-bn/Code/HA-Models: No such file or directory
❌ Minimal computational results failed with exit code 1
```

`reproduce.sh` is HAFiscal's and expects HAFiscal's `Code/HA-Models/` tree,
which is not in this repository. **Nothing is computed; no paper's results —
HAFiscal's or Dupor's — are reproduced.** Per the REMARK standard ("if this
script fails, your reproduction is assumed not to have worked"), the base
`reproduce.sh` requirement fails empirically. A full Docker / repo2docker build
was not pursued: the failure is in the reproduction step itself (missing
`Code/`), independent of the environment, and a successful build would only run
HAFiscal's pipeline anyway.

## Remediation performed

1. **Identity corrected** — `README.md`, `REMARK.md`, `CITATION.cff`,
   `codemeta.json`, `.zenodo.json` rewritten to describe this project and to
   drop the HAFiscal authorship and DOI.
2. **Inherited HAFiscal material removed** — the `reproduce*` scripts +
   `reproduce/`, the `@local/` + `@resources/` LaTeX infrastructure, the
   `README/` + `README_IF_YOU_ARE_AN_AI/` doc trees, `Dockerfile` / `binder/` /
   `pyproject.toml` / lockfiles / `environment.yml`, `.devcontainer*/`,
   `.github/` CI, `references.bib`, and assorted dotfiles. What remains is this
   project's own content.

The repository is now an honest **ballpark study** — not a REMARK.

## What it would take to become a genuine REMARK

This is the substantive work, and cannot be done by editing metadata:

- **Tier 1:** add a purpose-built `Dockerfile`, `binder/environment.yml`, and a
  `reproduce.sh` that actually runs and produces *this* project's results (at a
  minimum, building/executing the ballpark notebooks); a `README.md` ≥50
  non-empty lines; and a **tagged release**.
- **Tier 2:** README ≥100 non-empty lines; a `REMARK.md` declaring the tier; the
  (already corrected) `CITATION.cff`.
- **Tier 3:** a genuine numerical reproduction of the paper's quantitative
  findings (the ~\$0.29 non-durable and ~\$0.09 auto local responses, and the
  aggregate fiscal multiplier), plus a real Zenodo DOI tied to a specific git
  tag.
