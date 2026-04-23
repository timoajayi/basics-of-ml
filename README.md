# Basics of Machine Learning Modeling

This repository contains a sequence of short notebooks that introduce and refresh core machine learning workflows step by step. Across the materials, you will review how to train models, choose evaluation metrics, scale features, define custom scorers, and tune hyperparameters.

## Learning Path

- [01 - Intro](01-intro.md): Introduction to basic machine learning concepts.
- [02 - ML modeling with scikit-learn](02-ML-model-sklearn.ipynb): Basic scikit-learn estimator workflow.
- [03 - Evaluation metrics for classification](03-evaluation-metrics-for-classification.ipynb): Common classification metrics and how to interpret them.
- [04 - Regression metrics](04-Regression-Metrics.ipynb): Common regression metrics and what they emphasize.
- [05 - Customized evaluation metric](05-customized-evaluation-metric.ipynb): How to build a custom scorer with `make_scorer`.
- [06 - Scaling example](06-scaling-example.ipynb): Why feature scaling matters for some models.
- [07 - Hyperparameter tuning](07-hyperparametertuning.ipynb): Cross-validation, `RandomizedSearchCV`, `GridSearchCV` and Optuna.
- [08 - Exercise (optional)](OPTIONAL-08-Exercise.md): Guided exercise that combines the earlier concepts.
- [08 - Exercise (solution)](OPTIONAL-08-Solution.ipynb): One possible worked solution to the optional exercise.

If you are interested in metrics for recommender systems, you can take a look into one of our meetups: [Introduction to recommender systems](https://github.com/neuefische/ds-meetups/tree/main/03_Recommender_Introduction).

## Mermaid Diagrams

This repository contains Mermaid diagrams. If you want them to render in VS Code, we recommend installing the `Markdown Preview Mermaid Support` extension:

- [Install in VS Code](vscode:extension/bierner.markdown-mermaid)
- [View on Marketplace](https://marketplace.visualstudio.com/items?itemName=bierner.markdown-mermaid)

## Environment

Please make sure you **use this repository as a template** and set up a new virtual environment. You can use the following commands:

### **`macOS`**

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

### **`Windows`**

For `PowerShell` CLI:

```PowerShell
pyenv local 3.11.3
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

For `Git-Bash` CLI:

```bash
pyenv local 3.11.3
python -m venv .venv
source .venv/Scripts/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
```

The [requirements.txt](requirements.txt) file contains all libraries and dependencies needed to execute the notebooks.

## Learning Objectives

By the end of this repository, you should be able to:

- Explain the standard scikit-learn workflow of splitting data, fitting a model, predicting and evaluating.
- Choose suitable evaluation metrics for classification and regression problems.
- Interpret common classification metrics such as precision, recall, F1 score, ROC-AUC and precision-recall curves.
- Interpret common regression metrics such as MAE, MSE, RMSE, R² and MAPE.
- Understand when feature scaling matters and apply `StandardScaler` correctly.
- Create a custom scorer with `make_scorer`.
- Use cross-validation and hyperparameter tuning tools such as `RandomizedSearchCV`, `GridSearchCV` and Optuna.
