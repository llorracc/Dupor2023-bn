# Dupor2023-bn — ballpark study of Dupor et al. (2023)

A course project (JHU AS.180.606, *Advanced Macroeconomics / Topics*) by
**Nathan Robino** studying:

> Dupor, Bill; Karabarbounis, Marios; Kudlyak, Marianna; Saif Mehkari, M.
> (2023). "Regional Consumption Responses and the Aggregate Fiscal Multiplier."
> *Review of Economic Studies* 90(6):2982–3021.

The paper uses regional variation in the 2009–12 Recovery Act to estimate that
a \$1 increase in county-level government spending raises local non-durable
consumer spending by \$0.29 and local auto spending by \$0.09, then maps those
regional responses to an aggregate fiscal multiplier with a multi-region New
Keynesian model with heterogeneous agents and incomplete markets.

## What's in this repository

**The author's actual work:**

- **`ballpark-notebooks/`** — a "ballpark entry" on the paper:
  - `Dupor2023-bn_intro.ipynb` — overview
  - `Dupor2023-bn_summary.ipynb` — model / results summary
  - `Dupor2023-bn_prior-literature.ipynb` — prior literature
  - `Dupor2023-bn_subsequent-literature.ipynb` — subsequent literature
  - `Dupor2023-bn_bellman-stages.ipynb` — staged Bellman decomposition
  - `Dupor2023-bn_household-replication.ipynb` — household-side exploration
- **`matsya-exercise/`** — a partial-equilibrium household Bellman problem with
  explicit stage decomposition (SolvingMicroDSOPs style), derived from the
  paper's Section 4 (`household-bellman-problem.md`, `HouseholdChoice.yaml`).

## Important: this is not (yet) a numerical reproduction

This repository was scaffolded from the **econ-ark/HAFiscal** template. As a
result, much of the machinery here — `reproduce.sh` (its header literally reads
"HAFiscal Reproduction Script"), `Dockerfile`, the `reproduce/` tree, `@local/`,
`@resources/`, `pyproject.toml`, and others — belongs to the HAFiscal project,
**not** to this paper, and has not been adapted. Consequently:

- There is **no reproduction of Dupor et al.'s numerical results** here.
- `reproduce.sh` will **not** run as shipped: it expects a `Code/` tree that is
  not present in this repository.
- Earlier versions of `CITATION.cff`, `REMARK.md`, `codemeta.json`, and
  `.zenodo.json` were copied verbatim from HAFiscal and misattributed this
  repository to Carroll et al. with HAFiscal's Zenodo DOI; they have been
  corrected to describe this project honestly.

See **`REMARK-TIER-EVALUATION.md`** for a full assessment against the
econ-ark/REMARK tier standard (current status: below Tier 1).

## Viewing the ballpark notebooks

The notebooks are a MyST project (`ballpark-notebooks/myst.yml`):

```bash
cd ballpark-notebooks
myst start        # or open the .ipynb files in: jupyter lab
```

## License

Apache-2.0 (see `LICENSE`).

## Attribution

Repository and ballpark/exercise content: Nathan Robino (Johns Hopkins
University). Studied paper: Dupor, Karabarbounis, Kudlyak & Saif Mehkari (2023),
cited above and in `CITATION.cff`. Template scaffolding: econ-ark/HAFiscal.
