# personal-finance-insight-assistant
UPI expense analyzer with explainable anomaly detection, forecasting and a Streamlit dashboard
# Personal Finance Insight & Planning Assistant

A Python tool that turns a raw UPI/bank transaction CSV into categorized spending,
explained anomalies, behavioural insights, a next-month forecast and a goal-based
savings plan, shown in an interactive Streamlit dashboard.

Built as a CBCA223 (Data Analysis Using Python) mini project at Bennett University.

## Features
- **Cleaning:** validates dates and amounts, normalizes text, removes duplicates
- **Categorization:** keyword rules first, then a TF-IDF + Naive Bayes classifier with a confidence gate
- **Anomaly detection:** per-category z-scores, each flag with a plain-language reason
- **Insights:** weekend vs weekday spend, post-payday spikes, category dominance, streaks
- **Forecast:** 3-month moving average per category, with anomalies excluded
- **Goal planner:** turns a savings goal into category-wise cuts

## Requirements
Python 3.9 or newer, then:

```
pip install pandas scikit-learn streamlit
```

## How to run the dashboard (easiest)
```
cd scripts
streamlit run dashboard.py
```
The app opens in your browser. Tick **"Or use the built-in sample dataset"** to see it
work straight away, or upload your own CSV with the columns `date, description, amount`.

## How to run each stage separately
Run these inside the `scripts` folder, in this order (each needs the previous output):

```
python cleaning.py          # reads sample_upi_transactions.csv -> cleaned_transactions.csv
python categorization.py    # -> categorized_transactions.csv
python anomaly_forecast.py  # -> transactions_with_anomalies.csv, behavioural_insights.json,
                            #    forecast.csv, goal_plan.csv
```

## Project structure
```
data/        sample datasets and test files (all synthetic)
scripts/     cleaning.py, categorization.py, anomaly_forecast.py, dashboard.py
```

## Input format
A CSV with three columns: `date` (YYYY-MM-DD), `description` (merchant text), `amount` (number).

## Sample data
All CSV files in `data/` are synthetic and were generated for this project. They contain
no real transactions. Because of this, results show that the design works, not how it
performs on real statements.

## Team
- Kanishka Tandon: Data Collection & Cleaning
- Suyash Vashisht: Categorization (ML classifier)
- Sahil Bhattacharya: Anomaly Detection, Insights & Forecasting
- Dev Kakran: Dashboard & Integration

## Known limitations
- Classifier accuracy (about 90%) is measured against rule-assigned labels
- A z-score cannot score a category with a single transaction
- Abbreviated merchant names may fall into "Other"
