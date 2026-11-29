# UQUAL benchmark package

This folder contains the reproducible ML evidence used in the UQUAL demo and pitch. It separates the three research model experiments from the app's transparent Behaviour Index.

## Headline benchmark

| Experiment | Model | Evaluation cohort | ROC-AUC | PR-AUC | Brier loss | What it proves |
|---|---|---:|---:|---:|---:|---|
| Synthetic India v2 | Constrained XGBoost + calibration | 3,132 held-out simulated profiles | 0.9181 | 0.5749 | 0.0805 | Performance on a chronological holdout from the simulator |
| Synthetic India v2 | Same frozen model | 2,953 fresh simulated profiles | 0.9227 | 0.6066 | 0.0775 | Reproducibility on a different seed from the same simulator |
| Berka robust v1 | Constrained LightGBM | 41 completed-loan test cases | 0.8772 | 0.2889 | 0.0739 | Small public loan-history research experiment |
| Give Me Some Credit | XGBoost | 22,500 borrower rows | 0.8714 | 0.4127 | 0.0485 | Separate tabular credit-history benchmark, not statement validation |

The Behaviour Index shown in the app is not an ML benchmark. It is a transparent weighted index:

| Factor | Weight |
|---|---:|
| Income consistency | 20% |
| Spending control | 20% |
| Savings capacity | 20% |
| Recurring obligations | 15% |
| Cash-flow stability | 25% |

## Synthetic India v2 training setup

- 20,000 generated borrower profiles and 11,083,461 generated transaction rows.
- 19,681 eligible borrower-level labels; transactions are not treated as independent training examples.
- Personas include salaried, merchant, pensioner, gig worker, student and freelancer.
- Target: three consecutive missed hypothetical EMI payments within the next six simulated months.
- Chronological, customer-disjoint partitions: 10,584 train, 2,949 validation, 3,016 calibration and 3,132 final test profiles.
- Selected model: XGBoost, 400 trees, maximum depth 5, learning rate 0.07, minimum child weight 5, monotonic constraints and a separate calibration step.
- Ten cash-flow inputs: external outflow ratio, mean/minimum/ending liquidity ratios, negative-balance share, low-liquidity share, deficit-month share, low-surplus-month share, inflow variation and obligations ratio.
- Selection metric: validation ROC-AUC. The decision threshold was selected by validation F2 and is not a lending policy.

## Included files

- `png/model_benchmark.png` — training/validation loss, benchmark bars, ROC curve and precision-recall curve.
- `png/calibration.png` — calibration evidence.
- `data/learning_curve.csv` — round-level train and validation loss.
- `data/independent_predictions.csv` — fresh-seed predictions and labels.
- `data/controlled_sweep.csv` — monotonic stress tests across income, expenses and reserves.
- `data/synthetic-india-v2-predictions.csv` — evaluation predictions.
- `reports/` — machine-readable metrics, model cards and provenance.
- `models/` — the three saved research model artifacts (`joblib`).

## Important interpretation boundary

These are research and demonstration benchmarks. The synthetic model has no real Indian repayment labels; the Berka and Give Me Some Credit experiments are separate public datasets and do not validate this app on Indian bank statements. Scores must not be presented as CIBIL scores, real default probabilities or automatic lending approvals. Real deployment requires consented statement-linked outcomes, prospective validation, fairness testing and a lender-owned policy.

## Reproduction

From the repository root:

```bash
PYTHONPATH=src .venv/bin/python scripts/report_scoring_model.py
PYTHONPATH=src .venv/bin/python scripts/evaluate_v2.py
```

The original source manifests and full training artifacts remain under the local `artifacts/` and `data/` directories; large raw datasets are intentionally excluded from Git.
