# AI Dispatcher

## Overview

**AI Dispatcher** is an intelligent grid management and load forecasting system designed to optimize power dispatch operations. By leveraging historical and day-ahead electricity demand data, the project provides predictive insights and automated decision support to balance supply and demand efficiently across power networks.

This implementation specifically targets the **Ireland region**, utilizing total load demand and day-ahead load forecast data extracted from the **ENTSO-E Transparency Platform** (European Network of Transmission System Operators for Electricity).

---

## Data Pipeline
![System Architecture](assets/1.png)

## Key Features

* **Load Forecasting:** Predict short-term and day-ahead power consumption patterns for the Irish grid area.
* **ENTSO-E Integration:** Pipeline support for processing time-series electricity load data sourced from the ENTSO-E portal.
* **Dispatch Optimization Engine:** Algorithmic recommendation for power distribution matching predicted load curves.
* **Performance Evaluation:** Evaluation metrics comparing baseline ENTSO-E forecasts against AI-driven models using MAE, RMSE, and MAPE metrics.

---

## Dataset Information

* **Source:** [ENTSO-E Transparency Platform — Total Load Day-Ahead / Actual](https://transparency.entsoe.eu/)
* **Target Area:** Ireland (EirGrid Control Area / BZN|IE)
* **Time Resolution:** Half-hourly / Hourly interval resolution
* **Key Variables:**
  * Day-Ahead Total Load Forecast (MW)
  * Actual Total Load (MW)
  * Timestamp (CET/CEST & UTC normalized)

---

## Project Structure

```
.
ai-dispatcher/
├── assets/
│   └── 1.png                     # Architecture diagram
│
├── docker/
│   ├── docker-compose.yml        # Orchestrates NiFi, Kafka/Zookeeper, MinIO, Ollama, FastAPI, Next.js
│   ├── nifi/                     # Custom NiFi flow templates & configurations
│   └── ollama/                   # Modelfile and setup scripts for Llama 3.2
│
├── data/                         # Local mount for Data Lakehouse partitions
│   ├── raw/                      # Raw ENTSO-E XML/JSON snapshots (MinIO fallback)
│   └── processed/                # Parquet storage partitions (Year/Month/Day)
│
├── nifi_flows/
│   └── entsoe_ingestion_flow.json # NiFi visual pipeline template (InvokeHTTP -> Kafka)
│
├── src/
│   ├── ingestion/
│   │   ├── __init__.py
│   │   └── entsoe_client.py      # Fallback Python REST client for ENTSO-E API
│   │
│   ├── streaming/                # Kafka Consumer & Stream Processor
│   │   ├── __init__.py
│   │   ├── faust_app.py          # Faust streaming application definition
│   │   ├── feature_pipeline.py   # Polars windowing (lags: t-15m, t-1h, t-24h, rolling means)
│   │   └── schemas.py            # Event payload data classes / Pydantic models
│   │
│   ├── storage/                  # Data Lakehouse Abstraction Layer
│   │   ├── __init__.py
│   │   ├── lakehouse.py          # DuckDB + Parquet / MinIO query engine
│   │   └── timeseries_db.py      # Optional TimescaleDB / Postgres connector
│   │
│   ├── models/                   # Predictive Engine
│   │   ├── __init__.py
│   │   ├── train.py              # LightGBM / XGBoost training & cross-validation script
│   │   ├── predict.py            # Low-latency inference handler
│   │   └── evaluation.py         # Metrics calculation (MAPE, RMSE, MAE)
│   │
│   └── api/                      # Backend & AI Advisory Orchestration
│       ├── __init__.py
│       ├── main.py               # FastAPI application entry point
│       ├── routes/
│       │   ├── forecast.py       # GET /api/v1/forecast (MW predictions)
│       │   └── advisory.py       # POST /api/v1/advisory (Ollama LLM prompts)
│       └── services/
│           └── ollama_client.py  # LangChain / Ollama integration engine
│
├── web/                          # Frontend Dashboard (Next.js 14+)
│   ├── public/
│   ├── src/
│   │   ├── app/                  # App router pages (Dashboard, Analytics, Alerts)
│   │   ├── components/           # Real-time load charts & LLM advisory cards
│   │   └── lib/                  # API client & WebSocket connections
│   ├── package.json
│   └── next.config.js
│
├── notebooks/                    # Research & Prototyping
│   ├── 01_entsoe_eda.ipynb       # Exploratory analysis on Ireland load data
│   └── 02_lightgbm_baseline.ipynb# Feature importance & lag evaluation
│
├── tests/
│   ├── unit/                     # Polars feature engineering & model unit tests
│   └── integration/              # Kafka stream & API endpoint tests
│
├── config.yaml                   # Global system parameters & threshold triggers
├── requirements.txt              # Python dependencies
├── .env.example                  # API keys (ENTSO-E token) and ports
├── LICENSE
└── README.md
```

---

## Getting Started

### Prerequisites

Ensure you have Python 3.8+ installed on your system.

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/ai-dispatcher.git
   cd ai-dispatcher
   ```

2. Create and activate a virtual environment:
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. Install the dependencies:
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

1. **Data Preprocessing:**
   Process the raw ENTSO-E CSV extract for the Ireland region:
   ```bash
   python src/preprocessing.py --input data/raw/ireland_load.csv --output data/processed/
   ```

2. **Run Forecasting:**
   Execute the baseline load forecasting model:
   ```bash
   python src/models/forecast.py --config config.yaml
   ```

---

## License

This project is licensed under the MIT License — see the [LICENSE](LICENSE) file for details.