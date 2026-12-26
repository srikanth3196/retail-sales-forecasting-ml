
# Retail Sales Forecasting Using Machine Learning

## Project Overview

This project develops an end-to-end retail sales forecasting solution using Python, Machine Learning, and Time-Series Analysis.

The objective is to analyze historical retail transactions, identify sales patterns, forecast future revenue, and provide predictions through a Flask REST API.

The project uses the **Online Retail Dataset**, which contains transactions from a UK-based online retailer between December 2010 and December 2011.

The solution covers the complete machine learning workflow, from data ingestion and exploratory data analysis to model development, API deployment, automated testing, performance monitoring, and Docker containerization.

## Business Objectives

- Analyze historical retail sales and revenue trends.
- Understand sales patterns across different countries.
- Prepare daily and country-level time-series datasets.
- Compare multiple machine learning forecasting models.
- Forecast revenue for individual countries and all countries combined.
- Expose predictions through a Flask REST API.
- Monitor unusual prediction inputs and data patterns.
- Automate testing and deployment using Docker.

## Dataset

**Dataset:** Online Retail Dataset

**Source:** UCI Machine Learning Repository

The dataset contains the following fields:

| Column | Description |
|---|---|
| InvoiceNo | Transaction invoice number |
| StockCode | Product code |
| Description | Product description |
| Quantity | Number of products purchased |
| InvoiceDate | Transaction date and time |
| UnitPrice | Price per product |
| CustomerID | Customer identifier |
| Country | Customer's country |

Revenue is calculated as:

`Revenue = Quantity × UnitPrice`

Data preprocessing includes:
- Handling missing values.
- Identifying cancelled transactions and returns.
- Removing invalid transaction records according to the forecasting rules.
- Aggregating transaction revenue by day and country.
- Preparing time-series features for machine learning.

The original dataset is not included in this repository. Download it from the source and place it in `data/raw/`.

## Technologies Used

| Category | Technologies |
|---|---|
| Programming | Python |
| Data Processing | Pandas, NumPy |
| Visualization | Matplotlib |
| Machine Learning | Scikit-learn |
| Forecasting | Time-Series Feature Engineering |
| API Development | Flask, REST API |
| Testing | Pytest |
| Monitoring | Isolation Forest |
| Logging | Python Logging |
| Containerization | Docker, Docker Compose |
| Version Control | Git, GitHub |

## Machine Learning Models

The project compares three forecasting approaches:

1. **Seasonal Naive Model** – Baseline forecasting approach.
2. **Random Forest Regressor** – Ensemble learning model using engineered time-series features.
3. **HistGradientBoosting Regressor** – Gradient boosting model for predicting daily revenue.

Models are evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)

The best-performing model is selected based on validation results and compared against the baseline.

## Project Structure

```text
retail-sales-forecasting-ml/
│
├── app.py
├── config.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
├── run_tests.sh
├── README.md
├── .gitignore
│
├── data/
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── ingestion.py
│   ├── preprocessing.py
│   ├── features.py
│   ├── train.py
│   ├── models.py
│   ├── monitoring.py
│   └── logger.py
│
├── tests/
│   ├── test_api.py
│   ├── test_model.py
│   ├── test_logging.py
│   ├── test_ingestion.py
│   └── test_monitoring.py
│
└── outputs/
    ├── eda/
    └── models/
```

*The structure above describes the intended project organization; adjust filenames if your downloaded ZIP uses different paths.*

## Exploratory Data Analysis

Exploratory Data Analysis is performed to understand:

- Missing values and data quality.
- Daily revenue trends.
- Monthly revenue patterns.
- Revenue distribution across countries.
- Transaction activity over time.

Visualizations are generated to help identify trends, unusual observations, and potential forecasting patterns.

## Model Evaluation

The models are compared using a chronological train/test split to avoid data leakage from future observations.

The evaluation includes a visualization comparing the selected model with the seasonal-naive baseline.

## Flask REST API

The Flask application provides an interface for generating revenue forecasts.

The intended API functionality includes:

- Country-specific revenue predictions.
- Combined revenue predictions across all countries.
- Input validation.
- Model loading and prediction.
- Logging of API requests and errors.

Example endpoint:

```http
GET /predict?country=United Kingdom&date=2011-12-10
```

Health-check endpoint:

```http
GET /health
```

Check `app.py` for the actual supported routes and request parameters.

## Performance Monitoring

An Isolation Forest-based monitoring component is included to identify unusual observations and potential anomalies in incoming data.

Application logging is used to record relevant execution information, errors, and prediction activity.

## Unit Testing

Pytest is used to test the application components, including:

- API functionality.
- Model predictions.
- Data ingestion.
- Logging.
- Monitoring.

Run all tests using:

```bash
python -m pytest -q
```

A test runner script is also included where supported.

## Installation and Execution

### 1. Clone the repository

```bash
git clone https://github.com/YOUR-USERNAME/retail-sales-forecasting-ml.git

cd retail-sales-forecasting-ml
```

### 2. Create a virtual environment

```bash
python -m venv .venv
```

Activate it on Windows:

```powershell
.venv\Scripts\Activate.ps1
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Add the dataset

Place the downloaded Excel dataset in:

```text
data/raw/Online Retail.xlsx
```

### 5. Run data ingestion and preprocessing

Use the ingestion and preprocessing scripts provided in `src/`.

### 6. Train and compare models

```bash
python -m src.train
```

### 7. Run unit tests

```bash
python -m pytest -q
```

### 8. Start the Flask application

```bash
python app.py
```

### 9. Run using Docker

Build the image:

```bash
docker compose build
```

Start the application:

```bash
docker compose up
```

## Future Improvements

- Integrate additional retail transaction datasets.
- Improve forecasting accuracy using advanced time-series models.
- Add automated model retraining.
- Implement continuous performance monitoring.
- Deploy the API to a cloud platform.
- Develop an interactive sales forecasting dashboard.

