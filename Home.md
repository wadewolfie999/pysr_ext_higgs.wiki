# Welcome to the `pysr_ext_higgs` Wiki

*based on the work: [PySR paper](https://arxiv.org/abs/2305.01582)*

This wiki documents the development, execution, and evaluation of classification experiments by symbolic-regression using **PySR** in the extended-Higgs sector of BSM-models, specifically Inert Doublet Higgs Model. (or IDM for short).

## Getting Started

- **Local setup and execution:** Follow the [repository README](https://github.com/wadewolfie999/pysr_ext_higgs#readme) to prepare your environment and start working on the project.
- **Experiment results:** Visit the [[Project Registry]] to compare recorded runs and their outcomes.
- **Experiment documentation:** Use this wiki to record configurations, observations, limitations, and decisions that should remain accessible beyond an individual experiment.

## Research Workflow

Current workflow for an experiment is:

1. [Define the research question and dataset.]
   - needs work to be definable - its current status quo is fixed on IDM dataset
2. Configure and execute the PySR search.
   - the **`PySRRegressor()`** function - [Line 46 of `main.py`]
3. Inspect the candidate symbolic expressions.
   - they're in the directory specified **`RUN_ID`**  [Line 14 of `main.py`]
4. Evaluate the selected expression using explicitly identified evaluation datasets.
   - I do my evaluation plots via `plot_sr.py`
   - If you wanted to do it via Jupyter Notebook; 
      - I've put `plot.ipynb` as an example of same eval plots
5. Record the results, limitations, and conclusions.

Each stage should leave enough information to understand what was done, why it was done, and how the result can be reproduced. 

##
if something was lacking, please let me know via: 
- Dropping it in the [Issues](https://github.com/wadewolfie999/pysr_ext_higgs/issues);
- Emailing it to me via either emails below:
  ```txt
    va.gorgin@mail.sbu.ac.ir
  ```
  ```txt
    wadewolfie999@gmail.com
  ```