# Leaderboard

This page tracks symbolic expressions selected from PySR classification experiments for the Inert Doublet Model (IDM).

Each row represents one symbolic expression. Every record links to its originating run, evaluation results, and three representations of the expression: SymPy, Lambda, and LaTeX.

## Evaluation Protocol

- **Primary metric:** ROC-AUC.
- **Evaluation set:** Explicitly identify the dataset split associated with each score.
- **Comparability:** Compare scores directly only when their evaluation conditions are compatible.
- **Reproducibility:** Preserve the originating run and links to the supporting evidence.

## Expression Leaderboard

| Expression ID | Run ID | Features | Expression | Evaluation Set | ROC-AUC | Complexity | SymPy | Lambda | LaTeX | Status |
|---|---|---|---|---|---:|---:|---|---|---|---|
| `expr-id-01` | `run-01` | `x1, x2` | $x_1 + x_2$ | Test | — | — | [SymPy](link) | [Lambda](link) | [LaTeX](link) | Candidate |
| `expr-id-02` | `run-02` | `z1, z2` | $\frac{z_1}{1 + z_2^2}$ | Test | — | — | [SymPy](link) | [Lambda](link) | [LaTeX](link) | Candidate |
| `expr-id-03` | `run-03` | `x1, x2` | $\log\!\left(1 + x_1^2\right) - x_2$ | Test | — | — | [SymPy](link) | [Lambda](link) | [LaTeX](link) | Candidate |

*The row above is a placeholder, not an experimental result. Use `—` for unavailable values.*

## Status Conventions

- **Candidate:** Selected for further inspection or evaluation.
- **Validated:** Passed the project's documented validation criteria.
- **Rejected:** Failed a documented criterion.
- **Superseded:** Retained as historical evidence but replaced for the same experimental purpose.

A higher ROC-AUC alone does not establish that an expression is validated.
