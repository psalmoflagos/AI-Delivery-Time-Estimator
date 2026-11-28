# AI-Based Delivery Time Estimator

## Project Overview
The AI-Based Delivery Time Estimator is a machine-learning application designed to predict the estimated time required to complete a food delivery.

The application uses a trained Random Forest Regression model to estimate delivery duration based on several factors.

## Features
- Delivery distance input.
- Weather condition selection.
- Traffic level selection.
- Time of day selection.
- Vehicle type selection.
- Food preparation time input.
- Courier experience input.
- Machine-learning-based delivery time prediction.

## Technologies Used
- Python
- Google Colab
- Pandas
- NumPy
- Scikit-learn
- Random Forest Regressor
- Joblib
- Streamlit

## Dataset
The project uses the Food Delivery Time Prediction dataset from Kaggle.

Dataset size: 1,000 records and 9 columns.

The dataset is simulated and is used for educational and demonstration purposes.

## Machine Learning
The project uses a Random Forest Regressor with a preprocessing pipeline.

The model is evaluated using:
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R²)

## Project Structure
- app.py – Streamlit application.
- delivery_time_model.pkl – Saved machine learning pipeline.
- requirements.txt – Project dependencies.

## How to Run Locally

1. Clone the repository.
2. Create and activate a Python virtual environment.
3. Install dependencies:

   `pip install -r requirements.txt`

4. Run the application:

   `streamlit run app.py`

## Limitations
The dataset is simulated and does not represent live delivery operations. Predictions are estimates, not guaranteed delivery times.

## Author
Samuel Ogundipe

Computer Science  
Babcock University