# AUTGI-2026 — Cross-sectional Cohort Summary Statistics

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX)

<!-- Replace XXXXXXX above with your Zenodo record ID once the DOI is minted. -->

Reproducible Jupyter notebook that generates the **population-characterization table
(Table 1)** for the cross-sectional cohort of the AUTGI-2026 study — demographic, clinical,
and dietary summary statistics by Study Group.

## Overview

`Summary Statistics for Cross-sectional Cohort.ipynb` loads the study metadata, restricts it
to the cross-sectional (**CS**) cohort (*n* = 251), and builds a grouped summary table
comparing typically developing children (**TD**, n = 101), unaffected siblings (**SIB**,
n = 45), and children with autism spectrum disorder (**ASD**, n = 105).

- **Continuous variables** are summarized as **median [Q1, Q3]** and compared with the
  **Kruskal–Wallis** test.
- **Categorical variables** are reported as **n (%)** and compared with the **chi-square**
  test.
- All omnibus *p*-values are **Bonferroni-corrected** across the tabulated variables; values
  > 0.5 are shown as `n.s.`, and significant cells (*p* < 0.05) are highlighted.

The table is built with [`tableone`](https://pypi.org/project/tableone/) and rendered with
section bands (Demographics / Clinical / Diet · Microbiome).

## Repository contents

| File | Description |
| --- | --- |
| `Summary Statistics for Cross-sectional Cohort.ipynb` | The analysis notebook. |
| `statistics-env.yml` | Conda/Mamba environment specification. |
| `LICENSE` | MIT license. |
| `README.md` | This file. |

## Data

The analysis requires the master workbook **`AUTGI-2026.xlsx`**, which is archived separately
on **Mendeley Data** (DOI: _to be added_). It is **not** included in this repository.

Two sheets are used:

- **`Cohort Inclusion`** — one row per subject (`IntSubjectID`) with cohort-membership flag
  columns (`CS`, `DI`, `Prospective Metadata`), where `1` = included and `0` = excluded.
- **`Metadata`** — one row per subject (`Subject ID`) with the demographic, clinical, and
  dietary variables.

By default the notebook expects the workbook one level above itself
(`input_file = "../AUTGI-2026.xlsx"`). After downloading it from Mendeley Data, either place
it there or edit the `input_file` path near the top of the notebook.

## Requirements

- [conda](https://docs.conda.io/) or [mamba](https://mamba.readthedocs.io/)
- Python 3.12 (pinned in the environment file)

Create and activate the environment:

```bash
mamba env create -f statistics-env.yml      # or: conda env create -f statistics-env.yml
conda activate statistics-env
```

Core packages: `pandas`, `numpy`, `scipy`, `openpyxl`, `jupyterlab`, `ipykernel`, and
`tableone` (installed via pip).

## Usage

```bash
conda activate statistics-env
jupyter lab            # or: jupyter notebook
```

Open `Summary Statistics for Cross-sectional Cohort.ipynb` and run all cells
(**Kernel → Restart & Run All**). The final cell renders Table 1.

## Output

A styled **Table 1** summarizing the CS cohort by Study Group, with Bonferroni-adjusted
*p*-values for each variable. Significant group differences include GI symptom burden (GISI),
functional GI disorder (FGID) prevalence, food variety, and sex distribution.

## Citation

If you use this notebook, please cite both the associated paper and this software deposit:

> **AUTGI-2026.** _[Full author list, title, journal, year, DOI — to be added]._

> _[Author(s)]._ *AUTGI-2026 — Cross-sectional Cohort Summary Statistics* (Version vX.Y)
> [Computer software]. Zenodo. https://doi.org/10.5281/zenodo.XXXXXXX

Dataset: _[Author(s)]._ *AUTGI-2026 dataset.* Mendeley Data. _[DOI to be added]._

## License

Released under the [MIT License](LICENSE).

## Author

Per Aspera Adastra — _[corresponding-author contact to be added]._
