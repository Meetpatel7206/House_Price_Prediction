# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview
This project predicts house prices using Machine Learning algorithms. It uses the California Housing Dataset to analyze different factors affecting house prices and compare the performance of two regression models.

## 🎯 Project Objectives
- Understand and analyze the housing dataset.
- Perform Exploratory Data Analysis (EDA).
- Train Machine Learning regression models.
- Compare model performance.
- Predict house prices using input features.

## 📊 Dataset
**Dataset:** California Housing Dataset

**Source:** Scikit-learn

The dataset contains 20,640 records and 8 input features.

### Features
- MedInc – Median Income
- HouseAge – Median House Age
- AveRooms – Average Rooms
- AveBedrms – Average Bedrooms
- Population – Population
- AveOccup – Average Occupancy
- Latitude – Latitude
- Longitude – Longitude

**Target:** MedHouseVal (Median House Value)

## 🛠️ Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## ⚙️ Project Workflow
1. Import Libraries
2. Dataset Loading
3. Data Understanding
4. Data Cleaning
5. Exploratory Data Analysis (EDA)
6. Feature Selection
7. Train-Test Split
8. Linear Regression Model
9. Random Forest Model
10. Model Evaluation & Comparison
11. Feature Importance
12. New House Price Prediction

## 🤖 Machine Learning Models

Two regression algorithms were implemented:

1. Linear Regression
2. Random Forest Regressor

## 📈 Model Performance

| Evaluation Metric | Linear Regression | Random Forest |
|---|---:|---:|
| MAE | 0.5332 | 0.3275 |
| MSE | 0.5559 | 0.2554 |
| RMSE | 0.7456 | 0.5053 |
| R² Score | 57.58% | 80.51% |

**Result:** Random Forest performed better than Linear Regression on the test dataset.

## 🔍 Feature Importance

The Random Forest model identified the following important features:

- MedInc – 52.49%
- AveOccup – 13.84%
- Latitude – 8.89%
- Longitude – 8.86%

Median Income was the most important feature in the trained model.

## 🏡 House Price Prediction Example

Sample input:

- Median Income: 5.0
- House Age: 30
- Average Rooms: 6
- Average Bedrooms: 1
- Population: 1000
- Average Occupancy: 3
- Latitude: 34.05
- Longitude: -118.25

**Predicted House Price: $224,023**

*Note: This is an illustrative model prediction, not an actual property valuation.*

## 🚀 How to Run the Project

1. Clone this repository.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries if needed.
4. Run all notebook cells.
5. View the model evaluation and prediction results.

## 📚 Learning Outcomes
- Learned data preprocessing and EDA.
- Implemented regression algorithms.
- Evaluated Machine Learning models.
- Compared model performance using evaluation metrics.
- Understood feature importance and prediction.

## 👨‍💻 Author
**Meet Patel**

B.Tech – Information Technology

## 📌 Disclaimer
This project is developed for educational and learning purposes. Predictions are based on the California Housing Dataset and should not be considered actual real-estate valuations.
