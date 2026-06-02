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

## Scope

This is a **ballpark study**: it summarizes and analyzes the paper and works
through a household sub-problem. It is not a numerical reproduction of the
paper's quantitative results.

## Viewing the ballpark notebooks

The notebooks are a MyST project (`ballpark-notebooks/myst.yml`):

```bash
cd ballpark-notebooks
myst start        # or open the .ipynb files in: jupyter lab
```

## License

Apache-2.0 (see `LICENSE`).

## Attribution

Repository and content: Nathan Robino (Johns Hopkins University). Studied paper:
Dupor, Karabarbounis, Kudlyak & Saif Mehkari (2023), cited above and in
`CITATION.cff`.
