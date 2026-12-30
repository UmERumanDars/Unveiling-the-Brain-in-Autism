
# Unveiling the Brain in Autism

### Replication, Harmonisation Analysis, and Sex-Stratified Evaluation with Classical and Deep Learning Models

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat&logo=pytorch&logoColor=white)
![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat&logo=scikitlearn&logoColor=white)
![Dataset](https://img.shields.io/badge/Dataset-ABIDE%20II-blue)
![Research](https://img.shields.io/badge/Research-Neuroimaging-purple)
![Manuscript](https://img.shields.io/badge/Manuscript-Submitted-success)

**Institution:** FAST National University of Computer and Emerging Sciences, Karachi, Pakistan  
**Research Period:** August 2025 – May 2026  
**Project Type:** Undergraduate Final Year Research Project  
**Manuscript Status:** Submitted to ICIT 2027

[**Original Research Repository and Source Code**](https://github.com/ayeshasaeed11062003/Unveiling-the-Brain-in-Autism)

---

## Project Overview

Autism Spectrum Disorder (ASD) is a complex neurodevelopmental condition characterised by differences in social communication, behaviour and cognitive functioning. Advances in neuroimaging and machine learning provide opportunities to investigate functional brain connectivity patterns associated with ASD.

This research investigates the classification of ASD using resting-state functional magnetic resonance imaging (rs-fMRI) data from the Autism Brain Imaging Data Exchange II (ABIDE II).

The study replicates and extends existing machine learning approaches by examining acquisition-site variability, harmonisation techniques, model generalisation and sex-specific differences in classification performance.

A central focus of this research is understanding how data characteristics and evaluation methodologies influence the reliability of machine learning models in neuroimaging.

---

## Research Objectives

- Replicate existing machine learning approaches for ASD classification using functional brain connectivity.
- Investigate the influence of acquisition-site variability on classification performance.
- Compare linear residualisation and ComBat harmonisation techniques.
- Assess model generalisation across unseen acquisition sites.
- Investigate sex-specific differences in model performance.
- Examine model interpretability through SHAP analysis.
- Develop a reproducible and leakage-aware evaluation pipeline.

---

## Dataset

The study uses the Autism Brain Imaging Data Exchange II (ABIDE II), a multi-site neuroimaging dataset containing resting-state fMRI and associated phenotypic information.

| Attribute | Details |
|---|---|
| Dataset | ABIDE II |
| Participants | 871 |
| Acquisition Sites | 20 |
| Imaging Modality | Resting-state fMRI |
| Brain Parcellation | CC200 |
| Functional Connectivity Features | 19,900 per participant |
| Classification Task | ASD vs. Control |

---

## Research Methodology

### 1. Data Preprocessing

- Processing resting-state fMRI time-series data.
- Extracting region-level signals using the CC200 brain atlas.
- Preparing functional connectivity matrices and phenotypic information.

### 2. Feature Extraction

- Computing Pearson correlation coefficients between brain regions.
- Constructing functional connectivity matrices.
- Extracting 19,900 connectivity features per participant.

### 3. Harmonisation Analysis

Investigating acquisition-site variability and its influence on model performance through:

- Linear residualisation.
- ComBat harmonisation.
- Comparative evaluation of harmonisation strategies.

### 4. Model Development

Implementing and comparing classical machine learning and deep learning approaches for binary ASD classification.

### 5. Model Evaluation

- Stratified train-test evaluation.
- Leakage-aware leave-one-site-out (LOSO) validation.
- Comparative performance analysis.
- Sex-stratified evaluation.

### 6. Model Interpretability

Using SHAP to investigate feature contributions and explore the functional connectivity patterns associated with model predictions.

---

## Research Pipeline

```mermaid
flowchart TD
    A[ABIDE II rs-fMRI Data] --> B[Data Preprocessing]
    B --> C[Functional Connectivity Matrices]
    C --> D[Feature Extraction]
    D --> E[Harmonisation Analysis]
    E --> F[Machine Learning and Deep Learning]
    F --> G[Model Evaluation]
    G --> H[Cross-Site Generalisation]
    G --> I[Sex-Stratified Analysis]
    G --> J[SHAP Interpretability]
```

---

## Models Investigated

| Category | Models |
|---|---|
| Classical Machine Learning | Ridge Classifier |
| Classical Machine Learning | Support Vector Machine |
| Ensemble Learning | Random Forest |
| Ensemble Learning | XGBoost |
| Ensemble Learning | Stacked Ensembles |
| Deep Learning | Multilayer Perceptron (MLP) |

---

## Key Research Findings

### Acquisition-Site Variability

Functional connectivity data exhibited stronger clustering by acquisition site than by ASD diagnosis, highlighting the influence of site-related confounding on neuroimaging classification.

### Impact of Harmonisation

Replacing linear residualisation with ComBat harmonisation resulted in a decrease in observed classification accuracy from 60.6% to 52.0% in the random-split evaluations.

This finding highlights how preprocessing decisions can substantially influence reported model performance and the conclusions drawn from neuroimaging experiments.

### Cross-Site Generalisation

The Ridge Classifier achieved a mean accuracy of 52.9% under leave-one-site-out validation.

The results emphasise the importance of evaluating machine learning models on previously unseen acquisition sites to assess generalisation.

### Sex-Stratified Evaluation

The study identified differences in classification performance across male and female participants, motivating further investigation into population-specific model behaviour and evaluation.

### Model Interpretability

SHAP analysis provided insights into the functional connectivity features influencing classification decisions and supported the investigation of learned predictive patterns.

---

## Technologies and Tools

**Programming**

- Python

**Machine Learning and Deep Learning**

- Scikit-learn
- PyTorch
- XGBoost

**Data Processing and Analysis**

- NumPy
- Pandas

**Model Interpretability**

- SHAP

**Statistical Harmonisation**

- Linear Residualisation
- ComBat

---

## Research Areas

- Artificial Intelligence
- Machine Learning
- Computational Neuroscience
- Neuroimaging
- Functional Brain Connectivity
- Model Interpretability
- Domain Generalisation
- Distribution Shift
- Trustworthy AI

---

## Research Team

- Ayesha Saeed
- Ayesha Ehsaan
- **Um E Ruman Dars**

**Research Supervisor:** Ms. Sania Urooj

**Department of Artificial Intelligence**  
FAST National University of Computer and Emerging Sciences  
Karachi, Pakistan

---

## Manuscript

**Unveiling the Brain in Autism: Replication, Harmonisation Analysis, and Sex-Stratified Evaluation with Classical and Deep Learning Models**

Authors: Ayesha Saeed, Ayesha Ehsaan, Um E Ruman Dars, and Sania Urooj.

Submitted to the International Conference on IT and Industrial Technologies (ICIT 2027).

---

## Source Code and Reproducibility

This repository provides a research overview of our collaborative undergraduate final year project.

The original team repository contains the implementation, experimental pipelines, evaluation results, visualisations and reproduction instructions.

[**Access the Complete Team Repository**](https://github.com/ayeshasaeed11062003/Unveiling-the-Brain-in-Autism)

---

## Future Research Directions

- Improving model generalisation across independent neuroimaging datasets.
- Investigating domain adaptation and representation learning approaches.
- Exploring population-specific modelling and evaluation strategies.
- Developing robust and interpretable machine learning methods for neuroimaging.
- Investigating reliable evaluation frameworks for high-dimensional biomedical data.
