# Chronic Kidney Disease (CKD) Prediction

Exploratory data analysis and machine learning classification notebook (`CKD.ipynb`) for predicting Chronic Kidney Disease from clinical and laboratory indicators.

## Overview

`CKD.ipynb` loads the Chronic Kidney Disease dataset (`400` patient records, `25` features including blood pressure, specific gravity, albumin, sugar, blood urea, serum creatinine, haemoglobin, hypertension, diabetes mellitus, and more), performs data preprocessing and visualization, and evaluates multiple classification models on a train/test split (`test_size=0.45`, `StandardScaler`).

## Models Evaluated

- **Logistic Regression** (`1.00` test accuracy)
- **Random Forest Classifier** (`1.00` test accuracy)
- **Decision Tree Classifier** (`0.99` test accuracy)
- **AdaBoost Classifier** (`0.99` test accuracy)
- **Support Vector Classifier (SVC, RBF kernel)** (`0.99` test accuracy)
- **K-Nearest Neighbors (KNN)** (`0.98`–`0.99` test accuracy)

## Tech Stack

- Python
- Jupyter Notebook / Google Colab
- `pandas`, `numpy`
- `matplotlib`, `seaborn`, `plotly`
- `scikit-learn`

## Usage

1. Open `CKD.ipynb` in Jupyter Notebook or Google Colab.
2. Provide the `kidney_disease.csv` dataset path (the notebook originally mounts Google Drive at `/content/drive/My Drive/kidney_disease.csv`).
3. Run all cells sequentially to reproduce preprocessing, visualizations, confusion matrices, and classification reports.

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.
