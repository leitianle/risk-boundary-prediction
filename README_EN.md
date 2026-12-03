# Risk Boundary Lab

<p align="center">
  <a href="README.md">简体中文</a> | <a href="README_EN.md">English</a>
</p>

<p align="center">
  <img alt="Python 3.11+" src="https://img.shields.io/badge/Python-3.11%2B-3776AB?logo=python&logoColor=white">
  <img alt="scikit-learn" src="https://img.shields.io/badge/scikit--learn-1.7%2B-F7931E?logo=scikitlearn&logoColor=white">
  <img alt="Jupyter Notebook" src="https://img.shields.io/badge/Jupyter-Notebook-F37626?logo=jupyter&logoColor=white">
  <img alt="Binary Classification" src="https://img.shields.io/badge/Task-Binary%20Classification-2F6690">
  <img alt="LaTeX Report" src="https://img.shields.io/badge/Report-LaTeX-008080?logo=latex&logoColor=white">
</p>

**Binary classification of high-risk events with logistic regression and SVM(A Machine Learning Homework!)**

This repository contains a complete course project on binary classification. It covers data auditing, missing-value handling, feature scaling, controlled preprocessing experiments, model comparison, hyperparameter search, and error analysis. The main goal is not to optimize a single leaderboard score, but to document why each experimental decision was made and to keep the results reproducible.

## Project Scope

- Audit the training, validation, and private-test datasets
- Build a majority-class baseline and a minimal logistic-regression baseline
- Compare three preprocessing conditions: A, B, and C
- Compare logistic regression, linear SVM, and RBF SVM
- Search the RBF SVM parameters `C` and `gamma` with three random seeds
- Analyze high-confidence errors, low-confidence samples, and model disagreements
- Produce 3,000 positive-class probabilities for the private test set

## Dataset

| Dataset | Samples | Labels |
|---|---:|---|
| `train.csv` | 7,000 | Yes |
| `validation.csv` | 2,000 | Yes |
| `private_test.csv` | 3,000 | No |

The target variable `label` is 1 for high risk and 0 for low risk. `sample_id` is used only for sample identification and is excluded from model training.

The data is simulated for coursework and does not correspond to real individuals or organizations.

## Experiment Pipeline

1. Inspect missing values, duplicate records, class balance, skewness, outliers, and feature correlations.
2. Impute missing values with medians learned from the training data to avoid validation leakage.
3. Build a majority-class baseline and an unscaled logistic-regression baseline.
4. Compare three preprocessing conditions:
   - A: median imputation without scaling
   - B: median imputation with `StandardScaler`
   - C: median imputation, `log1p` on right-skewed features, and `StandardScaler`
5. Compare logistic regression, linear SVM, and RBF SVM under condition B.
6. Fix `gamma="scale"` and search `C` for the RBF SVM.
7. Fix the selected `C` and search `gamma`.
8. Select the final model using validation ROC-AUC, log loss, stability, and model complexity.
9. Analyze 12 representative errors and model-disagreement samples.
10. Merge the training and validation sets, retrain the final model, and predict the private test set.

## Key Results

The final model is a standardized logistic regression:

```text
Missing values: median imputation
Feature scaling: StandardScaler
Model: LogisticRegression
C: 1.0
Classification threshold: 0.5
```

| Metric | Validation result |
|---|---:|
| ROC-AUC | 0.6754 |
| Log loss | 0.6269 |
| Balanced accuracy | 0.6033 |
| Accuracy | 0.6495 |
| F1 | 0.4595 |

The best RBF SVM candidate used `C=0.1` and `gamma=0.01`, with a three-seed mean ROC-AUC of 0.6735. After tuning, the RBF SVM remained slightly below logistic regression, so the simpler and more interpretable logistic-regression model was selected.

## Repository Structure

```text
作业说明/
├── README.md
├── README_EN.md
├── 任务说明.md
├── 字段说明.md
├── train.csv
├── validation.csv
├── private_test.csv
├── sample_submission.csv
├── experiment_log_template.csv
└── 实验报告_LaTeX/
    ├── 实验报告.tex
    ├── 实验报告.pdf
    ├── experiment.ipynb
    ├── experiment_log.csv
    ├── predictions.csv
    ├── error_analysis.csv
    └── figures/
```

`实验报告_LaTeX/.texbuild/` contains intermediate LaTeX build files and should not be committed.

## Main Outputs

- `实验报告_LaTeX/experiment.ipynb`: full experiment code, outputs, and figures
- `实验报告_LaTeX/experiment_log.csv`: 30 experiment records
- `实验报告_LaTeX/predictions.csv`: 3,000 private-test probabilities
- `实验报告_LaTeX/error_analysis.csv`: 12 representative error samples
- `实验报告_LaTeX/实验报告.pdf`: experiment report
- `实验报告_LaTeX/实验报告.tex`: editable LaTeX source

## Environment

Main dependencies:

```text
Python 3.11+
numpy
pandas
scikit-learn
matplotlib
jupyter
```

Start the notebook:

```bash
jupyter notebook 实验报告_LaTeX/experiment.ipynb
```

Compile the LaTeX report:

```bash
cd 实验报告_LaTeX
xelatex -interaction=nonstopmode 实验报告.tex
xelatex -interaction=nonstopmode 实验报告.tex
```

The report uses `ctexart` and requires a XeLaTeX environment with Chinese font support.

## Notes

The main purpose of this project is to make the comparison process explainable and reproducible. Small differences on a single validation split should not be interpreted as proof that one model is superior. The report includes ROC-AUC, log loss, balanced accuracy, accuracy, and F1, together with their limitations.

AI tool usage is disclosed in the appendix of the report. All reported numbers come from actual notebook executions.

## GitHub Topics

Recommended repository topics:

```text
machine-learning
binary-classification
scikit-learn
logistic-regression
support-vector-machine
model-evaluation
jupyter-notebook
latex
```
