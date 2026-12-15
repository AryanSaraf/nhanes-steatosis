# Notebook 03 → 04 handover

## What changed

`03-model-development.ipynb` now trains one global XGBoost model on the full training cohort and two separate XGBoost models on the lower- and higher-metabolic-risk training groups. Logistic regression is retained as a benchmark.

All three XGBoost models use the same 11 predictor columns. The global XGBoost search evaluated 100 configurations using five-fold stratified cross-validation. Both subgroup models reuse the global model's selected hyperparameters, and each fits its own preprocessing pipeline and trees on its own training rows.

We kept the search at 100 configurations because expanding it from 40 to 100 raised the best mean cross-validation AUROC from 0.840581 to 0.841149, an increase of about 0.0006. For this revision, the priority is to compare global and phenotype-specific training under the same model settings.

## Inputs and saved models

Notebook 02 provides `data/processed/train_clustered.csv` and `data/processed/test_clustered.csv`. The test phenotype labels in `test_clustered.csv` were assigned using the scaler and K-means model fitted on the training cohort.

Run Notebook 03 from `notebooks/` to generate these four fitted pipelines under `data/models/`:

| File | Training data |
|---|---|
| `logistic_regression.joblib` | Full training cohort (2,616 participants) |
| `xgb_global.joblib` | Full training cohort (2,616 participants) |
| `xgb_lower_risk.joblib` | `Lower metabolic-risk` group (1,463 participants) |
| `xgb_higher_risk.joblib` | `Higher metabolic-risk` group (1,153 participants) |

Notebook 03's final validation reloaded all four pipelines and confirmed that the three XGBoost models use the same selected hyperparameters.

## What to update in Notebook 04

1. Load `test_clustered.csv` and the four fitted pipelines. Use the same 11 predictor columns as Notebook 03.
2. Generate predicted probabilities for the full test cohort using both the global XGBoost model and the logistic regression benchmark.
3. Use `metabolic_phenotype` to route each participant to the matching lower- or higher-risk model. Combine the two groups' predicted probabilities into one phenotype-specific prediction column, aligned by `SEQN`.
4. Check that all 654 test participants have exactly one predicted probability from each of the three approaches: logistic regression, global XGBoost, and phenotype-specific XGBoost.
5. Evaluate all three approaches on the same test participants, overall and within each phenotype. The primary comparison is global XGBoost versus phenotype-specific XGBoost, with logistic regression reported as a benchmark. Within each phenotype, use predictions from the same participants for all three approaches.

The primary comparison is **one global XGBoost model versus the combined phenotype-specific strategy**. Each subgroup model contributes predictions for its assigned participants.