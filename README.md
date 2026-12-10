# AutoML — Hyperparameter Optimization and Automated Model Selection

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-AutoML-blue)
![Optimization](https://img.shields.io/badge/Optimization-Hyperparameters-success)
![CIMAT](https://img.shields.io/badge/Institution-CIMAT-darkblue)

## Overview

This project presents a theoretical and experimental study of Automated Machine Learning (AutoML), focusing on hyperparameter optimization, automated model selection, and predictive performance.

Developed as a final project for the Data Science course of the Master's degree in Statistical Computing at CIMAT, the study investigates the trade-off between predictive accuracy, computational efficiency, and automation.

## Objectives

- Formulate model selection and hyperparameter tuning as optimization problems.
- Analyze classical and modern hyperparameter search strategies.
- Compare automated machine learning frameworks.
- Evaluate predictive performance and computational cost.
- Identify the strengths and limitations of automated modeling approaches.

## Dataset

The experimental study uses a breast cancer classification dataset to distinguish between benign and malignant tumors based on numerical features.

The project focuses on binary classification and emphasizes the importance of correctly identifying malignant cases.

## Methodology

### Hyperparameter Optimization

Four optimization strategies were experimentally compared:

- Grid Search
- Random Search
- Bayesian Optimization
- Genetic Algorithms

The theoretical study also covers Successive Halving, Hyperband, and Reinforcement Learning approaches.

### Machine Learning Models

Six candidate classification models were evaluated:

- Logistic Regression
- Support Vector Machines (SVM)
- K-Nearest Neighbors (KNN)
- Random Forest
- Gradient Boosting
- Multilayer Perceptron (MLP)

### Automated Machine Learning

The study evaluates six AutoML tools or framework-inspired approaches:

| Method | Main Approach |
|---|---|
| Auto-WEKA | Combined algorithm selection and hyperparameter optimization |
| Hyperopt-Sklearn | Sequential model-based optimization |
| Auto-sklearn | Bayesian optimization, meta-learning and ensemble learning |
| Auto-Net | Automated neural network optimization |
| TPOT | Genetic programming and pipeline optimization |
| Automatic Statistician | Automated statistical model selection inspired by Gaussian processes |

## Experimental Design

- Stratified cross-validation for initial model comparison.
- Approximately 50 configuration evaluations per model and search strategy.
- Comparison of six classification algorithms across four optimization strategies.
- ROC-AUC as the primary predictive performance criterion.
- Additional evaluation using accuracy, precision, recall, F1-score, and execution time.

## Experimental Results

### Hyperparameter Optimization

Selected results from the experimental comparison:

| Model | Strategy | Accuracy | F1-score | ROC-AUC | Time (s) |
|---|---|---:|---:|---:|---:|
| MLP | Grid Search | 0.991 | 0.993 | 1.000 | 103.27 |
| Logistic Regression | Grid Search | 0.983 | 0.986 | 0.999 | 0.39 |
| SVM | Grid Search | 0.983 | 0.986 | 0.999 | 1.44 |
| KNN | Grid Search | 0.947 | 0.959 | 0.996 | 0.18 |

Both Grid Search and Random Search achieved the highest reported predictive performance with the MLP model.

### AutoML Comparison

| Method | Accuracy | Precision | Recall | F1-score | ROC-AUC | Time (s) |
|---|---:|---:|---:|---:|---:|---:|
| Auto-WEKA | 0.9650 | 0.9660 | 0.9650 | 0.9650 | 0.9860 | 256.37 |
| Hyperopt-Sklearn | 0.9770 | 0.9720 | 0.9910 | 0.9810 | 0.9980 | 54.59 |
| Auto-sklearn | 0.9825 | 0.9861 | 0.9861 | 0.9861 | 0.9937 | 12.12 |
| Auto-Net | 0.9560 | 0.9110 | 0.9760 | 0.9430 | 0.9880 | 81.57 |
| TPOT | 0.9649 | 0.9857 | 0.9583 | 0.9718 | 0.9924 | 652.48 |
| Automatic Statistician | 0.9825 | 0.9861 | 0.9861 | 0.9861 | 0.9954 | 5.65 |

Results are reproduced from the original project report and should be interpreted within the corresponding experimental protocols.

## Key Findings

- MLP achieved the highest reported predictive performance, reaching 99.1% accuracy and a ROC-AUC of 1.000.
- Logistic Regression and SVM provided competitive performance at substantially lower computational cost.
- Hyperopt-Sklearn achieved the highest reported ROC-AUC among the AutoML approaches.
- The Automatic Statistician-inspired approach achieved a favorable balance between predictive performance and execution time.
- AutoML reduces manual experimentation but does not replace methodological supervision and critical evaluation.

## Repository Structure

    automl-hyperparameter-optimization/
    ├── notebooks/
    │   ├── Auto-sklearn.ipynb
    │   ├── automl_proyecto.ipynb
    │   ├── AutoStat.ipynb
    │   ├── Tpot.ipynb
    │   └── RandomSearch.ipynb
    ├── docs/
    │   ├── AutoML_presentacion.pptx
    │   ├── Presentacion.pdf
    │   ├── Reporte.pdf
    │   └── references.bib
    └── README.md

## Documentation

- [Scientific Report](./docs/Reporte.pdf)
- [Project Presentation](./docs/Presentacion.pdf)
- [PowerPoint Presentation](./docs/AutoML_presentacion.pptx)
- [Bibliographic References](./docs/references.bib)
- [Experimental Notebooks](./notebooks)

## Technologies

- Python
- Jupyter Notebook
- Scikit-learn
- AutoML frameworks
- Statistical learning
- Mathematical optimization

## Authors

- **Clifford Jeffrey Millien**
- **Alexis Zhaid Carrillo García**

Master's Degree in Statistical Computing  
Center for Research in Mathematics (CIMAT)  
Monterrey, Mexico

---

*Final academic project — Data Science.*
