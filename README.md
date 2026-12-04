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
├── data/
│   ├── raw/                # Extracted ENTSO-E datasets for Ireland
│   └── processed/          # Cleaned and resampled time-series data
├── notebooks/              # Exploratory data analysis and model prototyping
├── src/
│   ├── data_loader.py      # Data fetching and parsing utilities
│   ├── preprocessing.py   # Cleaning, scaling, and feature engineering
│   ├── models/             # Forecasting and dispatch optimization logic
│   └── evaluation.py       # Metrics and visualization tools
├── tests/                  # Unit and integration tests
├── requirements.txt        # Python dependencies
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