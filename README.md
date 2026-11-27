# Polynomial-Regression-Machine-Learning

# Appliances Energy Prediction using Polynomial Regression

## Project Overview

This project focuses on predicting household appliance energy consumption using machine learning regression techniques.

The main objective is to explore how environmental conditions, temperature, humidity, wind speed, and time-related features influence appliance energy consumption.

The project implements Multiple Linear Regression as a baseline model and Polynomial Regression to capture potential nonlinear relationships between input features and energy consumption.

## Dataset

**Dataset:** Appliances Energy Prediction

**Source:** [UCI Machine Learning Repository](https://archive.ics.uci.edu/dataset/374/appliances+energy+prediction)

The dataset contains approximately 19,735 observations collected over around 4.5 months at 10-minute intervals.

**Target Variable:**
- `Appliances` – Energy consumption of household appliances (Wh).

**Features include:**
- Indoor temperature and humidity
- Outdoor temperature and humidity
- Wind speed
- Dew point temperature
- Lighting energy consumption
- Time-based features

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## Project Workflow

1. Dataset loading and exploration
2. Data cleaning and preprocessing
3. Exploratory Data Analysis (EDA)
4. Feature engineering
5. Feature selection
6. Train-test splitting
7. Multiple Linear Regression
8. Polynomial Regression
9. Model evaluation and comparison
10. Hyperparameter tuning
11. Residual analysis
12. Model saving using Joblib

## Machine Learning Models

### 1. Multiple Linear Regression
Used as a baseline model to understand the relationship between input features and appliance energy consumption.

### 2. Polynomial Regression
Used to capture nonlinear relationships by generating polynomial combinations of the input features.

Ridge Regression is also used for regularization to help control model complexity and reduce overfitting.

## Model Evaluation Metrics

The models are evaluated using:

- MAE (Mean Absolute Error)
- MSE (Mean Squared Error)
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)

## Repository Structure

```text
appliances-energy-prediction/
│
├── notebooks/
│   └── appliances_energy_prediction.ipynb
│
├── data/
│   └── README.md
│
├── models/
│
├── README.md
├── requirements.txt
└── .gitignore
```

## How to Run

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Install the required libraries:

```bash
pip install -r requirements.txt
```

3. Download the dataset from the UCI Machine Learning Repository.

4. Open the notebook using Jupyter Notebook or Google Colab.

5. Update the dataset path if necessary and run the notebook cells.

## Learning Objectives

Through this project, I aim to strengthen my understanding of:

- Regression algorithms
- Polynomial feature engineering
- Feature scaling
- Model evaluation
- Regularization using Ridge Regression
- Hyperparameter tuning
- Overfitting and underfitting
- Practical machine learning workflows

## Project Status

In Progress 🚧

This project is part of my hands-on journey in Machine Learning, focusing on understanding and implementing regression algorithms.

## Author

Machine Learning Projects | Learning by Building
