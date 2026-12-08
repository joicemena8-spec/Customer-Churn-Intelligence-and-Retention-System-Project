# Customer Churn Intelligence & Retention System

A data-science graduation project that cleans the IBM Telco Customer Churn
dataset, answers ten SQL business questions, explores churn drivers, trains and
compares six churn models, and serves the result through a Dash dashboard, a
FastAPI service and a Streamlit retention console.

The project follows the repository schema used on GitHub:

`	ext
your-project/
├── README.md
├── docs/
│   ├── 01-planning/
│   ├── 02-literature-review/
│   ├── 03-requirements/
│   ├── 04-design/
│   ├── 06-testing/
│   └── 07-final/
├── data/
│   ├── raw/
│   ├── processed/
│   └── data_dictionary.md
├── sql/
├── notebooks/
├── src/
├── dashboard/
├── api/
├── frontend/
├── tests/
├── run.py
└── requirements.txt
`your-project/
├── README.md
├── docs/
│   ├── 01-planning/
│   ├── 02-literature-review/
│   ├── 03-requirements/
│   ├── 04-design/
│   ├── 06-testing/
│   └── 07-final/
├── data/
│   ├── raw/
│   ├── processed/
│   └── data_dictionary.md
├── sql/
├── notebooks/
├── src/
├── dashboard/
├── api/
├── frontend/
├── tests/
├── run.py
└── requirements.txt
```

---

## 1. What is where

| Location | Purpose |
|---|---|
| `data/raw/Telco_customer_churn.xlsx` | Original, untouched dataset (7,043 × 33). |
| `data/processed/telco_churn_clean.csv` | **After** cleaning — the analysis input. |
| `data/processed/telco_churn.db` | SQLite database with the `telco_customers` table. |
| `data/processed/train_preprocessed.csv` | 80% stratified training set (29 features + `Churn`). |
| `data/processed/test_preprocessed.csv` | 20% stratified test set. |
| `data/processed/scaler.pkl` | Fitted `StandardScaler` (fit on train only). |
| `data/processed/churn_model.pkl` | Trained model bundle: estimator, cut-off, risk cuts, feature order and test metrics. |
| `data/processed/model_metrics.csv` | Comparison of the six candidate models (tuned and default cut-offs). |
| `data/processed/model_lift.csv` | Lift table for the winning model. |
| `sql/schema.sql` | Table definition and indexes. |
| `sql/01_…sql` – `sql/10_…sql` | The ten business-question queries. |
| `notebooks/` | One notebook per pipeline stage (see below). |
| `src/` | Reusable Python versions of the notebook logic. |
| `dashboard/` | Original interactive Plotly/Dash application (`dashboard/app.py`). |
| `api/` | FastAPI service: routers, schemas and scoring services. |
| `frontend/` | Streamlit console: `app.py`, `pages.py`, `theme.py`, `charts.py`, `api_client.py`. |
| `run.py` | Starts the API, the Dash dashboard and the Streamlit console with one command. |
| `tests/` | 77 tests for the pipeline, model, dashboard, API, frontend client and launcher. |
| `docs/` | Planning, design and final report documents. |

The column-by-column definition is in [`data/data_dictionary.md`](data/data_dictionary.md).

---

## 2. Notebooks — run in this order

| # | Notebook | What it does | Output |
|---|---|---|---|
| 01 | `01_data_loading_and_understanding.ipynb` | Loads the raw Excel file, inspects shape, types and columns. | none |
| 02 | `02_data_cleaning.ipynb` | Fixes types, fills missing values, checks duplicates/outliers. | `telco_churn_clean.csv` |
| 03 | `03_sql_analysis.ipynb` | Builds SQLite and answers the 10 business questions. | `telco_churn.db` |
| 04 | `04_eda_visualization.ipynb` | All EDA charts, correlations, segment analysis and insights. | none |
| 05 | `05_preprocessing.ipynb` | Feature engineering, encoding, split and scaling. | train/test CSV + scaler |
| 06 | `06_models.ipynb` | Trains and compares the six churn models, tunes the cut-off on training folds and saves the winner. | `churn_model.pkl` + metrics/lift CSVs |

Every notebook is standalone: it loads its own input from `data/`, so you can
open any one in VS Code and run it top-to-bottom.

---

## 3. Quick start

```powershell
# 1. Create and activate a virtual environment (Windows PowerShell)
python -m venv .venv
.venv\Scripts\Activate.ps1

# 2. Install dependencies
python -m pip install -r requirements.txt

# 3. Run the pipeline from the project root
python -m src.data.clean_data
python -m src.db.load_to_sqlite
python -m src.analysis.run_sql_queries
python -m src.features.build_features

# 3b. Train the model: open notebooks/06_models.ipynb and run all cells

# 4. Run the smoke tests
python -m unittest discover -s tests -v

# 5. Run the API, Dash dashboard and Streamlit console together
python run.py
```

`run.py` starts the API in a background thread, launches the Dash dashboard and
the Streamlit console as child processes, prints all three URLs and stops
everything on `Ctrl+C`. It reuses services already answering on their ports;
busy API and console ports move to the next free one (`--api-port` /
`--ui-port`). To auto-reload the backend while editing it, use separate terminals:
`uvicorn api.main:app --reload`, `python dashboard/app.py` and
`streamlit run frontend/app.py`.

The raw Excel file is already in `data/raw/`. If you replace it, keep the same
filename or update `RAW_DATA_FILE` in `src/config.py`.

### Open in VS Code

1. Open the `your-project` folder (not the parent folder).
2. Select the `.venv` interpreter (`Ctrl+Shift+P` → *Python: Select Interpreter*).
3. Open `notebooks/01_data_loading_and_understanding.ipynb` and select the same
   Python kernel.
4. Run the notebooks in numbered order.

The first cell of every notebook adds the project root to `sys.path`, so imports
such as `from src.config import ...` work whether VS Code starts the kernel in
the project root or in `notebooks/`.

---

## 4. Data flow

```text
data/raw/Telco_customer_churn.xlsx        (before)
            |
            +-- 02_data_cleaning.ipynb / src.data.clean_data
                    |
data/processed/telco_churn_clean.csv      (after)
            |
            +-- 03_sql_analysis.ipynb      -> data/processed/telco_churn.db
            +-- 04_eda_visualization.ipynb
            +-- 05_preprocessing.ipynb     -> train_preprocessed.csv
            |                                 test_preprocessed.csv
            |                                 scaler.pkl
            +-- 06_models.ipynb            -> churn_model.pkl
                                              model_metrics.csv
                                              model_lift.csv
```

### Cleaning rules (implemented in `02` and `src/data/clean_data.py`)

- Strip whitespace from text columns.
- Convert `Total Charges` from mixed text to numeric.
- Fill the 11 blank `Total Charges` with `0` (customers with zero tenure).
- Fill missing `Churn Reason` with `"Not Churned"` (the reason only exists for
  churned customers).
- Report duplicates and IQR outliers; **do not remove them**.
- Keep `Churn Score` out of the model to avoid target leakage.

### Preprocessing rules (implemented in `05` and `src/features/build_features.py`)

- Drop IDs, constants, location fields, `Gender`, `Churn Label`, `Churn Score`
  and `Churn Reason`.
- Engineer `Num Services`, `Tenure Group`, `Has Family` and `Auto Pay`.
- Encode Yes/No columns as 0/1 and one-hot encode `Contract`,
  `Internet Service`, `Payment Method` and `Tenure Group`.
- Split 80/20 with `random_state=42` and `stratify=y`.
- `StandardScaler` on the five numeric columns, fitted on the training set only.

---

## 5. SQL business questions

| File | Question |
|---|---|
| `01_churn_rate.sql` | Overall churn rate vs total customers |
| `02_churn_by_contract.sql` | Churn rate by contract type |
| `03_avg_monthly_charges_by_churn.sql` | Average monthly charge, churned vs retained |
| `04_top_churn_reasons.sql` | Top 5 churn reasons |
| `05_churn_by_internet_service.sql` | Churn by internet service |
| `06_churn_by_payment_method.sql` | Churn by payment method |
| `07_churn_by_senior_citizen.sql` | Churn by senior-citizen status |
| `08_avg_tenure_of_churned.sql` | Average tenure of churned customers |
| `09_high_paying_churned_customers.sql` | High-paying churned customers (monthly > 80) |
| `10_churn_by_online_security.sql` | Impact of online security on churn |

Run them all with:

```powershell
python -m src.analysis.run_sql_queries
```

---

## 6. Interactive dashboard (Dash)

The interactive application is in `dashboard/`:

```powershell
python -m pip install -r requirements.txt
python dashboard/app.py
```

Open `http://127.0.0.1:8050`. Set `DASH_DEBUG=1` before starting if you want
Dash's auto-reload mode.

### What is interactive

- **Filters:** contract, internet service, payment method, senior-citizen status
  and a tenure range slider. Every KPI, chart and table updates together.
- **KPI cards:** churn rate, total customers, churned customers, average tenure
  and monthly revenue lost.
- **Churn by customer segment:** switch between Senior Citizen, Gender, Partner,
  Dependents and Has Family.
- **Churn by subscription type:** Month-to-month, One year and Two year.
- **Churn trends:** line chart by Tenure Group, Monthly Charge Band or CLTV Band.
- **Top high-risk customers:** sortable/filterable table ranked by the trained
  model's **churn probability** (`data/processed/churn_model.pkl`). The
  **Customer status** filter supports `All / Retained / Churned`, so you can see
  customers who already left or focus on active customers for retention.
- **Risk tiers:** percentile based - High = top 25% of scored customers,
  Medium = 50th-75th percentile, Low = bottom 50%.

The app reads `data/processed/telco_churn_clean.csv`, scores every row with
`src.models.predict.score_frame` and caches nothing. If the model has not been
trained yet it falls back to IBM's `Churn Score`, so the dashboard still opens.

---

## 7. Models

`notebooks/06_models.ipynb` trains six candidates on the same 29 features and
saves the winner as `data/processed/churn_model.pkl`. There is no ensemble:
one model is selected.

| Model | Key settings |
|---|---|
| KNN | `n_neighbors=37` |
| Logistic Regression | `C=10`, `max_iter=3000` |
| SVM | RBF, `C=1`, `gamma=0.01`, `class_weight="balanced"` |
| Decision tree (pre-pruned) | depth chosen by 3-fold CV F1 |
| Decision tree (post-pruned) | `ccp_alpha` chosen by 3-fold CV F1 |
| Random forest | 200 trees, `max_depth=12`, `min_samples_leaf=3`, `max_features="log2"` |

Measured on the 1,409-row test set (sklearn 1.8):

| Model | Cut-off | Accuracy | Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|---|---|---|
| **Logistic Regression (saved)** | 0.341 | 0.775 | 0.558 | 0.738 | **0.635** | 0.851 | 0.646 |
| Random forest | 0.307 | 0.762 | 0.537 | 0.765 | 0.631 | 0.852 | **0.671** |
| SVM | 0.324 (score) | 0.771 | 0.552 | 0.725 | 0.627 | 0.850 | 0.642 |
| Decision tree (post-pruned) | 0.296 | 0.767 | 0.546 | 0.735 | 0.626 | 0.834 | 0.633 |
| Decision tree (pre-pruned) | 0.320 | 0.737 | 0.503 | 0.781 | 0.612 | 0.831 | 0.621 |
| KNN | 0.378 | 0.754 | 0.527 | 0.722 | 0.609 | 0.835 | 0.622 |

- **Cut-off:** chosen on out-of-fold training scores, never on the test set.
- **Selection rule:** churn-class F1, because accuracy is dominated by the
  73.5% majority class. Predicting "nobody churns" already scores 0.735.
- **Lift (winner):** the top 10% of the ranking has a 78% churn rate (2.9x the
  base rate) and captures 29% of all churners; the top 20% captures 50%.

Artefacts written to `data/processed/`: `churn_model.pkl` (model, cut-off,
risk cuts, feature order, metrics), `model_metrics.csv`, `model_lift.csv`.

To regenerate them, open `notebooks/06_models.ipynb` and run all cells (about
2-3 minutes). The training code lives in that notebook.

---

## 8. API

`api/main.py` is a FastAPI service that reuses the same model bundle and
scoring helpers as the dashboard.

```powershell
uvicorn api.main:app --reload
```

Open `http://127.0.0.1:8000/docs` for the interactive documentation.

| Method | Endpoint | Purpose |
|---|---|---|
| `GET` | `/` | Redirects to `/docs` |
| `GET` | `/health` | Service readiness, customer count and loaded model |
| `GET` | `/options` | Valid values for filters and forms (contracts, services, statuses, tiers) |
| `GET` | `/kpis` | Churn rate, customers, churned, revenue lost, average risk and tier counts |
| `GET` | `/dataset` | The full cleaned frame — every row and field — plus a small summary |
| `GET` | `/segments?by=contract` | Churn by `contract`, `internet_service`, `payment_method`, `senior_citizen`, `partner`, `dependents` or `tenure` |
| `GET` | `/customers?query=5178&tier=High&limit=50` | Search and page through scored customers |
| `GET` | `/customers/{customer_id}` | Full profile, churn probability and recorded outcome |
| `GET` | `/explain/{customer_id}` | Exact coefficient contributions grouped back to source fields |
| `POST` | `/predict` | Churn probability, risk tier and decision for one profile |
| `GET` | `/high-risk?limit=25&status=Retained&tier=High` | Ranked retention worklist |
| `POST` | `/simulate` | Baseline plus what-if scenarios for an existing customer or a supplied profile |
| `GET` | `/model` | Model name, cut-off, risk cuts, metrics and top-decile lift |
| `GET` | `/model/importance` | Global driver ranking: absolute coefficients summed per source field |
| `POST` | `/admin/reload` | Re-read the dataset, scaler and model bundle from disk |

`/explain` is exact rather than approximate: the deployed model is a logistic
regression, so the contribution of each encoded column is
`coefficient × scaled value`. The API groups one-hot columns back into the field
a person recognises (for example `Internet Service`) before returning them.

`/simulate` accepts either `{"customer_id": "5178-LMXOP", "scenarios": [...]}`
or `{"customer": {...}, "scenarios": [...]}`. Each scenario is a partial change
(for example `{"contract": "Two year"}`), re-encoded, scaled and scored by the
same pipeline as `/predict`.

Probabilities are `0-1` in `/predict`, `/high-risk`, `/simulate` and
`/customers/{id}`; rates and averages are percentages `0-100` in `/kpis` and
`/segments`.

Example:

```powershell
curl -X POST http://127.0.0.1:8000/predict `
  -H "Content-Type: application/json" `
  -d '{\"tenure_months\": 2, \"monthly_charges\": 95, \"contract\": \"Month-to-month\", \"internet_service\": \"Fiber optic\", \"payment_method\": \"Electronic check\"}'
```

---

## 9. Streamlit console

`frontend/` is the retention console. It reads **only** from the API — it never
imports scikit-learn or opens `churn_model.pkl`, so the backend stays the single
source of truth. The design system lives in `frontend/theme.py`, Plotly figures
in `frontend/charts.py`, page renderers in `frontend/pages.py`, and the shell plus
navigation in `frontend/app.py`.

Start the whole stack with one command:

```powershell
python run.py
```

It starts three services and prints their URLs:

| Service | URL | Started by |
|---|---|---|
| FastAPI + `/docs` | `http://127.0.0.1:8000` | background thread |
| Dash dashboard | `http://127.0.0.1:8050` | child process, embedded in the console |
| Streamlit console | `http://127.0.0.1:8501` | child process |

`Ctrl+C` stops all three. An API or dashboard already answering on its port is
reused instead of duplicated; busy API and console ports move to the next free
one (`--api-port` / `--ui-port` change the defaults).

For auto-reload while editing, use separate terminals:

```powershell
# Terminal 1 - backend with reload
uvicorn api.main:app --reload

# Terminal 2 - Dash dashboard
python dashboard/app.py

# Terminal 3 - Streamlit console
streamlit run frontend/app.py
```

Open `http://127.0.0.1:8501`.

| Page | Endpoints used | Shows |
|---|---|---|
| Overview | `/kpis`, `/segments`, `/model`, `/high-risk` | story hero, tier mix, churn by contract and tenure, top of the ranked list, segment gaps, model strip |
| Customers | `/options`, `/customers`, `/customers/{id}`, `/explain/{id}`, `/simulate` | searchable table; profile with exact drivers, risk ring, services and a recommended offer |
| Segments | `/options`, `/segments` | seven grouping dimensions with contract/tier/status filters, compact table and written insight |
| Simulator | `/customers` (ID list), `/customers/{id}`, `/simulate` | three-step wizard: pick a real customer (dropdown or type an ID), review suggested offers that lower risk and choose which to test, then see before/after scores and a comparison grid; "Start over" returns to Step 1 |
| Predict | `/predict`, `/simulate`, `/model` | guided customer-detail form (monthly charges and lifetime value side by side; lifetime value can be auto-suggested from monthly charges); fresh probability, decision and tier; re-scored retention offers; "Start over" clears the result |
| Model & drivers | `/model`, `/model/importance` | deployed metadata, held-out metrics, grouped coefficient ranking, and a cut-off/risk-tier explainer |
| Dataset | `/dataset` | the full cleaned frame (7,043 rows x 33 fields) with search, a column picker and a column guide |
| Live dashboard | Dash on `:8050` | the original interactive dashboard, embedded in an iframe |

Point it at a deployed API and dashboard with environment variables:

```powershell
$env:CHURN_API_URL = "https://your-api.example.com"
$env:CHURN_DASH_URL = "https://your-dashboard.example.com"
streamlit run frontend/app.py
```

Behaviour worth knowing:

- `frontend/api_client.py` retries twice on connection errors, so a sleeping free
  hosting tier can wake up instead of showing a failure.
- Read endpoints are cached for 2–5 minutes (`st.cache_data`); `/simulate`,
  `/predict` and `/admin/reload` are never cached.
- If the API is down, the console shows a single offline screen with the start
  command instead of a traceback. If Dash is down, only the embedded page shows
  a start-up hint.
- Risk tiers are percentile based: High is the top 25% of scores, Medium the next
  25%, Low the bottom 50%. The decision cut-off (34.1%) is a separate number and
  answers a different question; the Model page explains the difference.
- Palette and base theme live in `frontend/theme.py` and
  `.streamlit/config.toml`.

---

## 10. Tests

```powershell
python -m unittest discover -s tests -v
```

The suite runs 77 tests and needs no network: API calls use an in-process test
client. It checks the raw row/column count, the cleaned dataset, the SQLite
table, the train/test shapes, the absence of missing values, the saved scaler,
the dashboard filters/KPIs, the risk tiers and the high-risk table, the saved
model bundle and its AUC, every API endpoint (including search, explanation,
simulation and model importance), the frontend client's request, retry and error
handling, and the launcher's port helpers.

---

## 11. Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError: src` | Run the notebook from `notebooks/` or the project root; the setup cell adds the root to `sys.path`. |
| `FileNotFoundError: Raw dataset` | Confirm `data/raw/Telco_customer_churn.xlsx` exists. |
| `FileNotFoundError: Cleaned dataset` | Run `02_data_cleaning.ipynb` or `python -m src.data.clean_data`. |
| `No trained model` / missing `churn_model.pkl` | Run `06_models.ipynb` (all cells). The dashboard falls back to IBM's score until then. |
| `ModuleNotFoundError: fastapi` | `python -m pip install -r requirements.txt`. |
| Port 8000 already in use | `uvicorn api.main:app --port 8001`. |
| `ModuleNotFoundError: dash` | `python -m pip install dash` or `python -m pip install -r requirements.txt`. |
| `ModuleNotFoundError: streamlit` | `python -m pip install -r requirements.txt`. |
| Streamlit page shows **API error** | Start the backend first: `uvicorn api.main:app`. |
| Port 8501 already in use | `streamlit run frontend/app.py --server.port 8502`. |
| `Address already in use` when starting Dash | Stop the previous app (Ctrl+C) or change the port in `dashboard/app.py`. |
| `openpyxl` error when reading Excel | `python -m pip install openpyxl`. |
