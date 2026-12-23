# Network Anomaly Detection: Web App

A React dashboard and FastAPI service that score simulated cell-tower KPIs for anomalies.

This is a personal project. **All data is simulated**: 8 million rows for 50 invented towers. It contains no employer data.

> The modelling has been redone in [network-telemetry-anomaly-detection](https://github.com/Cheikhnag05/network-telemetry-anomaly-detection), with a harder simulation and a time-based evaluation. This repo is kept for the web app.

[Dashboard](https://promobile-anomaly-detection.vercel.app) · [API docs](https://promobile-api.onrender.com/docs) (free hosting, so the first request can take about 30 seconds)

## About the 97.85% F1 score

It is optimistic, for two reasons:

- Rows are split at random, so hours from the same anomaly burst appear in both training and test data.
- Each anomaly is an extreme value injected into a single KPI, which makes it easy to spot.

The newer repo fixes both. Its F1 is 0.71 on later, unseen weeks, which is a far more useful number.

## What is here

- `frontend/`: five-page React dashboard
- `api/`: FastAPI service with prediction, history and statistics endpoints
- `dashboard/`: Streamlit version
- `src/`: data simulation, features and training
- `tests/`: API and model tests. Dataset tests are skipped until you generate the data

## Run it

```bash
pip install -r requirements.txt
python src/generate_data.py                   # 8M rows, a few minutes
python src/train_model.py
python -m uvicorn api.main:app --reload       # API on http://localhost:8000/docs
cd frontend && npm install && npm run dev     # dashboard on http://localhost:5173
```
