# Obesity–depression associations and predictive transportability (APTA)

Code for the manuscript *"Consistent Obesity–Depression Associations Coexist With Poor Predictive Transportability: Auditing Deployment Across US and Korean National Surveys"* (submitted to IEEE JBHI).

The code develops a model for current depressive symptoms (PHQ-8 ≥ 10) in NHANES 2005–2018. It then evaluates the model's transportability to external sets:

- NHANES 2021–2023
- NHIS 2019+2022 and NHIS 2025
- KNHANES 2022 and 2024

**APTA** is a budget-conditional decision rule. It keeps, updates or suspends the model using a small labelled local sample. The rule (v6) was locked before its confirmatory evaluation on KNHANES 2018 and 2020, which had not been used before. See `chronologie_APTA.md` for the timeline and the SHA-256 fingerprints of the locked code.

## Contents

| File | Purpose |
|---|---|
| `notebooks/obesite_depression_kaggle_v6.ipynb` | Full analysis in Python, with the locked APTA v6 rule, comparators and semi-synthetic simulation |
| `notebooks/phq_invariance_cfa_v2.ipynb` | Multigroup ordinal CFA of the PHQ-8 in R (lavaan, WLSMV) |
| `chronologie_APTA.md` | Rule timeline and fingerprints of the locked code |

## Data (not included)

No data are redistributed in this repository.

- **NHANES** and **NHIS** are public. The notebook downloads them from the CDC websites, so Internet access is required.
- **KNHANES** (2018, 2020, 2022, 2024) is freely available after registration at <https://knhanes.kdca.go.kr>. Its terms do not allow redistribution, so each user must download the `hnYY_all.sas7bdat` files and add them as a private Kaggle dataset.

## How to run

1. Create a private Kaggle dataset with the KNHANES `.sas7bdat` files.
2. Import `obesite_depression_kaggle_v6.ipynb` into Kaggle and add that dataset as input. Set Internet to On and the accelerator to CPU.
3. Use **Save & Run All**. The run takes about 4–5 h on CPU and writes all results to `/kaggle/working/results_v6`, plus `results_v6_essentiels.zip`.
4. For the CFA, run `phq_invariance_cfa_v2.ipynb` as a Kaggle **R** notebook, with Internet on and the same private KNHANES dataset attached. It downloads NHANES and NHIS itself and reads KNHANES 2022 and 2024, in about 5–40 min.

The random seed is 2026. Package versions are written to `run_info.json`.

## Licence

MIT (see `LICENSE`). If you use this code, please cite it (see `CITATION.cff`).
