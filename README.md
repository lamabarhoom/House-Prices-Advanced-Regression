# House Prices: Advanced Regression Techniques - Preprocessing Pipeline

This repository contains a fully optimized, end-to-end data cleaning, Exploratory Data Analysis (EDA), and Feature Engineering pipeline for the Kaggle House Prices competition. The project is designed as a standalone notebook that automates data acquisition and engineering via API integration without hardcoding raw datasets.

## 🚀 Key Features Implemented

* **Dynamic Data Retrieval:** Automated data download and cross-environment isolation using the `kagglehub` API token structure (ensuring a One-Click Run environment).
* **Memory Optimization:** Advanced data-type downcasting (e.g., converting strings to categorical types, downsizing integers/floats) to dramatically reduce memory footprint during execution.
* **Robust Data Cleaning:** Strategic handling of missing values (imputation based on structural domain logic) and removal of extreme statistical outliers.
* **Exploratory Data Analysis (EDA):** Interactive visualizations including correlation heatmaps, neighborhood-based geographical price distribution bar charts, and feature relationship scatter plots.
* **Feature Engineering:** * Combined built areas to construct a comprehensive `TotalSF` metric.
  * Aggregated full and half baths into a consolidated `Total_Bathrooms` feature.
  * Applied Log1p transformation (`SalePrice_Log`) to normalize right-skewed target variables.

---

## 📁 Repository Structure

```text
├── Lama E. A. Barhoom - 2320221055- Ass1.ipynb   # Main Google Colab Notebook (Contains the entire pipeline)
└── README.md                                     # Project documentation
