# 🚀 End-to-End ML Pipeline with DVC

[![Python](https://img.shields.io/badge/python-3.10-blue?logo=python&logoColor=white)](https://www.python.org/) 
[![DVC](https://img.shields.io/badge/DVC-v2.42.0-orange?logo=dvc&logoColor=white)](https://dvc.org/) 
[![dvclive](https://img.shields.io/badge/dvclive-v0.6.2-green?logo=python&logoColor=white)](https://dvc.org/doc/dvclive)

This repository demonstrates an **end-to-end machine learning pipeline** integrated with **DVC (Data Version Control)** for reproducibility, parameterization, and experiment tracking. It also uses **dvclive** for logging metrics and parameters in each experiment.

---

## 🔹 Project Structure

```
.
├── src/                    # Source code modules (data ingestion, feature engineering, model building)
├── data/                   # Raw and processed datasets (ignored by Git)
├── models/                 # Trained models (ignored by Git)
├── reports/                # Reports and metrics (ignored by Git)
├── params.yaml             # YAML file for pipeline parameters
├── dvc.yaml                # DVC pipeline configuration
├── dvclive/                # Directory created by dvclive to store experiment metrics
└── README.md
```

---

## 🔹 ML Pipeline Overview

```
Data Ingestion -> Feature Engineering -> Model Building -> Experiment Tracking
       |                 |                     |
       v                 v                     v
     Raw Data        Processed Features     Trained Model
```

- Each stage is tracked by **DVC** for reproducibility.
- Parameters are controlled through `params.yaml`.
- Experiments logged using **dvclive**.

---

## 🔹 Setup Instructions

### 1️⃣ GitHub Repo & Initial Commit
```bash
git init
git add .
git commit -m "Initial commit with source code"
git push
```

---

### 2️⃣ DVC Pipeline (Without Parameters)
```bash
dvc init
dvc repro
dvc dag       # visualize pipeline
git add .
git commit -m "DVC pipeline without params"
git push
```

---

### 3️⃣ DVC Pipeline with Parameters
Create `params.yaml`:

```yaml
data_ingestion:
  test_size: 0.2

feature_engineering:
  max_features: 50

model_building:
  learning_rate: 0.01
  n_estimators: 100
```

Load parameters in Python:

```python
import yaml

def load_params(params_path):
    # Load parameters from a YAML file
    with open(params_path, 'r') as file:
        return yaml.safe_load(file)

params = load_params('params.yaml')
test_size = params['data_ingestion']['test_size']
max_features = params['feature_engineering']['max_features']
model_params = params['model_building']
```

Run the pipeline:

```bash
dvc repro
git add .
git commit -m "DVC pipeline with params"
git push
```

---

### 4️⃣ Experiments with DVC & dvclive
Install `dvclive`:

```bash
pip install dvclive
```

Add experiment logging in `main.py`:

```python
from dvclive import Live
from sklearn.metrics import accuracy_score, precision_score, recall_score

with Live(save_dvc_exp=True) as live:
    live.log_metric("accuracy", accuracy_score(y_test, y_pred))
    live.log_metric("precision", precision_score(y_test, y_pred))
    live.log_metric("recall", recall_score(y_test, y_pred))
    live.log_params(params)
```

Run experiments:

```bash
dvc exp run
dvc exp show
```

Manage experiments:

```bash
dvc exp apply <exp-name>   # Apply previous experiment
dvc exp remove <exp-name>  # Remove experiment (optional)
```

Change parameters in `params.yaml` and re-run to create new experiments.

---

## 🔹 Benefits

- ✅ **Reproducible Pipelines**: All stages tracked with DVC.
- ✅ **Parameterization**: Easily tweak pipeline behavior via `params.yaml`.
- ✅ **Experiment Tracking**: Metrics & parameters logged with dvclive.
- ✅ **Clean Repository**: Data, models, and reports ignored by Git.

---

## 🔹 References

- [DVC Documentation](https://dvc.org/doc)
- [dvclive Documentation](https://dvc.org/doc/dvclive)
- [YAML](https://yaml.org/)
