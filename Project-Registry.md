# Recorded results

Browse selected symbolic expressions from the IDM classification experiments. Each entry keeps its recorded figures and downloadable files together.

| Expression | Recorded test AUC |
|---|---:|
| [TEMP_6_038](#temp_6_038)<br>Complexity 38 | 0.939721965599798 |

**Snapshot status:** preserved recorded outputs; historical provenance incomplete.

## TEMP_6_038

Recorded winner associated with the local run directory `output/TEMP_6/`.

| Recorded field | Value |
|---|---|
| Complexity | 38 |
| Loss | 0.115475366577816 |
| Test AUC | 0.939721965599798 |
| Export version label | `5.3.0-ATTEMPT2` |
| Curated snapshot version | `0.1.0` |

> **Evidence boundary:** these are existing recorded outputs. No AUCs were recomputed, figures regenerated, or model retrained for this catalogue. The generating commit, original dataset fingerprint, original split membership, run date, and run-specific selection setting are not established by the winner CSV. This entry is not an independent performance validation.

### Recorded ROC

![Recorded full and magnified ROC curves for TEMP_6_038, with training, validation, test, and total split labels.](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/roc_curve.png)

[Full-size PNG](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/roc_curve.png) · [PDF](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/roc_curve.pdf)

The figure is preserved as saved. Its other split AUC labels are rounded annotations, not newly calculated measurements. The source winner CSV separately supplies only the full-precision test AUC displayed above.

### Expression and downloads

<details>
<summary>Saved SymPy expression</summary>

```text
# Version v5.3.0-ATTEMPT2
0.5329653825951353*mchi1*(sin((-mchi1 + mchipm1)**4)**2)**(1/16)*sin(sinh(1.2624352887127586/mchipm1)) + 0.3618155531824624*mchipm1**(1/4) - 1.505232312261181
```

This is the exported expression text. Its output is a raw, uncalibrated score.

</details>

| Format | View | Raw file |
|---|---|---|
| SymPy text | [View](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression_sympy.txt) | [Raw text](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression_sympy.txt) |
| Python / NumPy | [View](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression_lambda.py) | [Raw Python](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression_lambda.py) |
| TeX source | [View](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression.tex) | [Raw TeX](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression.tex) |
| Formatted expression PDF | [View](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression.pdf) | [Raw PDF](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/expression.pdf) |

The Python module exposes `FEATURES` and `predict(X)`, accepting a DataFrame with the named mass columns. No checkpoint is needed to use the exported module. This curation checks its source structure without executing predictions.

### Additional recorded figures

<details>
<summary>Mass plane: recorded scores and reference labels</summary>

![Recorded TEMP_6_038 mass-plane panels comparing raw scores with reference labels on test, validation, and training data.](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_plane.png)

[Full-size PNG](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_plane.png) · [PDF](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_plane.pdf)

Observed mass pairs, as recorded in the figure. Colours represent raw scores, not calibrated probabilities. The physical meanings of reference labels 0 and 1 are not established by the winner CSV.

</details>

<details>
<summary>One-dimensional scan: charged mass fixed at 2000 GeV</summary>

![Recorded TEMP_6_038 raw score versus neutral mass mchi1, with charged mass mchipm1 fixed at 2000 GeV.](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_scan_1d.png)

[Full-size PNG](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_scan_1d.png) · [PDF](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/mass_scan_1d.pdf)

The saved title identifies `mchipm1 = 2000 GeV` as fixed; the horizontal axis varies `mchi1`. This is a constructed score scan, not a labelled dataset or an AUC measurement.

</details>

<details>
<summary>Validation subset variability: fixed expression, no refitting</summary>

![Recorded TEMP_6_038 validation subset ROC curves, their mean, and a one-standard-deviation band.](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/subset_variability.png)

[Full-size PNG](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/subset_variability.png) · [PDF](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/plots/subset_variability.pdf)

The six subsets reuse one fixed expression. The plotted SD band is not a confidence interval. The saved plot does not establish original training or holdout membership.

</details>

<details>
<summary>Technical record, provenance, and checksums</summary>

[Snapshot manifest](https://github.com/wadewolfie999/pysr_ext_higgs/blob/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/manifest.json) · [Raw manifest](https://raw.githubusercontent.com/wadewolfie999/pysr_ext_higgs/036ab03beca29d1d2cfe9e8466d49123b03dfa77/results/TEMP_6_038/manifest.json)

The manifest preserves the selected winner CSV row and maps its original paths to these curated copies. SHA-256 checksums establish byte identity with the local source files at curation time; they do not establish scientific validity.

| Provenance item | What is established |
|---|---|
| Exported feature names | `mchi1`, `mchipm1`, from the Python module |
| Source export label | `5.3.0-ATTEMPT2`, retained without relabelling |
| Generating commit | Not recorded in the winner CSV |
| Original dataset fingerprint and split membership | Not recorded in the winner CSV |
| Historical run date and selection setting | Not recorded in the winner CSV |
| Other full-precision split AUCs | Not supplied by the winner CSV; not recomputed here |

The current v5.3.0 pipeline defaults to test-AUC ranking. The specific historical invocation is not recorded. If a test score is used to select an expression, it is not an untouched final test estimate; see [scikit-learn's model-selection guidance](https://scikit-learn.org/stable/common_pitfalls#data-leakage). Total AUC is descriptive.

</details>

<details>
<summary>Historical protocol notes</summary>

The earlier registry used `masses_exclusions.csv` with mass features `mchi1` and `mchipm1`, naming test ROC-AUC as the primary metric. It labelled `exclusion` as the evaluation set; in the current code, `exclusion` is the target column, while train, validation, test, and total are evaluation datasets. The following development note is retained as history:

  - I was using the ROC-AUC scored from 'total' split of the data (i.e. the whole input data);
    - Then, while browsing optimized methods, i found out i should use 'val' split!
    - But because my input data is small (~12k), i transferred to 'test' split, since it was close the mean of four auc recorded.
    - I will put a link, writing this bug of mine, in detail.

This records the progression of the author's choices. It does not establish that proximity to the mean of split AUCs makes a score an independent test. Any future selection-rule change is a separate research decision.

</details>

[Back to Home](https://github.com/wadewolfie999/pysr_ext_higgs/wiki/)

<sub>Page version 0.1.0 · Curated snapshot version 0.1.0 · Reviewed 2026-10-25.</sub>
