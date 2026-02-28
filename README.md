# ⚡ VoltVision: Electric Load Forecasting & Analytics

VoltVision is a comprehensive data mining and machine learning platform designed to analysis and forecast hourly electricity demand across ten major U.S. cities. It combines robust predictive modeling with interactive visualizations to provide actionable insights into energy consumption patterns.

---

## 🚀 Key Features

### 📊 Advanced Data Mining
- **Unified Analytics**: Seamlessly merges consumption and weather data (Temp, Humidity, Wind Speed) from multiple sources.
- **Pattern Clustering**: Employs **K-Means**, **DBSCAN**, and **Hierarchical Clustering** to segment consumption behavior (e.g., "high-demand heatwaves" vs. "baseline nights").
- **Anomaly Detection**: Uses **Isolation Forests** and **IQR-based statistical methods** to identify demand spikes and sensor faults.

### 🔮 Predictive Forecasting
- **Ensemble Intelligence**: Integrated multi-model forecasting engine featuring:
  - **Tree-based Methods**: Random Forest, XGBoost (with GridSearch hyperparameter tuning).
  - **Sequential Learning**: LSTM-based Neural Networks for temporal dependency capture.
  - **Time Series Statistics**: ARIMA/SARIMA models for baseline performance.
- **Accuracy Benchmarking**: Rigorous evaluation using MAE, RMSE, and MAPE against naive baselines.

### 🖥️ Interactive Dashboard
- **Real-Time Forecasting**: Flask-powered interface for selecting cities and date ranges.
- **Dynamic Visuals**: interactive PCA scatter plots for clusters and time-series demand charts.
- **Model Controls**: On-the-fly adjustment of hyperparameters (e.g., cluster count $k$, forecasting window).

---

## 🏗️ Project Structure

```bash
├── data/               # Raw and cleaned hourly datasets (CSV/JSON)
├── notebooks/          # Exploratory Analysis, Clustering, and Model Training
├── models/             # Serialized model binaries and scalers
├── src/                # Core Flask backend and prediction logic
├── web/                # Front-end templates and static assets (CSS/JS/Images)
├── docs/               # Technical project reports
└── README.md           # Project documentation
```

---

## 🛠️ Setup & Execution

### 1. Prerequisites
- Python 3.8+
- Dependencies: `pandas`, `scikit-learn`, `flask`, `xgboost`, `tensorflow`, `joblib`, `matplotlib`, `seaborn`.

### 2. Installation
Install the required packages:
```bash
pip install -r requirements.txt
```

### 3. Launching the Dashboard
> [!NOTE]
> **Large Model Files**: The primary model files (`rf.pkl`, `tuned_Rf.pkl`, and `arima_*.pkl`) are excluded from this repository due to GitHub's file size limits. You can generate these models by running the `notebooks/model_training.ipynb` notebook before launching the dashboard.

Navigate to the root directory and run the application:
```bash
python src/app.py
```
Access the interface at `http://127.0.0.1:5000`.

---

## 📄 License
This project is licensed under the MIT License.
