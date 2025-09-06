# Weather Forecasting Project

## 🎯 Project Goal

Forecast weather variables such as temperature, precipitation, and humidity based on historical data. This project covers the entire ML pipeline, from data collection to deploying a model for predicting new records or future days.

## 🧭 Scope

* **Input:** Time-series CSV with a date column and weather variables
* **Output:** Model(s) for predicting the target variable (e.g., temperature)
* **Evaluation:** MAE, RMSE, and comparison with a baseline (persistence model)
* **Workflow:** Notebooks for exploration, modular scripts for feature generation, training, and prediction

## 📁 Project Structure

```
weather_forecasting_project/
├── README.md                  # Project documentation
├── requirements.txt           # List of required Python packages
├── .gitignore                 # Files and directories to ignore in git
├── config.yaml                # Configuration file for paths and parameters
├── data/
│   ├── raw/                   # Raw CSV data (do not commit)
│   └── processed/             # Processed data ready for modeling
├── notebooks/
│   ├── 01_data_exploration.ipynb
│   ├── 02_feature_engineering.ipynb
│   └── 03_modeling_experiments.ipynb
├── src/
│   ├── __init__.py
│   ├── data/
│   │   ├── load_data.py
│   │   └── preprocess.py
│   ├── features/
│   │   └── build_features.py
│   ├── models/
│   │   ├── train.py
│   │   └── predict.py
│   └── utils/
│       └── evaluation.py
├── models/                    # Saved models (gitignored)
├── docs/                      # Documentation and results
└── tests/                     # Unit tests (optional)
```

## 🔧 Installation

1. Create a virtual environment:

```bash
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate
```

2. Install required packages:

```bash
pip install -r requirements.txt
```

## 🚀 Quick Start

1. Place raw CSV file in `data/raw/weather.csv`
2. Run the data exploration notebook `01_data_exploration.ipynb` to clean and process data.
3. Train the model:

```bash
python src/models/train.py
```

4. Prepare a features CSV and make predictions:

```bash
python src/models/predict.py --features data/processed/features_for_predict.csv
```

## 📈 Modeling Suggestions

* **Baseline:** Persistence (tomorrow = today)
* **Classical Models:** RandomForest, XGBoost using lag and rolling features
* **Time Series Models:** ARIMA, SARIMA, Prophet
* **Deep Learning:** LSTM or Transformer for sequential data

## 🔬 Evaluation

* Metrics: MAE, RMSE for regression
* For classification tasks (e.g., precipitation yes/no): precision, recall, F1
* Use TimeSeriesSplit for cross-validation instead of KFold

## ✅ Operational Notes

* Always sort data chronologically
* Use pipelines and config files for reproducibility
* Version models and parameters (MLflow or DVC optional)
* Store documentation and result figures in `docs/`

---

This README provides a complete overview of the Weather Forecasting Project and guides new developers on setting up, running, and extending the project.
