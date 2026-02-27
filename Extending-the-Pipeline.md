The NVIDIA Stock Forecasting project is intentionally designed to be **modular**, **config‑driven**, and **easy to extend**.  
Every component — data, features, targets, models, evaluation — is isolated behind clean interfaces, allowing you to add new functionality without modifying the core pipeline.

This page explains how to extend each part of the system safely and consistently.

---

# **🧱 Design Philosophy**

The pipeline follows three core principles:

### **1. Modularity**
Each subsystem lives in its own file or directory.  
You can add new components without touching existing ones.

### **2. Config‑Driven Architecture**
All paths, model registries, and settings live in:

```
src/config.py
```

This ensures reproducibility and prevents hard‑coded logic.

### **3. Extensibility**
The system is built to grow.  
You can add:

- new features  
- new targets  
- new models  
- new evaluation metrics  
- new scripts  
- new plots  

…with minimal friction.

---

# **📌 Extending Each Component**

Below are the recommended patterns for extending the pipeline.

---

# **1. Adding New Features**

All feature logic lives in:

```
src/features.py
```

### **Step 1 — Write a new feature function**

Example: Bollinger Bands

```python
def bollinger_bands(df, col="Close", window=20, num_std=2):
    ma = df[col].rolling(window).mean()
    sd = df[col].rolling(window).std()
    df["bb_upper"] = ma + num_std * sd
    df["bb_lower"] = ma - num_std * sd
    return df
```

### **Step 2 — Register it in `build_features()`**

```python
def build_features(df):
    ...
    df = bollinger_bands(df)
    return df.dropna()
```

That’s it — the new feature will automatically flow into training and evaluation.

---

# **2. Adding New Targets**

All target logic lives in:

```
src/targets.py
```

### **Step 1 — Write a new target function**

Example: Next‑day volatility

```python
def next_volatility(df, col="ret", window=5):
    df["target_vol"] = df[col].rolling(window).std().shift(-window)
    return df
```

### **Step 2 — Add it to `build_targets()`**

```python
def build_targets(df):
    ...
    df = next_volatility(df)
    return df.dropna()
```

---

# **3. Adding New Models**

Models live in:

```
src/models/
```

### **Step 1 — Create a new model file**

Example:

```
src/models/xgboost_model.py
```

Inside:

```python
from xgboost import XGBRegressor

def get_xgboost_model():
    return XGBRegressor(
        n_estimators=300,
        learning_rate=0.05,
        max_depth=4,
        subsample=0.8,
        colsample_bytree=0.8,
    )
```

### **Step 2 — Register it in `src/config.py`**

```python
MODEL_REGISTRY = {
    "linear": get_linear_model,
    "random_forest": get_rf_model,
    "xgboost": get_xgboost_model,
}
```

### **Step 3 — Train as usual**

```
python -m scripts.run_train_all
```

The training script automatically picks up the new model.

---

# **4. Adding New Evaluation Metrics**

Evaluation logic lives in:

```
src/evaluate.py
```

### **Step 1 — Write a new metric**

Example: RMSE

```python
def rmse(y_true, y_pred):
    return np.sqrt(np.mean((y_true - y_pred)**2))
```

### **Step 2 — Add it to the evaluation loop**

```python
metrics = {
    "mae": mae,
    "rmse": rmse,
}
```

### **Step 3 — Results appear automatically in `eval_results.csv`**

---

# **5. Adding New Plots**

Plotting logic lives in:

```
src/plots.py
```

### Example: Feature Importance Plot

```python
def plot_feature_importance(model, X):
    importances = model.feature_importances_
    ...
```

Plots can be saved to:

```
results/plots/
```

---

# **6. Adding New Scripts**

Scripts live in:

```
scripts/
```

You can add:

- `run_backtest.py`
- `run_predict_live.py`
- `run_feature_selection.py`
- `run_hyperopt.py`

Each script should follow the pattern:

```python
if __name__ == "__main__":
    run()
```

This keeps the project consistent and easy to automate.

---

# **🧠 Best Practices for Extending the Pipeline**

### **1. Keep modules isolated**
Never mix feature logic with model logic, or target logic with evaluation.

### **2. Use `config.py` for all paths and registries**
This keeps the system reproducible.

### **3. Avoid hard‑coding**
Everything should be parameterized or config‑driven.

### **4. Keep functions pure**
Each function should do one thing and return a modified DataFrame.

### **5. Document new components**
Add docstrings and update the Wiki when needed.

---

# **🚀 Summary**

The pipeline is built to scale.  
You can extend:

- features  
- targets  
- models  
- metrics  
- plots  
- scripts  

…with minimal friction and without breaking the existing architecture.

This modular design mirrors real quant‑research workflows and makes the project a strong showcase of engineering maturity.