🚀 NYC Apartment Cost Predictor — Renovation Cost Estimation using Machine Learning  

This project presents a complete data science workflow for predicting apartment renovation costs across New York City.  
Using real-world building permit data, the model estimates the **Initial Cost** of renovation projects based on zoning, borough, and construction attributes.  

The objective is to understand cost patterns across the city, identify key cost-driving factors, and predict future renovation costs using advanced regression techniques.  

---

📘 Project Overview  

The analysis covers the end-to-end stages of a practical data science pipeline:  

**1️⃣ Data Loading and Cleaning** — reading and inspecting NYC apartment permit data.  
**2️⃣ Exploratory Data Analysis (EDA)** — studying cost distributions, zoning effects, and time trends.  
**3️⃣ Feature Engineering** — creating time-based features (year, month, quarter) and zero indicators for area-based columns.  
**4️⃣ Outlier Handling & Scaling** — trimming extreme values and applying log transformations for model stability.  
**5️⃣ Model Building** — training multiple regression models with hyperparameter tuning.  
**6️⃣ Explainability** — using SHAP values and feature importances to interpret model decisions.  
**7️⃣ Visualization Dashboards** — creating cohesive dashboards for comparative analysis.  

The project was developed in a Jupyter environment using Python and open-source machine learning libraries.  

---

📂 Dataset  

This analysis uses a cleaned version of NYC **apartment cost and permit dataset**, containing building permit details, zoning information, and estimated renovation costs.  

| Column | Description |
|---------|--------------|
| Borough | NYC borough name (e.g., Manhattan, Brooklyn) |
| Job Type | Building job type classification (A1, A2, A3) |
| Community - Board | Administrative district identifier |
| Fully Permitted | Permit approval date |
| Zoning Dist1 | Primary zoning district |
| Proposed Zoning Sqft | Proposed construction area |
| Enlargement SQ Footage | Area of enlargement or modification |
| Initial Cost | Target variable — renovation cost (USD) |

After cleaning and de-duplication, approximately **9,800** valid records remained for analysis.

---

🧠 Key Analyses & Features  

### 1️⃣ Exploratory Data Analysis (EDA)  
- Examined cost distributions and ECDF plots.  
- Analyzed renovation costs by **borough** and **job type** using violin and box plots.  
- Investigated temporal trends in costs using **median + IQR ribbons** across years.  
- Built three 2×2 EDA dashboards covering distributions, time patterns, and categorical comparisons.  

### 2️⃣ Feature Engineering  
- Extracted `Year`, `Month`, and `Quarter` from permit dates.  
- Imputed missing `Year` values using grouped median (`Borough × Job Type`).  
- Added zero-indicator binary features for square footage variables.  
- Removed ID-like and sparse columns.  

### 3️⃣ Outlier & Transformation Handling  
- Applied **winsorization** (1st–99th percentile) to limit extreme cost values.  
- Used **log1p** transformation for numerical stability during training.  

### 4️⃣ Model Building & Validation  
- Built a unified **scikit-learn Pipeline** using:
  - `ColumnTransformer` for preprocessing  
  - `SimpleImputer` for missing value handling  
  - `OneHotEncoder` for categorical encoding  

- Compared 3 regression models:
  - **Ridge Regression** (α = 10)  
  - **Random Forest Regressor** (max_depth = None, leaf = 5)  
  - **Gradient Boosting Regressor** (learning_rate = 0.05, depth = 2)  

✅ **Best Model:** `Gradient Boosting Regressor`  
**Best CV MAE (log scale):** 0.2011  

---

📊 Model Evaluation  

Performed chronological holdout testing using the most recent 20% of data.  

| Metric | Value |
|---------|--------|
| **MAE ($)** | 11,692 |
| **RMSE ($)** | 13,865 |
| **R²** | -0.037 |

### Evaluation Dashboard (2×2):  
- Predicted vs True  
- Residuals vs Predicted  
- Residuals Histogram  
- Residuals QQ-Plot  

These diagnostics provided a clear view of prediction bias, spread, and normality of residuals.  

---

🔍 Feature Importance & Explainability  

- Extracted **top 15 features** influencing renovation cost predictions.  
- Key drivers included:
  - Lot number  
  - Permit year and quarter  
  - Community board  
  - Borough and zoning district codes  

- Used **SHAP summary plots** to visualize individual feature contributions and directional impacts.  

---

📈 Visualizations  

All EDA and model analysis visuals are designed in cohesive 2×2 dashboards for easy comparison:  
- Distribution and ECDF plots  
- Violin + Box comparison by category  
- Time trend ribbon charts  
- Scatter and residual analysis plots  

All plots were built with **Matplotlib** and **Seaborn**, ensuring clean aesthetics and interpretability.  

---

⚙️ Tools & Libraries Used  

- **Python 3.11**  
- **Pandas** — data manipulation and cleaning  
- **NumPy** — numerical computation  
- **Matplotlib / Seaborn** — visualization  
- **Scikit-learn** — preprocessing, modeling, pipelines  
- **SHAP** — explainable AI visualizations  
- **Joblib** — model serialization  

All dependencies are listed in `requirements.txt` for easy installation.  

---

🔮 Results & Observations  

- The model identifies consistent renovation cost patterns across boroughs.  
- **Community Board** and **Lot** characteristics significantly affect cost estimates.  
- Time-based factors like **Year** and **PermitQuarter** show moderate cost variation trends.  
- The explainability layer reveals logical cost drivers aligned with zoning and project scale.  

While the Gradient Boosting model provides robust interpretability, prediction variance suggests potential external cost drivers (like materials, contractors, or inflation) not captured in the dataset.  

---

🚀 Future Improvements  

This project can be enhanced with:  

🧠 **Advanced Models** — Try XGBoost, LightGBM, or CatBoost for better categorical learning.  
🏙️ **Geospatial Features** — Add latitude/longitude and district-level cost indices.  
📅 **Temporal Awareness** — Include seasonality or inflation adjustment factors.  
📊 **Interactive Dashboards** — Use Plotly Dash or Streamlit for dynamic exploration.  
💬 **Natural Language Processing** — Extract renovation type insights from job descriptions.  
📈 **Regular Retraining Pipeline** — Update models periodically as new permits are filed.  

---

👩‍💻 Author  

**Khushi Sharma**  
Data Science Enthusiast | Data Analytics Enthusiast  

Developed as a Python-based data science project exploring real-world cost prediction, statistical modeling, and explainable AI.  
