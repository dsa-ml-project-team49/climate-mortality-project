# Climate-Sensitive Mortality Prediction

A group project by DSA 2.0 learners (Digital SkillUp Africa, Data Science and ML).

## The problem
Each row is a death record from Uganda, with the person's age, gender, zone (Rural or Peri-urban), date of death, weather measurements (temperature, precipitation) and location.
The goal is to predict `is_climate_sensitive` (1 = the death is climate-sensitive, 0 = not).

This is a **binary classification** problem. Predictions are made for the records in `Test.csv`, which has no target column.

## Important rules for this project
- **Do not use `location` as a raw feature.** Most test locations never appear in the training data. Use coarser groupings if needed.
- **Validate with a grouped split by location** (`GroupKFold`), not a random split. A random split gives scores that are too optimistic.
- Report more than accuracy: confusion matrix, precision, recall, F1 and ROC-AUC. About 65% of training rows are class 1, so "always predict 1" already gets about 65% accuracy.
- Use `random_state=42` so results can be reproduced and compared.

## Repository layout
| Folder | What goes there |
| --- | --- |
| `data/` | Only a README with the download link. **No data files.** |
| `notebooks/01_cleaning/` | Data cleaning notebooks |
| `notebooks/02_eda/` | Exploration and plots |
| `notebooks/03_features/` | Feature engineering |
| `notebooks/04_modelling/` | Model training and evaluation |
| `src/` | Shared `.py` code (cleaning functions, metrics) |
| `reports/` | Final write-up and figures |
| `submissions/` | Prediction files |

## Getting started
1. Read `CONTRIBUTING.md` (the workflow rules).
2. Download the data using the link in `data/README.md` and place the files in your local `data/` folder. They are ignored by Git on purpose.
3. Pick an Issue from the **Issues** tab, assign it to yourself, and create a branch.

## Team
Maintained by the group lead. Questions go in the group chat or in the Issue you are working on.
