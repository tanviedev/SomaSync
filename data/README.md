# Data

PRO-ACT patient-level data is not included in this repository (licensing). To rebuild it:

1. Request the PRO-ACT download and extract the `F_PROACT_*.csv` files into `data/proact_data/`.
2. Run `PROACT_EDA_and_final_dataset.ipynb` from this `data/` folder. The last cell is self-contained and generates the datasets.

Requires pandas, numpy, matplotlib, seaborn, scipy and scikit-learn (checked with pandas 3).

| Output in `data/proact_final/` | Rows | Contents |
|---|---|---|
| `final_dataset_as_used.csv` | 9,368 | The matrix built by `notebooks/treatment_effect_analysis.ipynb`, using the July 2026 PRO-ACT download |
| `final_dataset_clean.csv` | 3,806 | Riluzole users, features from days -30 to 90, outcome from visits after day 90 |

In the clean file, drop both `target_*` columns and `subject_id` from the features. `target_responder` means slow progression (> -0.2 points/month on ALSFRS Q1-Q9) while on riluzole, not a proven drug response.

Committed outputs are aggregate only; patient-level tables and plots were removed.
