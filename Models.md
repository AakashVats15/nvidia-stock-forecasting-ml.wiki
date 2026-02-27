The **Models** module defines the full suite of forecasting models used in the NVIDIA Stock Forecasting project.  
Each model family is isolated in its own file under:

```
src/models/
```

This modular structure mirrors real quant‑research workflows, where different model classes can be developed, tested, and compared independently.

The training logic is unified through:

```
src/train.py
```

which ensures consistent preprocessing, evaluation, and model saving.

---

# **🎯 Purpose of the Models Module**

The goal of the models subsystem is to provide:

- a **diverse set of forecasting approaches**  
- a **clean, unified interface** for training  
- an **extensible architecture** for adding new models  
- a **fair comparison** across linear, nonlinear, and time‑series methods  

This allows you to benchmark multiple model families on the same feature and target set.

---

# **📚 Model Families**

Below is a breakdown of all model groups included in the project.

---

## **1. Linear Models**

File:  
```
src/models/linear_models.py
```

Includes:

- **Linear Regression**
- **Ridge Regression**
- **Lasso Regression**
- **ElasticNet**

These models serve as strong baselines due to their:

- interpretability  
- low variance  
- robustness to noise  
- suitability for high‑dimensional features  

Linear models are often used as the first benchmark in financial ML.

---

## **2. Tree‑Based Models**

File:  
```
src/models/tree_models.py
```

Includes:

- **RandomForestRegressor**
- **GradientBoostingRegressor**

Tree‑based models capture:

- nonlinear interactions  
- threshold effects  
- regime‑dependent behavior  

They often outperform linear models when the feature set contains nonlinear structure.

---

## **3. ARIMA (Classical Time‑Series Models)**

File:  
```
src/models/arima_models.py
```

Includes:

- **ARIMA(p, d, q)** baseline

ARIMA provides:

- a classical statistical benchmark  
- a purely time‑series‑driven forecast  
- a contrast to ML‑based approaches  

This helps evaluate whether machine learning adds value beyond traditional methods.

---

## **4. LSTM (Deep Learning Model)**

File:  
```
src/models/lstm_model.py
```

Includes:

- **LSTMRegressor** (optional)

LSTMs are designed for:

- sequence modeling  
- long‑range dependencies  
- nonlinear temporal patterns  

This model is modular and can be enabled or extended as needed.

---

# **🧠 Unified Training Interface**

All models are trained through:

```
src/train.py
```

This script:

- loads features and targets  
- splits train/test sets  
- trains each model  
- saves fitted models to disk  
- logs training metadata  

This ensures **consistent evaluation** across all model families.

---

# **📁 Model Outputs**

Trained models are saved to:

```
models/
```

Typically as `.pkl` files (for sklearn models) or PyTorch checkpoints (for LSTM).

---

# **🧩 Extensibility**

Adding a new model is simple:

1. Create a new file under `src/models/`  
2. Implement a class or function that returns a model instance  
3. Register it in `src/config.py`  
4. The training script will automatically pick it up  

This design allows you to experiment with:

- XGBoost  
- LightGBM  
- Prophet  
- Transformers  
- Hybrid statistical‑ML models  