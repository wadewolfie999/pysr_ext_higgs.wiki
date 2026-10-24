This page tracks symbolic expressions selected from PySR classification experiments for the Inert Doublet Model (IDM).


### Experiment Protocol
- **Input data:** fixed for now, `masses_exclusions.csv`
- **Scope Features:** fixed for now, ['mchi1', 'mchipm1']
- **Primary metric:** ROC-AUC from test split of data 
  - I was using the ROC-AUC scored from 'total' split of the data (i.e. the whole input data);
    - Then, while browsing optimized methods, i found out i should use 'val' split!
    - But because my input data is small (~12k), i transferred to 'test' split, since it was close the mean of four auc recorded.
    - I will put a link, writing this bug of mine, in detail.
- **Evaluation set:** ['exclusion']

## Level 1 — Run Registry

LEVEL 1 — RUN REGISTRY

```
Run_ID:
Date:
Dataset: <`masses_exclusions.csv`>
Features: <['mchi1', 'mchipm1']>
Evaluation Set: ['exclusion']
```
*values encapsulated <>, are mutable values; they might change in future developments.*

## Level 2 — Expression Leaderboard

LEVEL 2 — EXPRESSION LEADERBOARD


```
Expression_ID:
Complexity: 
Loss:
ROC-AUC:
SymPy: {file_url_in_repo}
Lambda: {file_url_in_repo}
TeX: {file_url_in_repo}
PDF: {file_url_in_repo}
```


*This a template, not finalized result. Use `—` for unavailable values.*

A higher ROC-AUC alone does not establish that an expression is validated.
