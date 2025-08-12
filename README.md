# 🌍 CO₂ Forecasting with SARIMAX & STL Decomposition

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-1.5.0%2B-yellow)](https://pandas.pydata.org/)
[![Statsmodels](https://img.shields.io/badge/Statsmodels-0.13%2B-green)](https://www.statsmodels.org/)
[![License](https://img.shields.io/badge/License-MIT-lightgrey)](LICENSE)

## 📌 Project Overview
This project is part of my internship, where the goal is to analyze historical **Mauna Loa CO₂ data**, forecast the next 24 months using **SARIMAX**, and interpret trends via **STL decomposition**.

The pipeline generates:
- **Publication-ready forecast plots** with 95% prediction intervals
- **Trend & seasonality decomposition charts**
- **Year-over-year (YoY) change analysis**
- **CSV exports** for integration into research reports

---

## 📊 Example Outputs

### 1️⃣ Combined Forecast + Trend/Seasonality
<img src="assets/fig_combo_pub.png" alt="Forecast & STL Decomposition" width="800"/>

### 2️⃣ Year-over-Year % Change
<img src="assets/fig_yoy_change.png" alt="YoY Change Chart" width="500"/>

---

## ⚙️ Workflow

1. **Load Dataset**  
   Uses NOAA's Mauna Loa CO₂ monthly measurements (`co2_mm_mlo.csv`).

2. **Preprocess Data**  
   - Handle missing values & anomalies  
   - Convert to monthly frequency  

3. **Model Fitting**  
   - Seasonal ARIMA (SARIMAX) with optimal parameters  
   - 24-month horizon forecast

4. **Decomposition**  
   - STL to separate **trend**, **seasonality**, and **residuals**

5. **Visualization**  
   - Matplotlib with professional styling  
   - Side-by-side forecast + decomposition  
   - YoY bar chart

6. **Export**  
   - Figures: `fig_combo_pub.png`, `fig_yoy_change.png`  
   - Data: `forecast_next_24m.csv`, `yoy_summary.csv`

---

## 🚀 How to Run

```bash
# Clone the repo
git clone https://github.com/your-username/co2-forecasting-sarimax.git
cd co2-forecasting-sarimax

# Install dependencies
pip install -r requirements.txt

# Run notebook in Colab or locally
jupyter notebook co2_forecasting.ipynb

