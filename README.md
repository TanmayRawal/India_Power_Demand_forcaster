<p align="center">
  <img src="https://img.shields.io/badge/Python-3.12+-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Django-6.0-092E20?style=for-the-badge&logo=django&logoColor=white" alt="Django">
  <img src="https://img.shields.io/badge/LightGBM-4.6-02569B?style=for-the-badge&logo=microsoftazure&logoColor=white" alt="LightGBM">
  <img src="https://img.shields.io/badge/Chart.js-Interactive-FF6384?style=for-the-badge&logo=chartdotjs&logoColor=white" alt="Chart.js">
  <img src="https://img.shields.io/badge/Status-Operational-00C853?style=for-the-badge" alt="Status">
  <img src="https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge" alt="License">
</p>

<h1 align="center">⚡ State-Wise Electricity Demand Forecasting Platform</h1>

<p align="center">
  <strong>Machine Learning System for Real-Time & Short-Horizon Power Demand Prediction Across Indian States</strong>
</p>

<p align="center">
  <em>Built for NTPC-NVVN · Covers 28 States & 5 Union Territories · Sub-3% MAPE Accuracy · 15-Minute Resolution</em>
</p>

---

## 🎯 Overview

A production-grade **Django + LightGBM** system that predicts electricity demand in real-time for **33 Indian states and union territories** at **15-minute granularity**, with forecasts extending up to **16 days ahead**.

The system ingests live grid demand from [MERIT India](https://meritindia.in), weather forecasts from [Open-Meteo](https://open-meteo.com), computes engineered time-series features, and runs **per-state gradient-boosted models** to deliver accurate demand forecasts — all refreshed automatically every 5 minutes.

### 🏆 Key Results

| Metric | Value |
|--------|-------|
| **States & UTs Covered** | 28 States + 5 Union Territories |
| **Reference MAPE** (Madhya Pradesh) | **0.91%** |
| **Reference R²** | **0.996** (99.6% variance explained) |
| **Prediction Resolution** | Every 15 minutes (96 slots/day) |
| **Forecast Horizon** | Up to 16 days ahead |
| **Refresh Cycle** | Fully automated, every 5 minutes |
| **Features per Prediction** | 9 engineered features |

---

## 🏗️ Architecture

```
┌─────────────────┐     ┌─────────────────┐     ┌─────────────────┐
│   MERIT India   │     │    Open-Meteo    │     │  Historical DB  │
│ (Live Demand)   │     │  (Weather API)   │     │ (Lag Features)  │
└────────┬────────┘     └────────┬────────┘     └────────┬────────┘
         │                       │                       │
         └───────────────────────┼───────────────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   Feature Engineering   │
                    │  • temp_weighted        │
                    │  • time features        │
                    │  • lag features          │
                    └────────────┬────────────┘
                                 │
                    ┌────────────▼────────────┐
                    │   LightGBM Inference    │
                    │  (Per-State Models)     │
                    └────────────┬────────────┘
                                 │
         ┌───────────────────────┼───────────────────────┐
         │                       │                       │
┌────────▼────────┐   ┌────────▼────────┐   ┌──────────▼────────┐
│   SQLite DB     │   │    CSV Logs     │   │  Dashboard / API  │
│   (Primary)     │   │    (Export)     │   │  (Visualization)  │
└─────────────────┘   └─────────────────┘   └───────────────────┘
```

---

## ✨ Features

### 📊 Interactive Dashboard

The platform serves a rich, interactive web dashboard with **four primary views**:

| View | Description |
|------|-------------|
| **🟢 Today** | Real-time actual vs. predicted demand with a live "now" marker, prior 7-day overlays, and live MAPE metrics |
| **🔵 Tomorrow** | Complete 96-slot (15-min interval) forecast for the next calendar day |
| **🟣 Future Date** | Extended forecasting for any date up to 16 days ahead with holiday/seasonal awareness |
| **🟠 History** | Historical actual vs. predicted comparison for post-hoc accuracy analysis |

**Dashboard Capabilities:**
- 🔄 Auto-refresh every 5 minutes
- 📈 Live performance metric cards (MAPE, peak demand, temperature)
- 📥 One-click CSV export of any chart's data
- 🖥️ Fullscreen mode for presentations
- 🔍 Interactive zoom and pan

### 🔌 REST API

All data is available via a **public JSON API** for programmatic access:

| Endpoint | Description |
|----------|-------------|
| `GET /api/states/` | List all active states |
| `GET /api/states/{code}/today/` | Today's actual + predicted + metrics + prior 7 days |
| `GET /api/states/{code}/tomorrow/` | Full 96-slot forecast for tomorrow |
| `GET /api/states/{code}/forecast/?date=YYYY-MM-DD` | Forecast for any date (up to 16 days) |
| `GET /api/states/{code}/history/?date=YYYY-MM-DD` | Historical actual vs. predicted |

```bash
# Example: Get live data for Madhya Pradesh
curl "http://127.0.0.1:8000/api/states/mp/today/"
```

### 🔧 Admin Console

- Password-protected Django admin interface
- Activate/deactivate states with immediate effect
- Filter predictions by state, month, holiday, weekend
- CSV export of any filtered recordset

---

## 🧠 Machine Learning

### Algorithm: LightGBM (Gradient-Boosted Decision Trees)

Chosen over deep learning for this domain because:
- ✅ **Ideal for tabular data** — 9 low-dimensional, pre-engineered features
- ✅ **Millisecond inference** — runs 33 states every 5 minutes on commodity hardware
- ✅ **Built-in interpretability** — feature importance + SHAP compatibility
- ✅ **Small data resilience** — works well with each state's individual history

### 9-Feature Vector

Every prediction is built from exactly **9 engineered features**:

| # | Feature | Description |
|---|---------|-------------|
| 1 | `temp_weighted` | Population-weighted apparent temperature (°C) across major state cities |
| 2 | `month` | Calendar month (1–12) for seasonal patterns |
| 3 | `holiday` | Binary flag — Indian national holidays |
| 4 | `is_weekend` | Binary flag — Saturday/Sunday |
| 5 | `hour` | Hour of day (0–23) for diurnal patterns |
| 6 | `minute` | Minute within hour (0, 15, 30, 45) |
| 7 | `y_lag_1` | Demand 15 minutes ago — strongest short-term predictor |
| 8 | `y_lag_24h` | Demand 24 hours ago — daily seasonality |
| 9 | `y_lag_7d` | Demand 7 days ago — weekly seasonality |

### Hyperparameter Optimization

Tuned using **Optuna** (50 Bayesian trials per state) with early stopping:

| Hyperparameter | Search Range | Best (Reference) |
|----------------|-------------|-------------------|
| `learning_rate` | 0.01 – 0.1 | 0.0108 |
| `num_leaves` | 20 – 150 | 35 |
| `min_child_samples` | 10 – 50 | 32 |
| `feature_fraction` | 0.6 – 1.0 | 0.953 |
| `bagging_fraction` | 0.6 – 1.0 | 0.716 |

### Model Validation (Madhya Pradesh Reference)

Evaluated on a **held-out 2026 test set** (data never seen during training):

| Metric | Value | Interpretation |
|--------|-------|----------------|
| **MAPE** | **0.91%** | Average error under 1% of actual demand |
| **RMSE** | 184.27 MW | Penalizes large misses heavily |
| **MAE** | 128.21 MW | Average absolute error |
| **R²** | **0.9960** | Explains 99.6% of demand variance |
| **SMAPE** | 0.91% | Symmetric — no over/under-prediction bias |
| **Max Error** | 1,475.80 MW | Worst single prediction in entire test |
| **Median AE** | 92.82 MW | Half of predictions within ~93 MW |

### Alternative Models Evaluated

| Approach | Test MAPE | Test RMSE | R² |
|----------|-----------|-----------|-----|
| **LightGBM (selected)** | **0.91%** | 184.27 MW | 0.9960 |
| Random Forest | 0.95% | 181.35 MW | 0.9962 |
| Ensemble (60/40 blend) | 0.89% | 172.23 MW | — |

> LightGBM was selected for production despite the ensemble's marginal edge — simpler ops (one model file per state), faster inference, and better explainability outweigh a <0.1pp accuracy difference.

---

## 🗺️ State Coverage

<details>
<summary><strong>📋 All 28 States (Click to expand)</strong></summary>

| Code | State | Code | State |
|:----:|-------|:----:|-------|
| `AP` | Andhra Pradesh | `MN` | Manipur |
| `AR` | Arunachal Pradesh | `ML` | Meghalaya |
| `AS` | Assam | `MZ` | Mizoram |
| `BR` | Bihar | `NL` | Nagaland |
| `CG` | Chhattisgarh | `OD` | Odisha |
| `GA` | Goa | `PB` | Punjab |
| `GJ` | Gujarat | `RJ` | Rajasthan |
| `HR` | Haryana | `SK` | Sikkim |
| `HP` | Himachal Pradesh | `TN` | Tamil Nadu |
| `JH` | Jharkhand | `TG` | Telangana |
| `KA` | Karnataka | `TR` | Tripura |
| `KL` | Kerala | `UK` | Uttarakhand |
| `MP` | Madhya Pradesh | `UP` | Uttar Pradesh |
| `MH` | Maharashtra | `WB` | West Bengal |

</details>

<details>
<summary><strong>📋 5 Union Territories Covered</strong></summary>

| Code | Union Territory |
|:----:|-----------------|
| `CD` | Chandigarh |
| `DD` | Dadra and Nagar Haveli and Daman and Diu |
| `DL` | Delhi |
| `JK` | Jammu and Kashmir |
| `PY` | Puducherry |

</details>

> **Note:** Ladakh, Andaman & Nicobar Islands, and Lakshadweep are excluded as demand data is not available on MERIT India for these territories.

---

## 📁 Project Structure

```
NTPC-NVVN-MP/
├── manage.py                          # Django CLI entry point
├── prediction.py                      # Standalone CLI prediction wrapper
├── requirements.txt                   # Pinned Python dependencies
├── start.sh                           # Server startup script
│
├── demand_predictor/                  # Django project settings
│   ├── settings.py                    #   Database, logging, middleware config
│   ├── urls.py                        #   Root URL routing
│   ├── wsgi.py                        #   WSGI deployment interface
│   └── asgi.py                        #   ASGI deployment interface
│
├── dashboard/                         # Frontend web application
│   ├── views.py                       #   Dashboard view logic
│   ├── templates/dashboard/
│   │   └── index.html                 #   Main dashboard template
│   └── static/dashboard/
│       ├── css/dashboard.css          #   Custom styling
│       └── js/chart.js               #   Chart.js visualization
│
├── states/                            # Core data models
│   ├── models.py                      #   State, DemandReading, PredictionRecord
│   └── admin.py                       #   Admin interface registration
│
├── predictions/                       # Prediction engine & API
│   ├── scheduler.py                   #   APScheduler 5-min background job
│   ├── api/views.py                   #   REST API endpoints
│   ├── services/
│   │   ├── registry.py                #   YAML config loader
│   │   ├── predictor.py               #   Single-slot live prediction
│   │   ├── forecaster.py              #   96-slot day-ahead forecasting
│   │   ├── merit_client.py            #   MERIT India API client
│   │   └── csv_sync.py               #   DB → CSV synchronization
│   └── management/commands/
│       ├── seed_state.py              #   Register state from YAML
│       ├── refresh_demand.py          #   Manual demand refresh
│       └── import_historical_demand.py
│
├── utils/                             # Shared utilities
│   ├── weather.py                     #   Open-Meteo weather client
│   ├── time_features.py               #   Temporal feature extraction
│   └── lag_store.py                   #   Lag feature computation (5-tier fallback)
│
├── config/states/                     # Per-state YAML configurations
│   ├── mp.yaml                        #   Madhya Pradesh
│   ├── dl.yaml                        #   Delhi
│   └── ...                            #   (33 state/UT configs total)
│
├── models/                            # Trained LightGBM models
│   ├── mp/lgbm_final.txt              #   Madhya Pradesh model
│   └── {code}/lgbm_final.txt          #   One model per state/UT
│
├── data/                              # CSV exports & historical data
│   ├── demand_log.csv                 #   Global demand log
│   └── states/{code}/                 #   Per-state demand & prediction logs
│
├── docs/                              # Documentation
│   ├── OPERATIONS_GUIDE.md
│   └── add_state.md
│
└── .github/workflows/                 # CI/CD
```

---

## 🚀 Quick Start

### Prerequisites

- Python 3.12+ (3.10+ supported)
- pip
- Outbound internet access (MERIT India + Open-Meteo APIs)

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/Akshat-Rai0/NTPC-NVVN-MP.git
cd NTPC-NVVN-MP

# 2. Create & activate virtual environment
python -m venv .venv
source .venv/bin/activate          # Linux/macOS
# .venv\Scripts\activate           # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Configure environment
cat > .env << EOF
DJANGO_SECRET_KEY=your-strong-secret-key-here
DEBUG=true
ALLOWED_HOSTS=localhost,127.0.0.1
ENABLE_SCHEDULER=true
LOG_LEVEL=INFO
EOF

# 5. Initialize database
python manage.py migrate

# 6. Register a state (e.g., Madhya Pradesh)
python manage.py seed_state config/states/mp.yaml

# 7. (Optional) Import historical data for better lag accuracy
python manage.py import_historical_demand --state mp --limit 5000

# 8. Generate first prediction
python manage.py refresh_demand --state mp

# 9. Launch the server
python manage.py runserver
```

### Access Points

| Interface | URL |
|-----------|-----|
| 📊 **Dashboard** | http://127.0.0.1:8000/ |
| 🔌 **API** | http://127.0.0.1:8000/api/states/ |
| ⚙️ **Admin** | http://127.0.0.1:8000/admin/ |

> **Note:** Create an admin user with `python manage.py createsuperuser`

---

## ➕ Adding a New State

New states are onboarded via **configuration only** — no source code changes required:

```bash
# 1. Train a LightGBM model and export it
#    → models/{code}/lgbm_final.txt

# 2. Create YAML config (use existing state as template)
#    → config/states/{code}.yaml

# 3. Register the state
python manage.py seed_state config/states/{code}.yaml

# 4. (Recommended) Import historical demand
python manage.py import_historical_demand --state {code} --file data.csv

# 5. Generate first prediction
python manage.py refresh_demand --state {code}
```

### Example YAML Configuration

```yaml
code: mp
name: Madhya Pradesh
merit_state_code: MPD
merit_url: https://meritindia.in/StateWiseDetails/BindCurrentStateStatus?StateCode=MPD
model_path: models/mp/lgbm_final.txt
fallback_demand_mw: 12000
timezone: Asia/Kolkata
cities:
  bhopal:
    lat: 23.2599
    lon: 77.4126
    weight: 0.25
  indore:
    lat: 22.7196
    lon: 75.8577
    weight: 0.25
  jabalpur:
    lat: 23.1815
    lon: 79.9864
    weight: 0.20
  gwalior:
    lat: 26.2183
    lon: 78.1828
    weight: 0.15
  ujjain:
    lat: 23.1765
    lon: 75.7885
    weight: 0.15
```

---

## 🔄 Operations

### Day-to-Day Commands

| Task | Command |
|------|---------|
| Start server | `python manage.py runserver` |
| Refresh single state | `python manage.py refresh_demand --state {code}` |
| Refresh all states | `python manage.py refresh_demand` |
| Create admin user | `python manage.py createsuperuser` |
| Run test suite | `pytest` |
| Run structural checks | `python manage.py check` |

### Background Scheduling

The system automatically refreshes all active states every 5 minutes via APScheduler. For production, disable the in-process scheduler and use system cron:

```bash
# .env
ENABLE_SCHEDULER=false

# crontab
*/5 * * * * cd /path/to/NTPC-NVVN-MP && python manage.py refresh_demand
```

### Fault Tolerance

The system is designed to **never fail completely**:

- 🛡️ **Per-state isolation** — failure in one state doesn't halt others
- 🔄 **5-tier lag fallback** — exact match → nearest neighbor → live API → decayed value → constant
- 🌡️ **Weather fallback** — 15-min → hourly interpolation
- 💾 **Dual persistence** — every write goes to both SQLite + CSV
- ♻️ **Model hot-reload** — updated model files are detected automatically

---

## 🛠️ Technology Stack

### Core Platform
| Technology | Version | Purpose |
|-----------|---------|---------|
| Python | 3.12+ | Runtime |
| Django | 6.0.1 | Web framework, ORM, admin |
| django-apscheduler | 0.7.0 | Background scheduling |
| python-dotenv | 1.1.0 | Environment management |
| PyYAML | 6.0.2 | Config parsing |

### Machine Learning
| Technology | Version | Purpose |
|-----------|---------|---------|
| LightGBM | 4.6.0 | Gradient boosting (training + inference) |
| pandas | 2.3.3 | Data manipulation |
| NumPy | 2.4.0 | Numerical computing |
| Optuna | — | Hyperparameter optimization (dev) |
| SHAP | — | Model explainability (dev) |

### External Integrations
| Technology | Version | Purpose |
|-----------|---------|---------|
| openmeteo-requests | 1.7.5 | Weather API client |
| requests | 2.32.5 | HTTP client |
| requests-cache | 1.3.2 | 1-hour weather cache |
| retry-requests | 2.0.0 | Auto-retry with backoff |
| holidays | 0.88 | Indian holiday calendar |

### Frontend
| Technology | Purpose |
|-----------|---------|
| Chart.js + annotation plugin | Interactive demand charts |
| HTML + CSS | Dashboard layout |
| Vanilla JavaScript | State selection, auto-refresh, CSV export |

### Storage
| Technology | Purpose |
|-----------|---------|
| SQLite | Primary database (swappable via Django ORM) |
| Per-state CSV files | Portable data mirror |

---

## 📐 Data Model

Three core tables underpin the system:

```
┌─────────────────────────────────────────────────────┐
│                      State                          │
├─────────────────────────────────────────────────────┤
│ code │ name │ merit_state_code │ model_path │       │
│ fallback_demand_mw │ timezone │ cities (JSON) │     │
│ is_active                                           │
└─────────────────────┬───────────────────────────────┘
                      │ 1:N
        ┌─────────────┴──────────────┐
        │                            │
┌───────▼─────────────┐    ┌────────▼────────────────────────┐
│   DemandReading     │    │      PredictionRecord           │
├─────────────────────┤    ├─────────────────────────────────┤
│ timestamp           │    │ timestamp                       │
│ demand_mw           │    │ actual_demand                   │
│ source (api/        │    │ predicted_demand                │
│   predicted/import) │    │ temp_weighted, month, holiday   │
│                     │    │ is_weekend, hour, minute        │
│                     │    │ y_lag_1, y_lag_24h, y_lag_7d    │
└─────────────────────┘    └─────────────────────────────────┘
```

> Every prediction stores the **complete feature vector** used to generate it, enabling full traceability and retrospective analysis.

---

## 🔍 Troubleshooting

| Symptom | Solution |
|---------|----------|
| State missing from dashboard | Confirm `is_active: true` in YAML/admin, re-run `seed_state` |
| API returns 500 | Check model file path exists; inspect `logs/demand_predictor.log` |
| No actual line on chart | Run `refresh_demand`; verify MERIT endpoint reachability |
| Unrealistic lag values (week 1) | Normal for new states — import historical data or wait ~7 days |
| Admin login fails | No defaults exist — run `createsuperuser` |
| `KeyError: DJANGO_SECRET_KEY` | Add `DJANGO_SECRET_KEY` to `.env` file |

---

## 📚 Documentation

- **[Operations Guide](docs/OPERATIONS_GUIDE.md)** — Detailed setup, config, and troubleshooting
- **[Adding a State](docs/add_state.md)** — Step-by-step state onboarding guide

---

## 🤝 Contributing

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/your-feature`)
3. Commit your changes (`git commit -m 'Add some feature'`)
4. Push to the branch (`git push origin feature/your-feature`)
5. Open a Pull Request

---

## 📄 License

This project is developed for **NTPC-NVVN**. Please refer to the project's license terms for usage rights.

---

<p align="center">
  <strong>Built with ⚡ for India's Power Grid</strong><br>
  <em>Predicting demand, powering decisions</em>
</p>
