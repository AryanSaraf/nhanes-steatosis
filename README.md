# NHANES Hepatic Steatosis Screening

## Introduction

Hepatic steatosis, commonly referred to as fatty liver, is characterized by excessive fat accumulation in the liver and is closely associated with metabolic risk factors such as obesity, insulin resistance, and dyslipidemia.

This project investigates whether **data-driven metabolic phenotyping provides additional predictive or interpretive value for hepatic steatosis screening** using routinely available demographic, anthropometric, clinical, and metabolic variables. In particular, the study examines whether phenotype-informed modeling improves predictive performance and whether the identified metabolic phenotypes reveal differences in model behavior that may not be apparent from aggregate evaluation.

The study uses the **National Health and Nutrition Examination Survey (NHANES) 2017–March 2020 pre-pandemic dataset**. Metabolic phenotypes are identified using unsupervised K-means clustering, while hepatic steatosis screening performance is evaluated using logistic regression, global XGBoost, and separately trained phenotype-specific XGBoost models.

## Contents

- [Project Structure](#project-structure)
- [Datasets](#datasets)
- [Analysis Workflow](#analysis-workflow)
- [Findings and Conclusion](#findings-and-conclusion)
- [Reproducibility](#reproducibility)

## Project Structure

```text
nhanes-steatosis/
├── data/
│   ├── raw/
│   │   └── 2017-2020/       # Original NHANES XPT files
│   ├── processed/           # Prepared and phenotype-labeled datasets
│   └── models/              # Fitted pipelines and selected parameters
├── notebooks/               # Analysis notebooks
├── src/                     # Downloading and processing scripts
├── results/                 # Tuning results and model predictions
├── requirements.txt         # Python dependencies
└── README.md
```

## Datasets

The analysis uses the **NHANES 2017–March 2020 pre-pandemic dataset**, a nationally conducted health survey containing demographic information, physical examinations, laboratory measurements, and health questionnaires.

NHANES stores these measurements in separate SAS transport (`.xpt`) files. The following eight datasets were selected for this study and merged using the participant identifier `SEQN`.

| File | Dataset | Variables used |
|---|---|---|
| `P_DEMO.xpt` | Demographics | Age, sex, race/ethnicity, participant ID (`SEQN`), and survey information |
| `P_BMX.xpt` | Body Measures | BMI and waist circumference |
| `P_BPXO.xpt` | Blood Pressure | Systolic and diastolic blood pressure |
| `P_LUX.xpt` | Liver Ultrasound Transient Elastography | Controlled Attenuation Parameter (CAP) |
| `P_HDL.xpt` | HDL Cholesterol | HDL cholesterol |
| `P_TRIGLY.xpt` | Triglycerides | Triglyceride levels |
| `P_GLU.xpt` | Plasma Fasting Glucose | Fasting glucose |
| `P_DIQ.xpt` | Diabetes Questionnaire | Diabetes status and history |

### Outcome definition

Hepatic steatosis is assessed using the **Controlled Attenuation Parameter (CAP)**, a noninvasive measurement obtained during liver transient elastography.

CAP estimates liver fat accumulation by measuring the attenuation of ultrasound signals as they pass through liver tissue. Higher CAP values generally indicate greater hepatic fat accumulation.

For this study, hepatic steatosis is defined using a CAP threshold of **248 decibels per meter (dB/m)**:

- **CAP ≥ 248 dB/m:** Hepatic steatosis present (`1`)
- **CAP < 248 dB/m:** Hepatic steatosis absent (`0`)

This threshold provides a binary outcome for predictive modeling. CAP is a surrogate measure rather than a histological diagnosis of hepatic steatosis.

### Predictor selection

The study uses routinely available demographic, anthropometric, clinical, and metabolic measurements.

Eleven predictors are used for supervised classification: age, sex, race/ethnicity, BMI, waist circumference, systolic and diastolic blood pressure, HDL cholesterol, triglycerides, fasting glucose, and diabetes status.

Seven metabolic variables are used specifically for clustering: BMI, waist circumference, systolic and diastolic blood pressure, HDL cholesterol, triglycerides, and fasting glucose.

CAP and hepatic steatosis status are excluded from the clustering variables and predictive features to prevent direct outcome leakage.

## Analysis Workflow

The analysis is organized into four sequential Jupyter notebooks, each representing a distinct stage of the study.

### 1. Data Preparation (`01-data-preparation.ipynb`)

**Purpose:** Construct the final analysis cohort from the original NHANES datasets.

1. Load the eight selected NHANES XPT files and rename the required variables.
2. Calculate mean systolic and diastolic blood pressure from available measurements.
3. Merge the component datasets using the participant identifier `SEQN`.
4. Restrict the cohort to adults aged 18 years or older with complete liver elastography examinations and available CAP measurements.
5. Recode categorical variables and examine missing values and predictor completeness.
6. Restrict the analysis to participants with fasting-subsample eligibility and complete required predictor records.
7. Define hepatic steatosis using the CAP threshold of 248 dB/m and save the final analysis cohort.

The final cohort contains **3,270 participants**. The analysis uses complete cases and does not incorporate NHANES survey weights into model fitting or evaluation.

**Output:** `data/processed/analysis_cohort.csv`

### 2. Metabolic Phenotyping (`02-metabolic-phenotyping.ipynb`)

**Purpose:** Identify metabolic phenotypes using unsupervised clustering of metabolic measurements.

1. Divide the analysis cohort into stratified training (80%) and held-out test (20%) sets.
2. Standardize the seven metabolic variables using the training cohort only.
3. Evaluate candidate numbers of clusters using the elbow method and silhouette analysis.
4. Fit a two-cluster K-means model using the standardized training data.
5. Characterize the identified clusters using their metabolic profiles and assign descriptive lower- and higher-metabolic-risk labels.
6. Apply the training-fitted scaler and clustering model to the held-out test cohort without refitting.
7. Visualize the identified phenotypes using static 2D and interactive 3D principal component analysis (PCA).

PCA reduces the seven-dimensional metabolic measurements into two or three components for visualization. It is not used to determine cluster membership.

The two phenotypes represent relative differences in metabolic risk within the study cohort rather than clinically validated diagnostic categories.

**Outputs:**

- `data/processed/train_clustered.csv`
- `data/processed/test_clustered.csv`

### 3. Model Development (`03-model-development.ipynb`)

**Purpose:** Develop global and phenotype-specific predictive approaches using the training cohort.

1. Load the phenotype-labeled training cohort and validate the required variables.
2. Prepare the same 11 predictors for all predictive models, excluding CAP, hepatic steatosis status, and phenotype membership from the predictor set.
3. Train logistic regression on the full training cohort as an interpretable benchmark.
4. Tune global XGBoost using randomized hyperparameter search with 100 configurations and five-fold stratified cross-validation, selecting the configuration with the highest mean validation AUROC.
5. Retain the selected global XGBoost pipeline fitted on the full training cohort.
6. Train separate XGBoost models within the lower- and higher-metabolic-risk phenotypes using the selected global hyperparameters.
7. Save and validate the four fitted pipelines, selected hyperparameters, and cross-validation results.

The four fitted pipelines represent three prediction strategies: logistic regression, global XGBoost, and phenotype-specific XGBoost. The latter combines predictions from two separately trained subgroup models.

All preprocessing and model fitting use training data only.

**Outputs:**

- `data/models/logistic_regression.joblib`
- `data/models/xgb_global.joblib`
- `data/models/xgb_lower_risk.joblib`
- `data/models/xgb_higher_risk.joblib`
- `data/models/xgb_best_parameters.json`
- `results/xgb_tuning_results.csv`

### 4. Evaluation and Interpretation (`04-evaluation-interpretation.ipynb`)

**Purpose:** Compare predictive performance and investigate phenotype-associated classification errors using the held-out test cohort.

The evaluation uses the previously fitted models without additional model fitting or hyperparameter tuning.

1. **Overall predictive performance:** Compare the three prediction strategies using AUROC, class-specific average precision (AP), ROC and precision-recall curves, bootstrap confidence intervals, and paired AUROC comparisons.
2. **Phenotype-stratified predictive performance:** Evaluate discrimination, class-specific AP, and threshold-dependent classification performance separately within the lower- and higher-metabolic-risk phenotypes.
3. **Phenotype-associated classification errors:** Examine confusion matrices, false-negative rates, and false-positive rates under global XGBoost. Quantify between-phenotype differences using confidence intervals and Fisher's exact tests, and conduct an exploratory sensitivity analysis across classification thresholds of 0.10–0.90.
4. **Investigating classification error patterns:** Examine predicted probability distributions, overall and phenotype-stratified calibration curves, and Brier scores.
5. **Model interpretation:** Use SHAP (SHapley Additive exPlanations) to examine influential predictors in global XGBoost and compare predictor contribution magnitudes across metabolic phenotypes.
6. **Conclusion:** Summarize the principal findings, limitations, and implications for phenotype-stratified screening evaluation.

A common classification threshold of `0.50` is used for the primary threshold-dependent comparisons. This threshold was not clinically optimized.

**Output:** `results/model_predictions.csv`

## Findings and Conclusion

The held-out test cohort contains **654 participants**, including 357 in the lower metabolic-risk phenotype and 297 in the higher metabolic-risk phenotype.

The phenotypes exhibit substantially different hepatic steatosis prevalences: **35.0%** in the lower-risk group and **84.5%** in the higher-risk group.

### Predictive performance

All three predictive approaches demonstrate similar overall discrimination, with AUROC values ranging from `0.857` to `0.862`.

Phenotype-specific XGBoost does not demonstrate a statistically supported improvement in overall AUROC compared with global XGBoost (difference: `-0.003`; 95% CI: `-0.010` to `0.004`).

### Phenotype-associated classification errors

Under the same global XGBoost model and a common classification threshold of `0.50`, the two phenotypes exhibit substantially different classification error profiles.

A **false negative** occurs when a participant with steatosis is incorrectly classified as not having steatosis. A **false positive** occurs when a participant without steatosis is incorrectly classified as having steatosis.

| Metric | Lower metabolic-risk | Higher metabolic-risk |
|---|---:|---:|
| Participants | 357 | 297 |
| Steatosis prevalence | 35.0% | 84.5% |
| False-negative rate | 38.4% | 2.4% |
| False-positive rate | 22.4% | 87.0% |

The between-phenotype differences in false-negative and false-positive rates are statistically supported.

An exploratory threshold sensitivity analysis indicates that the direction of these differences persists across the examined classification thresholds of 0.10–0.90.

These findings should be interpreted alongside the contrasting outcome prevalences and the use of common classification thresholds.

### Conclusion

The principal finding is that **metabolic phenotyping identifies populations with substantially different hepatic steatosis classification error profiles under the same global predictive model**, even when separately trained phenotype-specific models do not improve overall discrimination.

These findings highlight the importance of phenotype-stratified evaluation in revealing classification error patterns that may not be apparent from aggregate performance metrics alone.

The results are exploratory and do not establish that metabolic clustering improves clinical screening outcomes or provides incremental value over conventional metabolic risk stratification.

Furthermore, the analysis uses a complete-case cohort without incorporating NHANES survey weights, limiting the generalizability of the findings to the broader U.S. population.

Independent validation and further investigation of subgroup-specific screening strategies are needed before clinical implications can be established.

## Reproducibility

Ensure that the required NHANES 2017–March 2020 XPT files are available in `data/raw/2017-2020/`.

Install the required Python dependencies:

```bash
pip install -r requirements.txt
```

Run the four notebooks sequentially, beginning with data preparation and continuing through evaluation and interpretation.

The notebooks use relative paths and are intended to be executed from the `notebooks/` directory.

The training/test split is performed before phenotype discovery. The held-out test cohort is excluded from preprocessing fitting, clustering, hyperparameter selection, and predictive model training, and is used only for final evaluation.
