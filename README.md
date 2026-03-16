# IKEA Price Prediction and Discount Classification

**End-to-End ML Workflow — Statistics & Data Science II**

Abdullah Tadmuri | Master in Computational Social Science | UC3M | 2025–2026

## Overview

This project develops a complete machine-learning workflow to analyze IKEA product data with two objectives:

1. **Regression:** Predict product prices from physical dimensions, category, and product attributes
2. **Classification:** Predict whether a product is discounted based on observable characteristics

The two tasks are treated separately to avoid information leakage and preserve clear interpretation.

## Key Methods

- **Exploratory Data Analysis:** Price distributions, category structure, size–price correlations
- **Feature Engineering:** Log-transformation, text-derived features, high-cardinality categorical handling
- **Regression Models:** Linear Regression, Elastic Net, Random Forest, XGBoost
- **Classification Models:** Logistic Regression, Elastic Net, Random Forest, XGBoost
- **Evaluation:** Cross-validation, RMSE, MAE, ROC-AUC, calibration

## Dataset

3,694 IKEA products with 13 variables including price, physical dimensions (width, height, depth), product category, designer, online availability, and short text descriptions.

## How to Run

1. Ensure `First Assignment /ikea_data.csv` is in place
2. Open `Statistics & DS II — IKEA Price Prediction and Discount Classification.qmd` in RStudio
3. Click **Render** (or `quarto render`)

## Required R Packages

tidyverse, tidymodels, glmnet, ranger, xgboost, patchwork, ggrepel, scales, ragg

## Project Structure

```
.
├── Statistics & DS II — IKEA Price Prediction and Discount Classification.qmd  # Main analysis
├── First Assignment/
│   └── ikea_data.csv                # IKEA product dataset
├── A5_enet_paths.png                # Elastic Net regularization paths plot
├── style_updated.css                # Custom HTML styling
└── README.md
```

## License

Academic project — UC3M, 2026.
