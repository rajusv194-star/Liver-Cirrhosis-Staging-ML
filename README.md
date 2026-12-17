# Performance Analysis of Machine Learning Models for Liver Cirrhosis Staging with Hyperparameter Tuning

**Research project including S V Raja**  
Ramaiah Institute of Technology

## Overview

This study analyzes three ensemble machine-learning models—**Random Forest, XGBoost, and LightGBM**—for predicting liver cirrhosis stages using clinical and biochemical features.

The paper describes data imputation, feature engineering, correlation-based feature selection, hyperparameter tuning, stratified train-test splits, and model evaluation.

## Research Paper

Read the full paper: [`Research-Paper.pdf`](Research-Paper.pdf)

## Methodology

1. Use a publicly available clinical dataset.
2. Impute missing numerical values using mean substitution and categorical values using mode substitution.
3. Remove irrelevant and duplicate entries and encode categorical variables.
4. Derive a Bilirubin–Albumin (B/A) ratio feature.
5. Apply correlation-based feature filtering and feature scaling.
6. Train Random Forest, XGBoost, and LightGBM.
7. Tune hyperparameters using grid search and randomized search.
8. Evaluate with stratified splits, cross-validation, accuracy, precision, recall, F1-score, and confusion matrices.

## Workflow

![Research workflow](docs/architecture.png)

This diagram summarizes the methodology described in the paper; it is not a diagram of a verified software implementation.

## Reported Results

The paper reports the following accuracy values (see the accuracy comparison figure and discussion on page 4):

| Model | Reported accuracy |
|---|---:|
| Random Forest | 95.62% |
| XGBoost | 96.56% |
| LightGBM | 96.44% |

The paper identifies XGBoost as the highest-accuracy model in this comparison. These are results reported by the research paper, not independently reproduced in this repository.

## Feature Importance

The paper's feature-importance discussion on page 3 identifies Hepatomegaly, Edema, and Prothrombin time among the most influential features. Other discussed features include Platelet count, Albumin, Ascites, Spiders, Status, Age, and Bilirubin.

## Result Figures

Reference page images from the paper are available in [`docs/results/`](docs/results/). They are page captures containing the paper's figures and discussion, not independently generated outputs.

## Repository Structure

```text
Liver-Cirrhosis-Staging-ML/
├── README.md
├── Research-Paper.pdf
├── requirements.txt
├── .gitignore
├── docs/
│   ├── architecture.png
│   └── results/
├── src/
└── notebooks/
```

## Implementation Status

This repository currently contains the research paper and documentation assets. The executable source code and original environment specification have not been supplied yet. Add the actual preprocessing, training, tuning, and evaluation scripts before describing this repository as a runnable implementation.

## Setup

A tested installation command cannot be provided until the original source code and package versions are available. Add verified dependencies to `requirements.txt` and document tested commands here.

## Contributors

- Gagan G Saralaya
- Thanmai A
- Subash N
- S V Raja

## Citation

Use the included research paper as the source. Add the final conference/journal venue, DOI, and publication details when confirmed.

## License

No license is included. Choose one only after confirming publication rights for the code and associated materials.
