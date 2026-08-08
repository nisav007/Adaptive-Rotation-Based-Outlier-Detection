

# Adaptive Rotation-Based Outlier Detection


<img width="506" height="718" alt="Screenshot 2026-08-08 232141" src="https://github.com/user-attachments/assets/8d864ed8-71e4-43b7-873e-f620d9d78b80" />

An adaptive outlier detection approach for high-dimensional multivariate data that reduces the computational cost of Rotation-Based Outlier Detection (ROD) using **Isolation Forest and SHAP-based feature selection**.

## Overview

Outlier detection becomes computationally challenging as the number of features increases. Traditional approaches may struggle with high-dimensional data, while Rotation-Based Outlier Detection (ROD) analyzes data through multiple 3D feature subspaces.

ROD detects anomalous **data points (rows)** by analyzing the geometric relationships between multiple features. For each 3D subspace, data points are transformed using Rodrigues rotation, and the resulting geometric structure is used to calculate an outlier score.

This project introduces an **Adaptive ROD** approach that uses SHAP-based feature importance to select a subset of influential features before generating 3D subspaces. This reduces the number of points and feature combinations that need to undergo the computationally expensive rotation procedure.

## Methodology

```text
High-Dimensional Dataset
          │
          ▼
    Data Preprocessing
          │
          ▼
    Isolation Forest
          │
          ▼
   SHAP Feature Importance
          │
          ▼
     Select Top-k Features
          │
          ▼
   Generate 3D Subspaces
          │
          ▼
    Geometric Median
          │
          ▼
   Rodrigues Rotation
      (Two Rotations)
          │
          ▼
 Parallelepiped Construction
          │
          ▼
    Volume Calculation
          │
          ▼
   Outlier Score
          │
          ▼
    Score Aggregation
          │
          ▼
     MAD Normalization
          │
          ▼
     Outlier Ranking
