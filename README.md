# NEM Price Forecasting

A Data Science project for forecasting electricity prices in the Australian National Electricity Market (NEM) using machine learning and time series forecasting techniques.

## Overview

The project focuses on analyzing historical electricity market data from the Australian Energy Market Operator (AEMO) and building predictive models for electricity price forecasting and price spike detection.

The main objectives are:

- Collect and process electricity market data from NEMWeb.
- Integrate weather information for feature engineering.
- Build machine learning models for price forecasting.
- Detect extreme price spikes in the electricity market.
- Evaluate model performance using appropriate forecasting metrics.

---

## Project Structure

```
nem-price-forecasting/
│
├── config/              # Project configuration files
├── data/                # Dataset storage (managed by DVC)
├── dashboard/           # Streamlit dashboard application
├── models_artifacts/    # Trained models and generated artifacts
├── notebooks/           # Exploratory analysis and experiments
├── reports/             # Reports and visualization outputs
├── scripts/             # Execution scripts
├── src/                 # Source code
│   ├── data_ingestion/
│   ├── preprocessing/
│   ├── features/
│   ├── models/
│   ├── evaluation/
│   └── utils/
│
└── tests/               # Unit tests
```

---

## Environment Setup

### 1. Clone repository

```bash
git clone <repository-url>
cd nem-price-forecasting
```

### 2. Create virtual environment

```bash
python -m venv .venv
```

Activate environment:

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## Data Management

This project uses DVC (Data Version Control) for managing large datasets.

Raw and processed datasets are stored separately from Git:

```
data/
├── raw/
├── interim/
├── processed/
└── external/
```

Large files are stored in remote storage (Google Drive).

---

## Configuration

Project settings are managed through:

```
config/config.yaml
```

Environment-specific variables should be stored in:

```
.env
```

Use `.env.example` as a template.

---

## Running the Pipeline

Run the complete pipeline:

```bash
python scripts/run_pipeline.py
```

---

## Dashboard

The project includes a Streamlit dashboard:

```bash
streamlit run dashboard/app.py
```

---

## Technologies

* Python
* Pandas
* NumPy
* Scikit-learn
* XGBoost / LightGBM
* PyTorch / TensorFlow (optional)
* DVC
* Streamlit

---

## License

This project is licensed under the MIT License.
