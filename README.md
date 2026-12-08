# Customer Churn Prediction

A machine-learning project for predicting whether a telecom customer is likely to cancel their service. It includes model training and evaluation in a Jupyter notebook, an interactive Streamlit dashboard, and a FastAPI REST API.

## Features

- Compares Logistic Regression, Random Forest, and Gradient Boosting models
- Saves the best-performing model and preprocessing artifacts with `joblib`
- Provides churn probability, prediction, and retention suggestions in a Streamlit interface
- Exposes predictions through a FastAPI `/predict` endpoint
- Uses the IBM Telco Customer Churn dataset

## Project Structure

```text
WA_Fn-UseC_-Telco-Customer-Churn.csv  # Source dataset
churn_prediction.ipynb                 # Data exploration, training, and evaluation
churn_model.pkl                        # Trained Random Forest model
scaler.pkl                             # Numeric feature scaler
model_columns.pkl                      # Encoded model feature order
app.py                                 # Streamlit dashboard
main.py                                # FastAPI application
README.md
```

## Requirements

- Python 3.12
- `pandas`
- `numpy`
- `matplotlib`
- `seaborn`
- `scikit-learn`
- `joblib`
- `jupyter`
- `streamlit`
- `fastapi`
- `uvicorn`

The project also contains a local `.venv` environment. Recreate dependencies in a new environment if needed:

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install pandas numpy matplotlib seaborn scikit-learn joblib jupyter streamlit fastapi uvicorn
```

Run all commands from the project root, because the application loads model files using relative paths.

## Run the Streamlit Dashboard

```powershell
streamlit run app.py
```

Open the local URL shown in the terminal, enter customer details, and select **Predict Churn Risk**.

The dashboard returns:

- The churn prediction (`Yes` or `No`)
- The estimated probability of churn
- A chart of the top model feature importances
- A basic retention recommendation

## Run the FastAPI Service

```powershell
uvicorn main:app --reload
```

Interactive API documentation is available at:

- Swagger UI: http://127.0.0.1:8000/docs
- ReDoc: http://127.0.0.1:8000/redoc

Health check:

```powershell
curl http://127.0.0.1:8000/
```

Example prediction request:

```powershell
curl.exe -X POST "http://127.0.0.1:8000/predict" `
  -H "Content-Type: application/json" `
  -d '{\"gender\":\"Female\",\"SeniorCitizen\":0,\"Partner\":\"Yes\",\"Dependents\":\"No\",\"tenure\":12,\"PhoneService\":\"Yes\",\"MultipleLines\":\"No\",\"InternetService\":\"Fiber optic\",\"OnlineSecurity\":\"No\",\"OnlineBackup\":\"Yes\",\"DeviceProtection\":\"No\",\"TechSupport\":\"No\",\"StreamingTV\":\"Yes\",\"StreamingMovies\":\"No\",\"Contract\":\"Month-to-month\",\"PaperlessBilling\":\"Yes\",\"PaymentMethod\":\"Electronic check\",\"MonthlyCharges\":70.35,\"TotalCharges\":840.2}'
```

Example response:

```json
{
  "churn_prediction": "Yes",
  "churn_probability": 0.6234
}
```

The exact probability may vary if the model artifacts are retrained.

## Train or Update the Model

Start Jupyter:

```powershell
jupyter notebook
```

Open `churn_prediction.ipynb` and run the cells. The notebook:

1. Loads and cleans `WA_Fn-UseC_-Telco-Customer-Churn.csv`
2. Encodes categorical features and scales numeric features
3. Trains and compares multiple classifiers
4. Selects Random Forest as the saved best model
5. Writes `churn_model.pkl`, `scaler.pkl`, and `model_columns.pkl`

## Model Inputs

The dashboard and API accept the following customer attributes:

- Gender
- Senior citizen status
- Partner and dependent status
- Tenure in months
- Phone and multiple-line services
- Internet, security, backup, protection, support, TV, and movie services
- Contract type
- Paperless billing
- Payment method
- Monthly and total charges
