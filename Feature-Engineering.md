Feature engineering is one of the most important components of this project.  
It transforms the cleaned NVDA time series into a rich set of predictive signals that capture momentum, volatility, trend strength, and market structure.

All feature logic lives in:

```
src/features.py
```

The design follows a **modular, indicator‑based architecture**, making it easy to add, remove, or modify features without touching the rest of the pipeline.

---

## **🎯 Purpose of Feature Engineering**

The goal is to convert raw price and return data into **informative predictors** that help machine learning models understand:

- short‑term momentum  
- medium‑term trends  
- volatility regimes  
- overbought/oversold conditions  
- mean‑reversion behavior  
- price position within recent ranges  

These engineered features form the input matrix `X` used by all models.

---

# **📚 Feature Categories**

Below is a breakdown of all feature families implemented in the project.

---

## **1. Lagged Returns**

Lagged returns capture **autocorrelation** and **short‑term momentum**.

```python
df = lagged(df, "ret", [1, 5, 10, 20])
```

This produces:

- `ret_lag1`
- `ret_lag5`
- `ret_lag10`
- `ret_lag20`

These are essential for both linear and nonlinear models.

---

## **2. Rolling Statistics**

Rolling windows capture **local trends** and **volatility regimes**.

```python
df = rolling(df, "ret", [5, 10, 20])
```

For each window, the pipeline computes:

- rolling mean  
- rolling standard deviation (volatility)  

Example features:

- `ret_mean5`, `ret_vol5`  
- `ret_mean10`, `ret_vol10`  
- `ret_mean20`, `ret_vol20`  

These help models understand whether the market is trending or choppy.

---

## **3. RSI (Relative Strength Index)**

RSI measures **momentum strength** and **overbought/oversold conditions**.

```python
df = rsi(df, "Close")
```

Produces:

- `rsi`

This is a widely used technical indicator in trading systems.

---

## **4. MACD (Moving Average Convergence Divergence)**

MACD captures **trend direction** and **momentum shifts**.

```python
df = macd(df, "Close")
```

Produces:

- `macd`
- `macd_signal`

These help models detect turning points.

---

## **5. Stochastic Oscillator**

The stochastic oscillator measures **price position within recent highs/lows**.

```python
df = stoch(df)
```

Produces:

- `stoch_k`
- `stoch_d`

Useful for identifying exhaustion points and reversals.

---

# **🧩 Combined Feature Builder**

All feature functions are combined in:

```python
def build_features(df):
    df = lagged(df, "ret", [1,5,10,20])
    df = rolling(df, "ret", [5,10,20])
    df = rsi(df, "Close")
    df = macd(df, "Close")
    df = stoch(df)
    return df.dropna()
```

This ensures:

- consistent ordering  
- no missing values  
- aligned timestamps  

---

# **📁 Output**

The feature pipeline produces:

```
data/processed/nvda_features.csv
```

This file contains the full feature matrix used by:

- `src/train.py`
- `src/evaluate.py`
- `src/models/*`

---

# **🧠 Design Principles**

### **1. Modularity**
Each indicator is its own function.  
Adding a new feature is as simple as writing a new function and calling it in `build_features()`.

### **2. Interpretability**
All features are transparent and widely used in quantitative finance.

### **3. Extensibility**
You can easily add:

- Bollinger Bands  
- ATR  
- Volume‑based features  
- Seasonality features  
- Macro indicators  