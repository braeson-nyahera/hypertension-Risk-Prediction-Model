# Hypertension Risk Model

This project builds a machine learning model to predict hypertension (high blood pressure) risk based on systolic and diastolic measurements.

## What's Inside

- **hypertension.ipynb** - The main Jupyter notebook where the model is trained and tested. This is where all the code and analysis happens.
- **Hypertension-risk-model-main.csv** - The dataset containing blood pressure measurements and related health data used to train the model.

## How to Use

1. Open `hypertension.ipynb` in Jupyter Notebook to see the analysis and model training.
2. The notebook loads data from the CSV file and builds a predictive model.
3. Follow along with the code cells to understand how the model works.

## What This Does

The model learns patterns from blood pressure data to help predict whether someone is at risk of having hypertension. It uses both systolic (top number) and diastolic (bottom number) blood pressure readings as input.

## API Deployment

The trained model has been deployed as a REST API using FastAPI and Docker. You can check out the deployment code and learn how it was built here:

📦 [Hypertension Risk Prediction API](https://github.com/braeson-nyahera/hypertension-risk-prediction-api)

This API allows you to make predictions by sending blood pressure data to the model through HTTP requests.
