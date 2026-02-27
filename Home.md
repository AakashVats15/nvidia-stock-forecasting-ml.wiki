Welcome to the Wiki for the **NVIDIA Stock Forecasting (ML + Quant Research Pipeline)** project.  
This space documents the architecture, design philosophy, and workflow behind the repository.

The goal of this project is to build a **modular, production‑grade forecasting engine** for NVDA stock returns — the kind of structure used in real quant research teams. Every component is cleanly separated, reproducible, and easy to extend.

This Wiki will guide you through:

- What the project does  
- How the pipeline is structured  
- How each module fits into the bigger picture  
- How to run the system end‑to‑end  
- How to extend or customize the framework  

---

# **📌 What This Project Does**

This repository implements a **full forecasting pipeline** for NVIDIA (NVDA) stock:

### **1. Data Ingestion**
Automatically downloads historical OHLCV data using `yfinance`.

### **2. Data Cleaning & Return Computation**
Processes raw data into a clean, analysis‑ready time series.

### **3. Feature Engineering**
Generates technical indicators and statistical features:

- Lagged returns  
- Rolling means & volatility  
- RSI  
- MACD  
- Stochastic oscillator  
- Log returns  

### **4. Target Construction**
Creates supervised learning targets:

- Next‑day return  
- 5‑day cumulative return  
- Direction (up/down)  

### **5. Model Training**
Trains multiple model families:

- Linear models  
- Tree‑based models  
- ARIMA  
- LSTM (optional)  

### **6. Evaluation**
Computes metrics and compares model performance.

### **7. Plotting**
Generates visual diagnostics and prediction curves.

Everything is modular, config‑driven, and easy to extend.

---

# **📁 Repository Structure**

Below is the full project layout with explanations for each component.

```
├─ data/
│  ├─ raw/                # Raw downloaded NVDA data
│  ├─ processed/          # Cleaned data, features, targets
│
├─ src/
│  ├─ __init__.py
│  ├─ config.py           # Central config paths & model registry
│  ├─ data_pipeline.py    # Load + clean + compute returns
│  ├─ features.py         # Feature engineering (lags, RSI, MACD, etc.)
│  ├─ targets.py          # Target generation (next return, direction)
│  ├─ train.py            # Model training logic
│  ├─ evaluate.py         # Evaluation utilities
│  ├─ plots.py            # Plotting utilities (predictions, curves)
│  ├─ models/
│  │  ├─ __init__.py
│  │  ├─ linear_models.py # Linear, Ridge, Lasso, ElasticNet
│  │  ├─ tree_models.py   # RandomForest, GradientBoosting
│  │  ├─ lstm_model.py    # LSTM model (optional)
│  │  ├─ arima_models.py  # ARIMA baseline
│
├─ scripts/
│  ├─ run_download_data.py   # Download NVDA data
│  ├─ run_feature_build.py   # Build features + targets
│  ├─ run_train_all.py       # Train all models
│  ├─ run_evaluate_all.py    # Evaluate all models
│
├─ requirements.txt
├─ README.md
```

---

# **🧠 Design Philosophy**

This project follows three core principles:

### **1. Modularity**
Every stage of the pipeline is isolated:

- Data ingestion  
- Feature engineering  
- Target construction  
- Model training  
- Evaluation  

This makes the system easy to debug, extend, and audit.

### **2. Reproducibility**
All paths and settings live in `src/config.py`.  
Scripts in `/scripts` ensure deterministic, repeatable runs.

### **3. Extensibility**
You can add:

- new features  
- new targets  
- new models  
- new evaluation metrics  

…without touching the rest of the pipeline.