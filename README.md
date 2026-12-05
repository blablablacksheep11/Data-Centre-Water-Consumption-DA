# Data Mining for Real-World Sustainable Development Problems: Data Centre Water Consumption in Malaysia

## 📖 Project Overview

Malaysia's rapid expansion in the digital economy has driven a surge in digital infrastructure, particularly data centres. Because data centres require substantial water volumes for cooling systems and operations (averaging ~1.7 million litres per day per facility), evaluating the sustainability of local water resources is critical.

This data mining project investigates historical water supply, domestic/non-domestic water consumption, population growth, and data centre development across **14 Malaysian states and federal territories from 2008 to 2022**. Aligned with **United Nations Sustainable Development Goal 6 (SDG 6: Clean Water and Sanitation)**, this study uses supervised and unsupervised machine learning techniques to identify states facing potential water-resource pressure and forecast future non-domestic water demand.

### 🎯 Objectives

1. **Historical Trend Analysis:** Analyse historical water supply and consumption patterns across Malaysian states alongside population and data centre growth.
2. **State-Level Comparison:** Compare states based on their water-resource capacities and infrastructure development.
3. **Profile Clustering:** Group Malaysian states according to similar water-resource pressure profiles using **K-Means Clustering** and **PCA**.
4. **Demand Forecasting:** Forecast upcoming non-domestic water consumption under increasing data centre growth using **Regression** models.

## 📊 Datasets & Data Sources

Five distinct datasets were integrated into a master dataset (`210 records x 10 attributes`) covering 2008–2022:

| Dataset | Metric | Source / Original Provider |
| :--- | :--- | :--- |
| **Water Production by State** | Millions of Litres per Day (MLD) | OpenDOSM / SPAN |
| **Water Consumption by State & Sector** | Domestic & Non-Domestic (MLD) | OpenDOSM / SPAN |
| **Water Consumption per Capita** | Litres per Capita per Day (LCD) | Ministry of Economy / SPAN Annual Report |
| **Population by State** | Thousands of People (`'000`) | OpenDOSM / DOSM |
| **Data Centre Quantity by State** | Facility Count | Data Center Map |

> **Note on Geographical Aggregation:** In accordance with SPAN/DOSM water reporting standards, data for **W.P. Kuala Lumpur** and **W.P. Putrajaya** (as well as Cyberjaya) are subsumed under **Selangor**.

## 🛠️ Methodology & Pipeline

### 1. Data Preparation & Cleaning
* **Standardisation:** Aligned date formats (`datetime64`), converted discrete counts to nullable integers (`Int64`), and aggregated KL & Putrajaya population figures into Selangor.
* **Outlier Inspection:** Evaluated using the Interquartile Range (`IQR = Q3 - Q1`) method. High values in Selangor were retained as true reflections of combined metropolitan demand rather than errors.
* **Missing Value Imputation:**
  * *Data Centre Quantity (2018 missing across all states):* Handled using **Last Observation Carried Forward (LOCF)** based on EDA trend stability.
  * *Water Consumption per Capita (2018–2021 missing):* Handled via **Linear Interpolation** for states with 2022 endpoints, and **Historical Mean Imputation** for Sabah and Sarawak.
* **Feature Engineering:** Created `Previous_non-domestic_water_consumption (MLD)` (lag feature) and `Data_centre_YoY_growth (%)`.

### 2. Machine Learning Approaches
* **Supervised Learning (Forecasting):**
  * Compared **Linear Regression**, **Ridge Regression** (`alpha=1`), and **Random Forest Regression** (`n_estimators=500`, `random_state=42`).
  * Evaluated using **Expanding-Window Time Series Cross-Validation** (2015–2022) with **MAE**, **RMSE**, and **R²** metrics to prevent data leakage.
* **Unsupervised Learning (State Profiling):**
  * Applied **K-Means Clustering** (`n_init=20`) on standardized 2022 state metrics (`Non-Domestic Water Consumption`, `Data Centre Quantity`, `Water Consumption per Capita`, and `Data Centre YoY Growth`).
  * Validated optimal cluster count (`K = 3`) using the **Elbow Method (Inertia)** and **Silhouette Score**, followed by **Principal Component Analysis (PCA)** for 2D visualization.

## 🔍 Key Findings & Results

### 1. Exploratory Data Analysis (EDA)
* **Consumption Share:** Nationally, domestic consumption accounts for **61.8%** of total water usage, while non-domestic (industrial/commercial) accounts for **38.2%**, though non-domestic demand grew faster (+55% from 2008 to 2022).
* **Geographical Concentration:** Data centre development is heavily concentrated in **Selangor** (growing from 2 facilities in 2008 to 26 in 2022), followed distantly by **Johor** (3 facilities by 2022).

### 2. Supervised Learning: Demand Forecasting
* **Model Selection:** **Random Forest Regression** was selected as the final forecasting model. While Linear and Ridge models had slightly lower error rates in stable years, Random Forest demonstrated superior resilience against external anomalies (such as the 2020 COVID-19 industrial slowdown) and achieved an **R² of 0.997** on the 2022 forecast.
* **Feature Importance:**
  1. `Previous Non-Domestic Water Consumption`: **37%**
  2. `Population`: **21%**
  3. `Data Centre Quantity`: **20%**
  4. `State (One-Hot Encoded)`: **19%**
* **Water Supply Capacity:** Forecasted 2022 total water demand remains below state water production capacities nationwide. However, **Perlis** and **W.P. Labuan** exhibit the narrowest production surpluses, making them vulnerable to future industrial spikes.

### 3. Unsupervised Learning: State Clusters (K = 3)
PCA retained **96.86%** of total variance across two components (`PC1: 72.5%`, `PC2: 24.4%`), segmenting Malaysia into three distinct profiles:
* **Cluster 0 (Moderate Demand, High Per-Capita Use):** *Pulau Pinang, Perlis, Perak, Kedah, Negeri Sembilan, Terengganu, Pahang, Melaka, Johor, W.P. Labuan.* Characterized by low data centre counts (avg. 0.7) and high individual water consumption (~249 LCD).
* **Cluster 1 (High Infrastructure & Industrial Hub):** *Selangor (incl. KL & Putrajaya).* Characterized by high data centre concentration (26 facilities), high YoY growth, and massive non-domestic demand (1,350 MLD).
* **Cluster 2 (Low Data Centre Presence, Low Per-Capita Use):** *Sarawak, Sabah, Kelantan.* Characterized by zero recorded data centres in the dataset and lower per-capita water consumption (~122.7 LCD).

## 💡 Recommendations & Future Work

* **Targeted Infrastructure Investment:** Prioritize water supply upgrades in **Perlis** and **W.P. Labuan** before approving major data centre expansions.
* **Water Efficiency Mandates:** Encourage data centre operators in high-density hubs (Selangor and Johor) to adopt closed-loop cooling systems and treated wastewater recycling.
* **Future Enhancements:** Incorporate post-2022 data (2023–2026) to capture Johor's recent hyperscale data centre boom, account for Non-Revenue Water (NRW) / pipe leakage rates, and track facility-specific Power/Water Usage Effectiveness (PUE/WUE).
