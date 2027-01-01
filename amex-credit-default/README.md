# Credit Default Risk Model: American Express Data

Predicts whether a credit card customer will default, then turns the prediction into an approve / decline decision.

**Status:** the pipeline runs from start to finish on a small synthetic sample. It has not been run on the real Amex data
(about 50 GB) yet, so there are no real scores. Numbers in the notebook come from random data and only show that the
code works.

## Run it
- **Quick test (about 1 minute):** `pip install -r requirements.txt`, then open `notebooks/amex_credit_default.ipynb` and Run All. It uses the synthetic sample.
- **Real run:** follow `data/README.md` to run it on Kaggle.

## How it works
Raw statements > noise removal > 897 features per customer (DuckDB SQL) > 5-fold CV > one holdout test > real-world PD > cost-based threshold > SHAP reasons

## What's inside
| Path | Contents |
|---|---|
| `notebooks/amex_credit_default.ipynb` | The whole project |
| `data/sample/` | Synthetic data for testing |
| `data/README.md` | How to get the real data |

## Credit
The feature design (latest value plus mean, std, min and max), noise removal and validation layout follow
[abhinavsinghrana297-lab/amex-default-training](https://github.com/abhinavsinghrana297-lab/amex-default-training).
The code here was written separately. The SQL feature step, probability correction, profit threshold and SHAP reasons are additions.
