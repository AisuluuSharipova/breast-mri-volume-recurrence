# Input data

The data are not stored in this repository. All files are public. Download them, then put them in the same folder as the notebook (or upload them to Colab).

| File | Cohort | Source |
|---|---|---|
| `SharedClinicalAndRFS.xls` | UCSF, Breast-MRI-NACT-Pilot | The Cancer Imaging Archive, https://doi.org/10.7937/K9/TCIA.2016.QHsyhJKy (clinical data download) |
| `I-SPY 1 All Patient Clinical and Outcome Data.txt` | I-SPY 1 (ACRIN 6657) | The Cancer Imaging Archive, https://doi.org/10.7937/K9/TCIA.2016.HdHpgJLK |
| `ispy1_surv_clinical_data.csv` | I-SPY 1, recurrence-free survival and pCR | Zenodo record of Chitalia et al. (2023), https://zenodo.org/records/7327435 |
| `Data.xlsx` | I-SPY 1, functional tumor volume (FTV) | Zenodo record of Chitalia et al. (2023), https://zenodo.org/records/7327435 |
| `Clinical_and_Other_Features.xlsx` | Duke-Breast-Cancer-MRI | The Cancer Imaging Archive, https://doi.org/10.7937/TCIA.e3sv-re93 |
| `Imaging_Features.xlsx` | Duke-Breast-Cancer-MRI; the variable used is `Volume_cu_mm_Tumor` | The Cancer Imaging Archive, https://doi.org/10.7937/TCIA.e3sv-re93 |

Note: the `Validation_cohort` sheet of `Data.xlsx` also contains 49 UCSF patients. The notebook removes them automatically.

Please follow each dataset's licence and cite the original data publications. They are listed in the references of the paper.
