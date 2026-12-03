# Stock Risk Prediction

An end-to-end machine learning project for identifying inventory stock-out risk and supporting early-warning decisions.

## Project overview

The notebook examines inventory data, engineers operational features, audits target leakage, compares eight classification algorithms across three feature scenarios, tunes and calibrates final models, selects decision thresholds using business costs, and generates a Streamlit application and model artifacts.

## Problem statement

Inventory teams need to identify items at risk of stock-out early enough to take action. This project evaluates whether operational and demand-related attributes can support stock-out risk prediction, and explicitly distinguishes early-warning features from features that reveal the existing reorder rule.

## Dataset

- File: `data/stock_risk_prediction_dataset.xlsx`
- Target: `stock_status`
- Raw numerical features: `current_stock`, `avg_daily_demand`, `lead_time_days`, `reorder_point`, `sales_last_30_days`, `stock_turnover_ratio`, `forecast_error`
- Categorical features: `season`, `item_category`, `supplier_reliability`
- Dataset supplied with the project. No external source is asserted.

## Dataset visualization

![Stock-status distribution](assets/stock_status_distribution.png)

## Methodology

1. Data loading, quality checks and exploratory analysis.
2. Feature engineering, including days of cover, lead-time demand, stock shortfall and forecast-related features.
3. Leakage audit and three feature scenarios:
   - S1: strict scenario without current stock level.
   - S2: early-warning scenario without reorder point.
   - S3: full scenario including reorder point.
4. Compare eight algorithms: Logistic Regression, Decision Tree, Random Forest, Gradient Boosting, HistGradient Boosting, SVM (RBF), KNN and Gaussian Naive Bayes.
5. Tune final candidates, calibrate probabilities and select an operating threshold.
6. Evaluate hold-out performance and convert risk scores into business-oriented actions.
7. Save model artifacts and generate a Streamlit application.

## Model comparison

The notebook's scenario comparison reports the following test PR-AUC values for Logistic Regression:

| Feature scenario | Test PR-AUC | Test ROC-AUC |
|---|---:|---:|
| S1 Strict (no stock level) | 0.093 | 0.510 |
| S2 Early warning (no reorder point) | 0.788 | 0.965 |
| S3 Full (with reorder point) | 0.997 | 1.000 |

The full scenario includes reorder point, which directly participates in the stock-status rule. Its near-perfect result should therefore be interpreted as a status-rule reconstruction, not as evidence of equally strong advance warning.

## Final early-warning model

The notebook's final recommendation selects calibrated Logistic Regression using early-warning features (without reorder point). Its final summary reports:
- Hold-out ROC-AUC: 0.963
- Hold-out PR-AUC: 0.786
- Recall: 82%
- Precision: 52%
- Estimated cost reduction versus doing nothing: 67%, under the notebook's stated cost assumptions.

The notebook uses a 5:1 assumed cost ratio for missed stock-outs versus false alarms. Business assumptions such as service level and review period should be adapted to a real inventory operation.

## Repository structure

```text
stock-risk-prediction/
├── assets/
├── data/
│   └── stock_risk_prediction_dataset.xlsx
├── notebooks/
│   └── stock_risk_prediction.ipynb
├── .gitignore
├── LICENSE
├── README.md
└── requirements.txt
```

## Setup

Python 3.10 or newer is recommended.

```bash
git clone https://github.com/<your-username>/stock-risk-prediction.git
cd stock-risk-prediction

python -m venv .venv
# Windows:
.venv\Scripts\activate
# macOS/Linux:
source .venv/bin/activate

pip install -r requirements.txt
jupyter notebook
```

Open `notebooks/stock_risk_prediction.ipynb` and run all cells. The notebook reads `data/stock_risk_prediction_dataset.xlsx` by default. You can override the location using the `STOCK_DATA` environment variable.

## Deployment

The notebook generates model files under `models/`, evaluation outputs under `outputs/`, and a Streamlit `app.py`. After running the notebook:

```bash
streamlit run app.py
```

Run this command from the directory containing the generated application. The generated app requires the model files created by the notebook.

## Limitations and future work

- The dataset is a snapshot; it does not provide item-level time history.
- The strict scenario performs close to no-skill, indicating limited signal without stock-level information.
- The full scenario contains a direct rule-related feature and should not be used to claim prospective warning performance.
- Future work should use longitudinal inventory data and a forward-looking stock-out target such as stock-out within the next lead-time window.

## Author

**Rakshith**  
Data Science & Machine Learning  
[GitHub](https://github.com/)

## Application Preview

### Home Page
![Application Home Page](assets/app_home.png)

### Stock Risk Prediction
![Risk Prediction](assets/risk_prediction.png)

### Batch Analysis
![Batch Analysis](assets/batch_analysis.png)
