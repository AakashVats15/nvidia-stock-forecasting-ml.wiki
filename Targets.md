Targets define **what the model is trying to predict**.  
In a forecasting pipeline, targets are just as important as features — they determine the learning objective, the model family, and the evaluation strategy.

All target‑generation logic lives in:

```
src/targets.py
```

This module converts the cleaned NVDA return series into **supervised learning labels** for regression and classification tasks.

---

# **🎯 Purpose of Target Construction**

The goal of the target pipeline is to create **aligned, forward‑looking labels** that allow models to learn patterns in past data and predict future outcomes.

This project supports three core forecasting tasks:

1. **Next‑day return prediction** (regression)  
2. **5‑day cumulative return prediction** (regression)  
3. **Direction prediction** (classification: up/down)  

These targets cover both **continuous** and **binary** forecasting problems, enabling a broad model comparison.

---

# **📚 Target Definitions**

Below are the targets implemented in the project.

---

## **1. Next‑Day Return (Regression)**

Predicts the return for the next trading day.

```python
df["target_ret_1d"] = df["ret"].shift(-1)
```

This is the most common baseline in financial ML.

---

## **2. 5‑Day Cumulative Return (Regression)**

Predicts the sum of returns over the next 5 days.

```python
df["target_sumret_5d"] = df["ret"].rolling(5).sum().shift(-4)
```

This target captures **medium‑term momentum** and is useful for models that benefit from smoother signals.

---

## **3. Direction (Classification)**

Binary label indicating whether the next day’s return is positive.

```python
df["target_dir"] = (df["ret"].shift(-1) > 0).astype(int)
```

This enables classification models such as:

- Logistic Regression  
- Random Forest Classifier  
- Gradient Boosting Classifier  

It is also useful for evaluating **directional accuracy**, a key metric in trading systems.

---

# **🧩 Combined Target Builder**

All target functions are combined in:

```python
def build_targets(df):
    df = next_return(df)
    df = next_sum_return(df)
    df = direction(df)
    return df.dropna()
```

This ensures:

- all targets are aligned  
- no missing values remain  
- timestamps match the feature matrix  

---

# **📁 Output**

The target pipeline produces:

```
data/processed/nvda_targets.csv
```

This file contains all supervised learning labels aligned with the feature matrix.

---

# **🧠 Design Principles**

### **1. Forward‑Looking Labels**
All targets use `.shift(-horizon)` to avoid look‑ahead bias.

### **2. Multiple Horizons**
Short‑term and medium‑term targets allow comparing model behavior across time scales.

### **3. Regression + Classification**
The pipeline supports both continuous and binary prediction tasks.

### **4. Extensibility**
You can easily add:

- volatility forecasts  
- drawdown predictions  
- regime classification  
- multi‑step returns  
- risk‑adjusted targets  