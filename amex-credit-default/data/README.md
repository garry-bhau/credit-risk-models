# Data

## `sample/`: synthetic, included
3,000 train and 500 test customers that I generated with random numbers. It has the same 190 columns and file format as the Kaggle data.
**It contains no real Amex customers.** Use it only to check that the code runs. Never quote a score from it.

## Real data: get it from Kaggle
The real files are about 50 GB (train 16 GB, test 34 GB) and need your own Kaggle account, so they aren't included here.

**On Kaggle (recommended, no download)**
1. Open https://www.kaggle.com/competitions/amex-default-prediction and accept the rules (Late Submission or Rules tab).
2. Create a notebook, then File > Import Notebook and choose `amex_credit_default.ipynb`.
3. Add Input > Competitions > "American Express - Default Prediction".
4. In Settings, turn Internet ON and choose a GPU (only XGBoost uses it).
5. Save Version > Save & Run All.

**On your own computer**
Put `train_data.csv` and `train_labels.csv` in `data/raw/`. Allow about 20 GB of disk and 16 GB of RAM or more.

Don't upload the real data to GitHub: check the competition rules on sharing first.
