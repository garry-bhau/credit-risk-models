# Lending Club credit risk: corrected results

A re-analysis of [allmeidaapedro/Lending-Club-Credit-Scoring](https://github.com/allmeidaapedro/Lending-Club-Credit-Scoring) that fixes five issues and recomputes the results. `lending_club_corrected.ipynb` already contains all results.

| | Original | Corrected |
|---|---|---|
| AUC | 0.703 | 0.644 |
| Default rate (test) | 6.7% | 13.7% |
| Profit per $100 lent | | $9.43, against $9.11 when approving everyone |

The policy earns more per dollar but slightly less in total ($45.3M against $46.2M). The two columns are not perfectly like for like, because the corrected version uses only finished 36-month loans.

**To run it:** download `clean_loan_data.parquet` from the original project's `input` folder and put it next to the notebook. It isn't included here because the original project has no licence.
