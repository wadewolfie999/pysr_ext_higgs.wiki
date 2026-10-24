This page tracks symbolic expressions selected from PySR classification experiments for the Inert Doublet Model (IDM).

Each row represents one symbolic expression. Every record links to its originating run, evaluation results, and three representations of the expression: SymPy, Lambda, and LaTeX.

### Evaluation Protocol

- **Primary metric:** ROC-AUC.
- **Evaluation set:** Explicitly identify the dataset split associated with each score.
- **Comparability:** Compare scores directly only when their evaluation conditions are compatible.
- **Reproducibility:** Preserve the originating run and links to the supporting evidence.


## Level 1 — Run Registry

LEVEL 1 — RUN REGISTRY

```
Run ID:
Date:
Dataset: `masses_exclusions.csv`
Features: ['mchi1', 'mchipm1']
Evaluation Set: ['exclusion']
```


## Level 2 — Expression Leaderboard

LEVEL 2 — EXPRESSION LEADERBOARD


```
Expression ID:
ROC-AUC:
Complexity: 
SymPy: <file_url_in_repo>
Lambda: <file_url_in_repo>
TeX: <file_url_in_repo>
PNG: <file_url_in_repo>
```


*This a template, not finalized result. Use `—` for unavailable values.*

## Status Conventions

- **Candidate:** Selected for further inspection or evaluation.
- **Validated:** Passed the project's documented validation criteria.
- **Rejected:** Failed a documented criterion.
- **Superseded:** Retained as historical evidence but replaced for the same experimental purpose.

A higher ROC-AUC alone does not establish that an expression is validated.
