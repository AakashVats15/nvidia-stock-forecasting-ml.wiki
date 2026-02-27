The **data pipeline** is the foundation of the NVIDIA Stock Forecasting project. It transforms raw NVDA OHLCV data into a clean, analysis‑ready time series that downstream components—features, targets, models—can rely on.

This module lives in:

```
src/data_pipeline.py
```

The pipeline is intentionally simple, transparent, and reproducible, following the conventions used in quant research teams.

---

## **🔍 Overview**

The pipeline performs three core tasks:

### **1. Load raw data**  
Reads the downloaded NVDA CSV file, parses timestamps, and ensures a clean index.

### **2. Clean and standardize**  
Sorts chronologically, removes missing values, and ensures consistent formatting.

### **3. Compute returns**  
Adds both simple returns and log returns, which serve as the base inputs for feature engineering and target construction.

---

## **📥 Loading Raw Data**

The `load()` function handles all ingestion and timestamp normalization:

```python
def load(path):
    df = pd.read_csv(path)
    df["Date"] = pd.to_datetime(df["Date"])
    df = df.set_index("Date").sort_index()
    return df
```

This ensures:

- a proper `DatetimeIndex`
- no out‑of‑order rows
- consistent formatting across runs

---

## **🧹 Cleaning & Return Computation**

The `compute()` function enriches the dataset with:

- **daily returns** (`ret`)
- **log returns** (`log_ret`)

```python
def compute(df):
    df["ret"] = df["Close"].pct_change()
    df["log_ret"] = np.log(df["Close"] / df["Close"].shift(1))
    return df.dropna()
```

These are the core signals used throughout the project.

---

## **⚙️ Running the Pipeline**

The `run()` function ties everything together:

```python
def run(raw="data/raw/NVDA.csv", out="data/processed/nvda.csv"):
    df = load(raw)
    df = compute(df)
    df.to_csv(out)
```

This script is executed via:

```
python -m scripts.run_feature_build
```

(That script calls the pipeline before building features and targets.)

---

## **📁 Output**

The pipeline produces:

```
data/processed/nvda.csv
```

This file is the canonical cleaned dataset used by:

- `src/features.py`
- `src/targets.py`
- `src/train.py`
- `src/evaluate.py`

Everything downstream depends on this standardized output.

---

## **🧠 Design Principles**

The data pipeline follows three principles:

### **1. Minimalism**  
Only essential transformations are applied. No hidden logic.

### **2. Reproducibility**  
All paths are defined in `src/config.py`, ensuring deterministic runs.

### **3. Extensibility**  
You can easily add:

- corporate actions adjustments  
- volume‑based features  
- volatility filters  
- alternative data sources  

without breaking the existing workflow.