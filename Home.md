# Welcome to the `pysr_ext_higgs` Wiki

This wiki documents the development, execution, and evaluation of classification experiments by symbolic-regression using **PySR** in the BSM models, specifically extended-Higgs sector models. Our current focus is Inert Double Higgs Model. (or IDM for short)&#x20;

## Getting Started

- **Local setup and execution:** Follow the [[repository README](https://github.com/wadewolfie999/pysr_ext_higgs#readme)](https://github.com/wadewolfie999/pysr_ext_higgs#readme) to prepare your environment and start working on the project.
- **Experiment results:** Visit the [[Leaderboard]] to compare recorded runs and their outcomes.
- **Experiment documentation:** Use this wiki to record configurations, observations, limitations, and decisions that should remain accessible beyond an individual experiment.

## Research Workflow

Current workflow for an experiment is:

1. Define the research question and dataset. 
   \- needs work to be definable
2. Configure and execute the PySR search.
   \- the `PySRRegressor()` function in the `main.py`
3. Inspect the candidate symbolic expressions.
   \- they're in the \*\*`RUN_ID`\*\*  [Line 14 of `main.py`]
4. Evaluate the selected expression using explicitly identified evaluation datasets.
   \- I do my evaluation in py scripts, here, `plot_sr.py`
   \- You can do yours the same, or via Jupyter Notebook; 
   &#x20; \- `plot.ipynb` is an example of same plots in `plot_sr.py` but in Jupyter Notebook.
5. Record the results, limitations, and conclusions.

Each stage should leave enough information to understand what was done, why it was done, and how the result can be reproduced. if something was lacking, please: 
\- Drop it in the [Issues]\([https://github.com/wadewolfie999/pysr_ext_higgs/issues](https://github.com/wadewolfie999/pysr_ext_higgs/issues)); or,
\- Email it to me:
\`\`\`txt
va.gorgin\@mail.sbu.ac.ir
wadewolfie999\@gmail.com
\`\`\`