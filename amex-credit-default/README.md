# Credit Default Risk Model: American Express Data

Predicts whether a credit card customer will default, then turns the prediction into an approve / decline decision.

**Status:** code complete and tested on synthetic data. **Real results: not run yet.** Fill in the table below from `outputs/results.json`.

| Model | 5-fold CV | Holdout |
|---|---|---|
| Logistic regression | _to fill_ | |
| XGBoost | _to fill_ | |
| LightGBM (final) | _to fill_ | _to fill_ |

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
