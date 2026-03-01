# Warfarin Dose Prediction using Machine Learning

This project predicts Warfarin dose sensitivity using pharmacogenomic and clinical features. 
The goal is to support personalized medicine by reducing adverse drug reactions.

## Models Used
- XGBoost (xgboost_model.joblib)
- Deep Learning Model (dl_model.h5)

## Dataset
Source: PharmGKB (Warfarin pharmacogenomics dataset)

## Files Included
- warfarin.ipynb → Main notebook (data preprocessing, training, evaluation)
- processed_data.csv → Cleaned dataset
- processed_data_scaled.csv → Scaled dataset
- xgboost_model.joblib → Trained XGBoost model
- dl_model.h5 → Trained deep learning model
- comparison.png → Model comparison results
- prediction_error.png → Prediction error analysis
- predictions_vs_actual.png → Actual vs predicted visualization

## How to Run

1. Install dependencies:
pip install -r requirements.txt


2. Open Jupyter Notebook:

jupyter notebook warfarin.ipynb


## Project Highlights
- Pharmacogenomic feature engineering (CYP2C9, VKORC1)
- Model comparison (XGBoost vs Deep Learning)
- Performance visualization
- Personalized medicine application