# Innomatics ML Course – Wine Dataset Assignment

This repository contains my machine learning assignment for the Innomatics ML course. I worked with the **wine.csv** dataset and used it to revise core ML concepts from my Semester 2 subject **DPEL**.

## Project Overview

The goal of this project was to:
- Perform **Exploratory Data Analysis (EDA)** on the wine dataset.
- Apply **data preprocessing** techniques.
- Train and compare multiple **classification models** on the same data.
- Refresh and strengthen my understanding of the end‑to‑end ML workflow.

## Dataset

- File: `wine.csv`  
- Contains features describing different wine samples and a target label (wine class/type).

## Data Preprocessing & EDA

Steps performed:

- **EDA**
  - Checked basic statistics (mean, median, distribution).
  - Looked at class balance and feature correlations.
  - Used visualizations (histograms, pairplots, correlation heatmap, etc.) to understand the data.

- **Data preprocessing**
  - Handled categorical features using **One-Hot Encoding**.
  - Applied **Standardisation** to numerical features so models like KNN and SVM train better.
  - Split the data into **train** and **test** sets.

## Models Trained

I trained and evaluated the following models:

1. **Logistic Regression**
2. **K-Nearest Neighbors (KNN)**
3. **Decision Tree**
4. **Random Forest**
5. **Support Vector Machine (SVM)**

Each model was trained on the processed dataset and evaluated on the test set using standard metrics (such as accuracy, confusion matrix, etc., depending on the notebook/code).

## Purpose

This assignment served as a **revision** for my Semester 2 subject **DPEL**, helping me connect theory with practice by:
- Repeating the full ML pipeline: EDA → preprocessing → model training → evaluation.
- Comparing different algorithms on the same dataset.
- Reinforcing Python-based ML workflow skills.
