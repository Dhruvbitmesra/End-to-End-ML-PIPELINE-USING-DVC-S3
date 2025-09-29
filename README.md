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
