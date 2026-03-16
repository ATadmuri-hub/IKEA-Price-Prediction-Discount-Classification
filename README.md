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

## Selected Results

### Products by Category
![Products by category](figures/01_products_by_category.png)

### Predicted vs Actual Price (XGBoost)
![Predicted vs Actual price on log-log scale](figures/02_predicted_vs_actual_xgboost.png)

### Test RMSE by Regression Model
![Test RMSE comparison across four regression models](figures/03_test_rmse_comparison.png)

### Elastic Net Coefficient Paths
![Elastic Net regularization paths showing top predictor coefficients](figures/04_elastic_net_coefficient_paths.png)

### ROC Curve (Random Forest Classifier)
![ROC curve for the best discount classifier](figures/05_roc_curve_rf_classifier.png)

### Discount Probability by Category
![Share of discounted products by furniture category](figures/06_discount_probability_by_category.png)

## Project Structure

```
.
├── Statistics & DS II — IKEA Price Prediction and Discount Classification.qmd  # Main analysis
├── First Assignment/
│   └── ikea_data.csv                # IKEA product dataset
├── A5_enet_paths.png                # Elastic Net regularization paths plot
├── figures/                         # Key result figures for README
├── style_updated.css                # Custom HTML styling
└── README.md
```

## License

Academic project — UC3M, 2026.
