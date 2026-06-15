# Multiple Regression Crop Yield Prediction

## Project Overview

This project predicts crop yield using Multiple Linear Regression.

The model uses multiple input features such as year, rainfall, pesticide usage, average temperature, area, and crop type to predict crop yield.

This project was built as a beginner-to-intermediate Machine Learning portfolio project to understand Multiple Regression practically.

---

## Problem Statement

Crop yield depends on several factors such as rainfall, temperature, pesticide usage, crop type, location, and year.

The goal of this project is to build a Multiple Linear Regression model that predicts crop yield based on these multiple agricultural and environmental features.

---

## Dataset Columns

| Column Name | Description |
|---|---|
| area | Country or region name |
| year | Year of observation |
| average_rain_fall_mm_per_year | Average rainfall in millimeters per year |
| pesticides_tonnes | Pesticide usage in tonnes |
| avg_temp | Average temperature |
| item | Crop name |
| value_hg_ha | Crop yield value in hg/ha |

Target column:

value_hg_ha

---

## Technologies Used

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Joblib
- Git and GitHub

---

## Machine Learning Workflow

1. Imported required libraries
2. Loaded the crop yield dataset
3. Explored the dataset
4. Checked missing values
5. Selected input features and target variable
6. Converted categorical columns using one-hot encoding
7. Split the dataset into training and testing data
8. Scaled the features using StandardScaler
9. Trained a Multiple Linear Regression model
10. Predicted crop yield
11. Evaluated the model using R2 Score, MAE, and RMSE
12. Visualized Actual vs Predicted values
13. Analyzed residual errors
14. Saved the trained model

---

## Model Used

Linear Regression was used.

Although the Scikit-learn class name is LinearRegression, this project is Multiple Linear Regression because more than one input feature is used.

Input features:

- year
- average rainfall
- pesticide usage
- average temperature
- area
- crop type

Target:

- value_hg_ha

---

## Model Performance

The Multiple Linear Regression model achieved an R2 Score of approximately 0.74.

This means the model explains around 74 percent of the variation in crop yield.

---

## Visualizations

This project includes:

- Actual vs Predicted Crop Yield plot
- Perfect Prediction Line
- Model Trend Line
- Residual Plot

---

## Key Observations

- The model captures the general trend between agricultural features and crop yield.
- The Actual vs Predicted graph shows a positive relationship.
- The model slightly underpredicts high crop yield values.
- The residual plot shows some pattern, which means the relationship may not be fully linear.
- Multiple Linear Regression works well as a baseline model for this project.

---

## Project Structure

CropYieldPrediction/
│
├── Multiple_Regression_Crop_Yield_Prediction.ipynb
├── df_yield_merged.csv
├── README.md
├── requirements.txt
└── models/
    ├── multiple_regression_crop_yield_model.pkl
    ├── scaler.pkl
    └── feature_columns.pkl

---

## How to Run This Project

1. Clone the repository.

git clone YOUR_REPOSITORY_LINK

2. Move into the project folder.

cd CropYieldPrediction

3. Install required libraries.

pip install -r requirements.txt

4. Open Jupyter Notebook.

jupyter notebook

5. Run the notebook from top to bottom.

---

## Future Improvements

- Add soil nutrient features
- Add fertilizer usage data
- Add season-wise crop information
- Improve outlier handling
- Try polynomial regression for non-linear patterns
- Deploy the model using Streamlit or Flask

---

## Resume Point

Built a Multiple Linear Regression based Crop Yield Prediction system using Python, Pandas, Scikit-learn, and Jupyter Notebook. The model predicts crop yield using rainfall, pesticide usage, temperature, year, region, and crop type, achieving an R2 score of 0.74.
