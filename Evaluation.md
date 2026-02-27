The **Evaluation** module measures model performance, compares forecasting approaches, and produces standardized metrics and outputs.  
It ensures that every model — linear, tree‑based, ARIMA, or LSTM — is assessed consistently using the same data splits and metrics.

All evaluation logic lives in:

```
src/evaluate.py
```

This page explains how evaluation works, what metrics are used, and how results are stored and interpreted.

---

# **🎯 Purpose of the Evaluation Module**

The evaluation subsystem is designed to:

- provide **consistent, comparable metrics** across all models  
- support both **regression** and **classification** tasks  
- generate **reproducible results** for research and benchmarking  
- store outputs in a structured format for analysis and reporting  

This mirrors the workflow used in quant research teams, where model comparison is a core part of the research cycle.

---

# **📊 Metrics**

The project currently uses **Mean Absolute Error (MAE)** as the primary regression metric.

### **Mean Absolute Error (MAE)**  
A robust, scale‑preserving measure of forecast accuracy:

\[
MAE = \frac{1}{n} \sum |y_{\text{true}} - y_{\text{pred}}|
\]

MAE is preferred in financial forecasting because:

- it is less sensitive to outliers than RMSE  
- it directly measures average prediction error  
- it is easy to interpret in return units  

---

## **Additional Metrics (Optional Extensions)**

The evaluation module is designed to be easily extended with:

- **RMSE** (Root Mean Squared Error)  
- **MAPE** (Mean Absolute Percentage Error)  
- **R² Score**  
- **Directional Accuracy** (for classification targets)  
- **Hit Rate**  
- **Sharpe Ratio of predicted signals**  

These can be added by modifying `src/evaluate.py`.

---

# **🧪 Evaluation Workflow**

The evaluation process follows these steps:

### **1. Load trained models**
Models are loaded from disk (saved by `train.py`).

### **2. Load test data**
Features and targets are aligned and split into train/test sets.

### **3. Generate predictions**
Each model produces predictions on the test set.

### **4. Compute metrics**
MAE is computed for each model.

### **5. Store results**
Results are written to a structured CSV file.

---

# **📁 Output**

Evaluation results are saved to:

```
results/eval_results.csv
```

This file contains:

| model_name | metric | value |
|------------|--------|--------|
| LinearRegression | MAE | ... |
| RandomForest | MAE | ... |
| ARIMA | MAE | ... |
| LSTM | MAE | ... |

This makes it easy to:

- compare models  
- track improvements  
- generate plots  
- include results in reports or presentations  

---

# **📈 Plotting & Visualization**

Visual diagnostics live in:

```
src/plots.py
```

These include:

### **Prediction vs Actual Curves**
Shows how closely each model tracks the true returns.

### **Residual Plots**
Highlights bias, variance, and structural errors.

### **Cumulative Returns (Optional)**
Evaluates the performance of a trading strategy based on predictions.

These plots help interpret model behavior beyond raw metrics.

---

# **🧠 Design Principles**

### **1. Consistency**
All models are evaluated on the same test set with the same metrics.

### **2. Transparency**
Metrics and predictions are stored in simple CSV files.

### **3. Extensibility**
New metrics or evaluation methods can be added with minimal changes.

### **4. Reproducibility**
Evaluation is deterministic and script‑driven.