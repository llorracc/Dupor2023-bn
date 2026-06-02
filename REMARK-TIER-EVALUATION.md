# REMARK Tier Evaluation — Dupor2023-bn

**Date:** 2026-06-02
**Evaluated against:** econ-ark/REMARK `STANDARD.md` (Tiers 1–3)
**Scope:** Static structural + metadata evaluation (Phases 1–2). Executing
`reproduce.sh` inside a built environment (Phase 3) was **not** performed for
this document.

## TL;DR

This repository is **below Tier 1**. It contains genuine *ballpark* study
material on Dupor et al. (2023), but is otherwise the **econ-ark/HAFiscal
template, essentially unmodified** — the REMARK reproduction machinery, the
README, and all citation/metadata describe HAFiscal, not this paper. It does
not reproduce the paper's numerical results, has no `Code/` tree, and has no
tagged release.

## What this repository actually is

- **Studied paper:** Dupor, Karabarbounis, Kudlyak & Saif Mehkari (2023),
  "Regional Consumption Responses and the Aggregate Fiscal Multiplier,"
  *Review of Economic Studies* 90(6):2982–3021.
- **Genuine content (the author's work):**
  - `ballpark-notebooks/` — a "ballpark entry": intro, summary, prior- and
    subsequent-literature, a Bellman-stages notebook, and a
    household-replication notebook on the paper.
  - `matsya-exercise/` — a partial-equilibrium household Bellman problem with
    explicit stage decomposition, derived from the paper's Section 4.
- **Inherited scaffolding (not this paper):** `reproduce.sh` (its header reads
  "HAFiscal Reproduction Script"), `Dockerfile`, the entire `reproduce/` tree +
  saved benchmarks, `@local/`, `@resources/`, `README_IF_YOU_ARE_AN_AI/`,
  `README/`, `pyproject.toml`, etc. — all from econ-ark/HAFiscal. About 90 files
  still carry HAFiscal text, HAFiscal authorship (Carroll, Crawley, Du,
  Frankovic, Tretvoll), and/or HAFiscal's Zenodo DOI `10.5281/zenodo.17861977`.
- **No numerical reproduction** of Dupor et al. exists; the `Code/` tree that
  the inherited `reproduce.sh`/README reference is absent (and was `.gitignore`d).

## Requirement-by-requirement

### Base requirements (all tiers)

| Requirement | Status | Evidence |
|---|---|---|
| Tagged release (semver) | ❌ FAIL | `git tag` is empty |
| `Dockerfile` present | ⚠️ present, but HAFiscal | builds the HAFiscal env, not this paper |
| `reproduce.sh` reproduces all results | ❌ FAIL | it is HAFiscal's script; references a missing `Code/` tree; reproduces (at best) HAFiscal, not Dupor |
| `LICENSE` | ✅ | Apache-2.0 |
| `binder/environment.yml` | ⚠️ present, but HAFiscal | HAFiscal environment |
| `README.md` present | ✅ (content wrong) | describes HAFiscal |

### Tier 1 (Docker)

| Requirement | Status |
|---|---|
| All base requirements | ❌ (fails tag + reproduce.sh) |
| `README.md` ≥ 50 non-empty lines | ✅ 53 — but describes the wrong paper |
| `CITATION.cff` (optional) | ⚠️ present, but verbatim HAFiscal |

**Tier 1 verdict: NOT met.**

### Tier 2 (Reproducible)

| Requirement | Status |
|---|---|
| All Tier 1 | ❌ |
| `README.md` ≥ 100 non-empty lines | ❌ 53 |
| `REMARK.md` with tier + metadata | ❌ `remark-name: HAFiscal`, no tier field |
| valid `CITATION.cff` for this repo | ❌ HAFiscal title/authors/DOI |

**Tier 2 verdict: NOT met.**

### Tier 3 (Published)

| Requirement | Status |
|---|---|
| All Tier 2 | ❌ |
| `REMARK.md` `tier: 3` | ❌ |
| Zenodo DOI matching a tag | ❌ the only DOI present is HAFiscal's, and there is no tag |

**Tier 3 verdict: NOT met.**

## Remediation roadmap

**Mechanical (no modelling required):**

1. Correct the repository identity — `CITATION.cff`, `README.md`, `REMARK.md`,
   `codemeta.json`, `.zenodo.json` — to describe *this* project and stop
   asserting HAFiscal authorship and HAFiscal's DOI. *(Done on the
   `fix/repo-identity-metadata` branch.)*
2. Decide what to do with the inherited HAFiscal scaffolding (`reproduce/`,
   `@local/`, `@resources/`, `Dockerfile`, `binder/`, `pyproject.toml`, etc.):
   either remove it or replace it with content specific to this project.
   *(Not done — large, and needs a human decision.)*
3. Create a tagged release **once the content is honest and a `reproduce.sh`
   actually runs.** (Tagging now would certify a non-working, mislabelled repo.)

**Substantive (the real work — cannot be done by editing metadata):**

4. Provide a `reproduce.sh` that actually produces *this* repo's results. At a
   minimum it could build/execute the ballpark notebooks; for a genuine
   *reproduction* tier it must compute the paper's quantitative findings (the
   ~\$0.29 non-durable and ~\$0.09 auto local consumption responses, and the
   aggregate fiscal multiplier).
5. For Tier 3 only: mint a real Zenodo DOI tied to a specific git tag.

## What the accompanying branch changed

Honest-identity corrections to the five metadata/doc files in item 1 above. The
inherited HAFiscal scaffolding, the ballpark notebooks, and the Matsya exercise
were left untouched. No release was tagged, and `reproduce.sh` was not run.
