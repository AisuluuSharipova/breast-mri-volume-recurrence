# Baseline MRI tumor volume and recurrence after neoadjuvant chemotherapy for breast cancer

[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.25298541.svg)](https://doi.org/10.5281/zenodo.25298541)

Analysis code for the study **"Baseline MRI Tumor Volume and Recurrence After Neoadjuvant Chemotherapy for Breast Cancer: Hypotheses Defined on a Development Cohort and Tested in Two Open Cohorts"**.

**Authors:** Aisuluu Sharipova, Mekia Shigute Gaso. Department of Computer Science, Ala-Too International University, Bishkek, Kyrgyzstan.
**Contact:** aisuluu.sharipova@alatoo.edu.kg

## What the study does

The study defines hypotheses about MRI tumor volume and recurrence on a public development cohort (UCSF, 64 patients). It then tests them in two further open cohorts: I-SPY 1 (221 patients) and Duke (290 patients).

- **H1.** A larger baseline tumor volume is associated with a higher hazard of recurrence.
- **H2.** A poor response to chemotherapy is associated with a higher hazard.
- **H3.** The percent change in volume after the first cycle does not predict recurrence.
- **H4.** MRI adds information to pathology.

### Main results

- **Baseline volume, HR per doubling (H1):**
  - UCSF 1.48
  - I-SPY 1 1.46
  - Duke 1.38
  - Summary 1.42 (95% CI 1.26–1.61), I² = 0%
- **Percent change after the 1st cycle (H3):** no evidence of association. HR 1.00 (95% CI 0.98–1.02) per +10 percentage points in I-SPY 1.
- **Discrimination:** moderate, C-index 0.67–0.68.

## Contents

| File | Description |
|---|---|
| `Breast_MRI_NACT_ANALYSIS.ipynb` | Full analysis with outputs, Sections 1–12 (described below). |
| `requirements.txt` | Python packages used. |
| `data/README.md` | Where to download the six input files. |
| `CITATION.cff` | How to cite this code. |
| `LICENSE` | MIT licence for the code. The data keep their original licences. |

The notebook sections cover:

| Sections | Content |
|---|---|
| 1–8 | UCSF analysis and validation in I-SPY 1 |
| 9 | Duke cohort |
| 10 | Exploratory clinical questions |
| 11–12 | Analyses added during review: patient flow, per-SD sensitivity analysis, random-effects pooling |

The hypotheses were written in the notebook (Section 8c) before the code that loads the I-SPY 1 data.

## Data

The data are public and are **not** included in this repository. Download the six files listed in [`data/README.md`](data/README.md).

## How to run

**Google Colab**

1. Open the notebook in Colab.
2. Upload the six data files to the session's Files panel.
3. Choose Runtime → Run all.

**Locally (Python 3.10 or newer)**

```bash
pip install -r requirements.txt
# put the six data files in the same folder as the notebook
jupyter notebook Breast_MRI_NACT_ANALYSIS.ipynb
```

The survival functions are written by hand with NumPy and SciPy and cross-checked against `lifelines`. A full run takes a few minutes, mostly for the bootstrap.

## Citation

If you use this code, please cite:

> Sharipova A., Gaso M.S. Baseline MRI tumor volume and recurrence after neoadjuvant chemotherapy for breast cancer: analysis code (version v1.0.0). Zenodo, 2026. https://doi.org/10.5281/zenodo.25298542

All versions of the code: https://doi.org/10.5281/zenodo.25298541. See also `CITATION.cff`.
