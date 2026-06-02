---
# REMARK metadata for the Dupor2023-bn course project.
#
# NOTE: This repository does NOT currently meet REMARK Tier 1: there is no
# tagged release, and `reproduce.sh` is inherited from econ-ark/HAFiscal and
# does not reproduce this paper. No tier is claimed. See
# REMARK-TIER-EVALUATION.md for the full assessment.
remark-name: Dupor2023-bn
github_repo_url: https://github.com/nathanrobino/Dupor2023-bn
# tier:  (intentionally unset — not yet Tier 1)
notebooks:
  - ballpark-notebooks/Dupor2023-bn_intro.ipynb
  - ballpark-notebooks/Dupor2023-bn_summary.ipynb
  - ballpark-notebooks/Dupor2023-bn_prior-literature.ipynb
  - ballpark-notebooks/Dupor2023-bn_subsequent-literature.ipynb
  - ballpark-notebooks/Dupor2023-bn_bellman-stages.ipynb
  - ballpark-notebooks/Dupor2023-bn_household-replication.ipynb
tags:
  - REMARK
  - Notebook
  - ballpark
keywords:
  - regional consumption
  - aggregate fiscal multiplier
  - heterogeneous agents
  - incomplete markets
  - fiscal policy
---
# Regional Consumption Responses and the Aggregate Fiscal Multiplier — ballpark study

This repository is a course project (JHU AS.180.606) by Nathan Robino studying
Dupor, Karabarbounis, Kudlyak & Saif Mehkari (2023), *"Regional Consumption
Responses and the Aggregate Fiscal Multiplier,"* *Review of Economic Studies*
90(6):2982–3021.

It contains a **ballpark entry** (literature and model-summary notebooks under
`ballpark-notebooks/`) and a **household Bellman-problem exercise**
(`matsya-exercise/`). It does **not** numerically reproduce the paper's
quantitative results; the reproduction scaffolding in this repo is inherited
from the econ-ark/HAFiscal template and pertains to that project, not this one.
See `REMARK-TIER-EVALUATION.md` for the full REMARK-tier assessment.
