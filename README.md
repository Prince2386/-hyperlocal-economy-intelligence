# 🏙️ Hyperlocal Economy Intelligence System

An end-to-end Exploratory Data Analysis (EDA), feature engineering, and interactive decision-support platform for evaluating hyperlocal commercial & business investment opportunities across **200 locations** in **12 cities** across the Punjab–Haryana–Himachal region.

![Executive Dashboard](outputs/final_dashboard.png)

---

## 📌 Project Overview

Choosing where to open a retail shop, restaurant, clinic, or commercial venture requires balancing footfall, rent, infrastructure, competition, and market growth. This project transforms raw hyperlocal survey and market data into actionable intelligence through:

1. **Data Cleaning & Statistical EDA Pipeline** (`notebooks/eda_analysis.ipynb`) — Cleans messy numeric/date formats, imputes missing values, treats extreme outliers, and validates segment differences statistically.
2. **Composite Scoring & Risk-Return Modeling** — Engineers normalized `0–100` sub-scores into a weighted **Economic Health Score**, **Risk Score**, **Expected Return**, and rule-based **Business Recommender**.
3. **Interactive 5-Page Web Dashboard** (`app.py`) — Built with **Streamlit** and **Plotly** for live filtering, correlation exploration, risk-return screening, and ROI payback estimation.
4. **Automated Stakeholder Deliverables** (`outputs/`) — Exports a multi-sheet Excel workbook, JSON metrics summary, and a 9-panel executive summary dashboard.

---

## 🗂️ Repository Structure

```text
hyperlocal-economy-intelligence/
├── app.py                                  # 5-page interactive Streamlit dashboard
├── test_app.py                             # Initial Streamlit prototype script
├── requirements.txt                        # Core web app dependencies
├── hyperlocal_economy_processed.csv        # Processed dataset (200 rows × 54 columns)
├── data/
│   ├── hyperlocal_economy_data (1).csv     # Raw hyperlocal dataset (200 rows × 35 columns)
│   └── hyperlocal_economy_processed.csv    # Processed dataset copy
├── notebooks/
│   └── eda_analysis.ipynb                  # Full cleaning, EDA, scoring & export notebook
└── outputs/
    ├── final_dashboard.png                 # 9-panel executive visual summary
    ├── investment_recommendations.xlsx     # Multi-sheet Excel report (Top 50, City Summary, Risk Areas)
    ├── dashboard_data.json                 # Summary KPIs & Top 10 locations JSON
    └── executive_summary.txt               # Summary output file
```

---

## 🛠️ Tech Stack

- **Data Processing & Analysis:** `Python`, `pandas`, `numpy`
- **Imputation & Statistical Testing:** `scikit-learn` (`KNNImputer`), `scipy.stats` (One-Way ANOVA `f_oneway`, Chi-Square `chi2_contingency`, `winsorize`), `statsmodels` (OLS trendlines)
- **Visualization & Interactive UI:** `Streamlit`, `Plotly` (`express`, `graph_objects`), `Matplotlib`, `Seaborn`
- **Reporting & Exports:** `openpyxl`, `json`

---

## ⚙️ Methodology & Pipeline

### 1. Data Cleaning & Preprocessing
- **Format Normalization:** Stripped currency/text artifacts (`Rs`, `/-`, `~`, `shops`, whitespace) and coerced dirty string columns (`avg_transaction_value`, `vacant_shops`, `pedestrian_count_15min`, `property_price_sqft`) to numeric; standardized mixed-format dates (`last_survey_date`).
- **Missing Value Imputation:**
  - Categorical columns (`footfall_intensity`, `business_growth`, `parking_availability`, `main_issue`) filled via mode imputation.
  - Correlated traffic & transaction metrics (`pedestrian_count_15min`, `vehicle_count_15min`, `avg_daily_customers`, `avg_transaction_value`) imputed using **`KNNImputer(n_neighbors=5)`**.
- **Outlier Treatment:** Detected IQR outliers and applied **Winsorization** (`limits=[0.05, 0.05]`) on `monthly_rent` and `property_price_sqft`.

### 2. Feature Engineering & Economic Health Score
All sub-indicators are scaled to `0–100` and combined into a weighted **Economic Health Score**:

| Component | Weight |
| :--- | :---: |
| `business_density_score` (retail shops, restaurants, banks/ATMs) | 20% |
| `footfall_score` (pedestrian + 0.5 × vehicle count) | 18% |
| `growth_momentum_score` (Growing / Stable / Declining) | 15% |
| `infrastructure_score` (road condition, street lighting, cleanliness) | 15% |
| `property_value_score` (property price per sq. ft.) | 12% |
| `digital_presence_score` (Google rating) | 10% |
| `competition_score` (inverse competition level) | 10% |

Locations are categorized into:
- **High Potential** (`score >= 70`): **34 areas (17.0%)**
- **Moderate Potential** (`40 <= score < 70`): **115 areas (57.5%)**
- **Low Potential** (`score < 40`): **51 areas (25.5%)**

Additional derived metrics include:
- **`risk_score`**: Weighted combination of `vacancy_rate` (40%), infrastructure deficit (30%), and un-occupied capacity (30%).
- **`expected_return`**: `0.6 × economic_health_score + 0.4 × property_value_score`.
- **`recommended_business`**: Rule-based business format suggestions tailored to score tier, `area_type`, and `locality_type`.

---

## 📊 Key Findings

- **Coverage:** **200 locations** across **12 cities** (`Ambala`, `Amritsar`, `Chandigarh`, `Jalandhar`, `Karnal`, `Ludhiana`, `Mohali`, `Panchkula`, `Patiala`, `Shimla`, `Solan`, `Zirakpur`) with an overall average Economic Health Score of **55.61**.
- **Top Cities by Mean Health Score:** **Ambala (63.90)**, **Patiala (60.23)**, **Zirakpur (59.60)**, **Mohali (58.89)**, and **Panchkula (57.31)**.
- **Top-Ranked Location:** **Dera Bassi Industrial Zone 2, Mohali** (**90.75**), followed by **Sector 20, Patiala** (**88.78**) and **Patran Zone 2, Ambala** (**87.37**).
- **Strongest Market Drivers:**
  - Monthly Rent ↔ Property Price/sqft: **$r = 0.913$**
  - Pedestrian Footfall (15 min) ↔ Economic Health Score: **$r = 0.881$**
  - Monthly Rent ↔ Economic Health Score: **$r = 0.828$**

---

## 🖥️ Streamlit Dashboard Pages (`app.py`)

1. **🏠 Overview** — KPI metric cards (Total Locations, Avg Health Score, High Potential Areas, Top City), score histogram, investment category split, and Top 10 bar chart.
2. **📊 Data Explorer** — Live area search, multi-column sorting, custom column selector, descriptive/null summaries, and filtered CSV download.
3. **🎯 Investment Finder** — Multi-constraint screening by monthly rent budget, minimum health score, growth status, footfall, city, locality type, and max risk score.
4. **📈 Analytics** — Interactive correlation heatmap + scatter plots with OLS trendlines, city-level comparison table, and Risk-Return quadrant matrix highlighting low-risk / high-return opportunities.
5. **💼 Business Recommender** — Filters locations against operating rent budget and priority (*High Footfall*, *Low Rent*, or *Balanced*) and computes estimated monthly revenue and ROI payback period.

---

## 🚀 Getting Started

### 1. Clone the repository & create a virtual environment
```bash
git clone https://github.com/Prince2386/-hyperlocal-economy-intelligence.git
cd -hyperlocal-economy-intelligence
python3 -m venv .venv
source .venv/bin/activate   # On Windows: .venv\Scripts\activate
```

### 2. Install dependencies
```bash
pip install -r requirements.txt
```
*(To re-run `notebooks/eda_analysis.ipynb`, also install `scikit-learn`, `scipy`, `matplotlib`, `seaborn`, and `jupyter`.)*

### 3. Launch the Streamlit app
```bash
streamlit run app.py
```

---

## 📄 Outputs

- **`outputs/investment_recommendations.xlsx`** — 3-sheet Excel workbook (`Top_50_Areas`, `City_Summary`, `Risk_Areas`)
- **`outputs/dashboard_data.json`** — Summary statistics and Top 10 locations
- **`outputs/final_dashboard.png`** — High-resolution 9-panel Matplotlib executive summary
