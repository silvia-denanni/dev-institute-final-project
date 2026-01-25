# dev-institute-final-project
Final Project for Developers Institute Bootcamp Tel Aviv: SEO Performance Analysis and Predictive Modeling for UrbanScape Apparel
# 🌐 SEO Performance Analysis & Predictive Modeling for UrbanScape Apparel

## 🚀 Project Overview

This project delivers a full-stack analysis of UrbanScape Apparel's Search Engine Optimization (SEO) performance and builds predictive models for key metrics such as **organic revenue**, **conversion rates**, and **organic traffic growth**.  
Using historical SEO data, it uncovers influential factors, non-linear relationships, and actionable insights to **optimize digital marketing strategy and drive business growth**.

***

## 📚 Table of Contents

- [Project Overview](#-project-overview)
- [Key Features & Analysis Steps](#-key-features--analysis-steps)
  - [Phase 1: Data Loading & Cleaning](#phase-1-data-loading--cleaning)
  - [Phase 2: Feature Engineering](#phase-2-feature-engineering)
  - [Phase 3: Exploratory Data Analysis & Outlier Analysis](#phase-3-exploratory-data-analysis--outlier-analysis)
  - [Phase 4: Statistical Analysis & Modeling](#phase-4-statistical-analysis--modeling)
  - [Phase 5: Machine Learning (Non-Linear Models)](#phase-5-machine-learning-non-linear-models)
  - [Phase 6: Database Management](#phase-6-database-management)
  - [Phase 7: Time-Series Modeling](#phase-7-time-series-modeling)
- [Key Findings & Actionable Insights](#-key-findings--actionable-insights)
  - [Outlier Analysis: Mobile Bounce Rate](#outlier-analysis-mobile-bounce-rate)
  - [Outlier Analysis: Revenue per Click & CTR](#outlier-analysis-revenue-per-click--ctr)
  - [Keyword Segmentation (Clustering)](#keyword-segmentation-clustering)
  - [Correlation Analysis](#correlation-analysis)
  - [Organic Revenue Prediction](#organic-revenue-prediction)
  - [Conversion Rate Prediction](#conversion-rate-prediction)
  - [Organic Traffic Growth Rate Prediction (Time Series)](#organic-traffic-growth-rate-prediction-time-series)
  - [Hypothesis Testing: Long-Tail vs. Primary Keywords](#hypothesis-testing-long-tail-vs-primary-keywords)
- [Technical Stack](#-technical-stack)
- [How to Run the Project](#-how-to-run-the-project)
- [Conclusion](#-conclusion)

***

## 🔍 Key Features & Analysis Steps

### Phase 1: Data Loading & Cleaning

- **Objective:** Ingest raw SEO performance data and ensure quality and consistency.  
- **Actions:**  
  - Loaded data from Excel.  
  - Checked for missing values and duplicates.  
  - Standardized categorical text (trimmed spaces, lowercased strings).

***

### Phase 2: Feature Engineering

- **Objective:** Create meaningful metrics to boost analytical depth and model performance.  
- **Actions:**  
  - Extracted `Year`, `Month`, `Quarter` from `Date`.  
  - Built `CTR` (Clicks / Impressions).  
  - Created `Revenue_per_Click` to capture revenue efficiency.  
  - Defined `Bounce_Rate_Mobile_vs_Overall` for mobile-specific issues.  
  - Added `Conversion_per_Impression` to link impressions to conversions.  
  - Computed `Bounce_Rate_per_Page_Load_Time` to connect UX and behavior.  
  - Converted percentage columns to decimal format.

***

### Phase 3: Exploratory Data Analysis & Outlier Analysis

- **Objective:** Understand distributions, relationships, and anomalies that indicate optimization opportunities.  
- **Actions:**  
  - Ran descriptive stats for key SEO metrics.  
  - Used IQR-based outlier detection on `Bounce_Rate_Mobile_vs_Overall`.  
  - Profiled outliers by keyword, location, media type, landing page, page speed, and technical errors.  
  - Identified outliers in `Revenue_per_Click` and `CTR`.  
  - Visualized top/bottom keyword performance (primary vs long-tail, organic vs referral).

***

### Phase 4: Statistical Analysis & Modeling

- **Objective:** Quantify relationships and test strategic SEO hypotheses.  
- **Actions:**  
  - Built correlation matrices for drivers vs. outcomes (`Organic_Traffic`, `Conversion_Rate (%)`, `Organic_Revenue ($)`, `CTR`).  
  - Tested differences in `Revenue_per_Click` and `Organic_Revenue ($)` between:  
    - High-intent long-tail keywords in moderate positions vs.  
    - Broad, lower-intent primary keywords in top positions.

***

### Phase 5: Machine Learning (Non-Linear Models)

- **Objective:** Predict key SEO outcomes and surface non-linear feature interactions.  
- **Actions:**  
  - Trained **Random Forest Regressors** for:  
    - `Organic_Revenue ($)`  
    - `Organic_Traffic_Growth_Rate (%)`  
    - `Conversion_Rate (%)`  
  - Evaluated with R², MAE, and MSE.  
  - Visualized feature importances for revenue and conversion models.  
  - Identified that a purely cross-sectional model for traffic growth underperforms → motivated time-series modeling.

***

### Phase 6: Database Management

- **Objective:** Persist processed SEO data for querying and integration.  
- **Actions:**  
  - Connected to an **SQLite** database via SQLAlchemy.  
  - Stored the processed DataFrame as `seo_performance_data`.  
  - Ran SQL-style aggregations on keywords, backlinks, traffic, and device metrics.

***

### Phase 7: Time-Series Modeling

- **Objective:** Model `Organic_Traffic_Growth_Rate (%)` using temporal structure.  
- **Actions:**  
  - Set `Date` as index and resampled `Organic_Traffic` to daily frequency.  
  - Visualized and decomposed the series (trend, seasonality, residuals).  
  - Engineered lag features, rolling stats, and calendar features (Year, Month, DayOfWeek).  
  - Trained a time-series Random Forest for growth rate.  
  - Compared actual vs predicted growth and analyzed feature importances.

***

## 📈 Key Findings & Actionable Insights

### Outlier Analysis: Mobile Bounce Rate

- **Finding:** High mobile bounce rates are concentrated around specific keywords (e.g., sustainable fashion themes), regions (UK, Germany, Australia, US, Canada), content types (Blog, Product, Video), and landing pages (Category, Blog, Product, Homepage). Page load time and technical errors were **not** significantly different for these outliers.  
- **Action:** Focus on **post-load UX** for those combinations—navigation, layout, mobile responsiveness, and content relevance. Pair this with qualitative user testing.

***

### Outlier Analysis: Revenue per Click & CTR

- **Finding:** A subset of observations shows exceptionally high `Revenue_per_Click` and `CTR`, often overlapping in terms of keywords, regions, and visually rich media (Shorts, Video, Image Galleries) on Product/Category/Home/Blog pages.  
- **Action:** Double down on these **high-value keyword–page–media combos**. Prioritize CRO and UX there to squeeze more value out of already-qualified traffic.

***

### Keyword Segmentation (Clustering)

- **Finding:** Four keyword clusters emerge:  
  1. **High performance, mid-ranking:** Core revenue drivers.  
  2. **High CTR, low impressions:** Efficient niches.  
  3. **Low engagement, low ranking:** High impressions, poor clicks.  
  4. **Moderate ranking, low clicks/revenue:** Visible but underperforming.  
- **Action:**  
  - **Cluster 0:** Maintain, test snippets, guard rankings.  
  - **Cluster 1:** Grow impressions via content expansion & links.  
  - **Cluster 2:** Work on rankings and SERP snippets.  
  - **Cluster 3:** Diagnose intent mismatch; de-prioritize if unfixable.

***

### Correlation Analysis

- **Finding:** Classic SEO metrics (`Backlinks`, `Domain_Authority`, `Page_Load_Time`, etc.) show **very weak linear correlations** with revenue, conversions, and CTR.  
  - `Organic_Revenue ($)` ↔ strongly tied to `Revenue_per_Click`.  
  - `Conversion_Rate (%)` ↔ strongly tied to `Conversion_per_Impression`.  
  - `CTR` ↔ positively correlated with `Conversion_per_Impression`, but moderately **negatively** correlated with `Impressions`.  
- **Action:** Avoid over-reliance on simple linear assumptions. Prioritize **value-per-click** and **targeted impressions** over raw volume.

***

### Organic Revenue Prediction

- **Model:** Random Forest (R² ≈ 1.00, MAE ≈ \$77).  
- **Drivers:**  
  - `Revenue_per_Click` (~78.8% importance)  
  - `Clicks` (~20.7% importance)  
- **Action:** Design strategy around **maximizing revenue per click** (CRO, pricing, landing page quality) combined with high-quality click acquisition.

***

### Conversion Rate Prediction

- **Model:** Random Forest (R² ≈ 1.00, MAE ≈ 0.00).  
- **Drivers:**  
  - `Conversion_per_Impression` (~76.6% importance)  
  - `Impressions` (~22.9% importance)  
- **Action:** Optimize the **journey from impression to conversion**—precise keyword targeting, compelling snippets, and highly relevant landing experiences.

***

### Organic Traffic Growth Rate Prediction (Time Series)

- **Model:** Time-series Random Forest (R² ≈ 0.93, MAE ≈ 0.03) vs. poor cross-sectional baseline (R² ≈ -0.02).  
- **Drivers:**  
  - Current `Organic_Traffic` (~50.9% importance)  
  - `Organic_Traffic_Lag_1D` (~43.9% importance)  
- **Action:** Implement **near real-time monitoring and short-term forecasting**. Traffic behaves in an autoregressive manner—today’s performance strongly shapes tomorrow’s.

***

### Hypothesis Testing: Long-Tail vs. Primary Keywords

- **Hypothesis:** Broad primary keywords in top positions outperform high-intent long-tail keywords (moderate positions) in `Revenue_per_Click` and `Organic_Revenue ($)`.  
- **Result:** Failed to reject the null for both metrics (P-values 0.575 and 0.789) → **no significant difference**.  
- **Action:** Don’t over-invest in broad primary keywords just for top rankings. A diversified portfolio of **high-intent long-tail keywords** can be equally profitable and potentially more cost-efficient.

***

## 🛠 Technical Stack

- **Language:** Python 🐍  
- **Libraries:**  
  - `pandas`, `numpy` – data wrangling & numerics  
  - `seaborn`, `matplotlib` – visualization  
  - `scikit-learn` – ML (RandomForestRegressor, StandardScaler, KMeans, train_test_split)  
  - `statsmodels` – time-series (seasonal_decompose)  
  - `scipy` – statistical tests (t-test)  
  - `sqlalchemy` – database connectivity (SQLite)

***

## ⚙️ How to Run the Project

1. **Clone the Repository**
   ```bash
   git clone https://github.com/silvia-denanni/dev-institute-final-project.git
   cd silvia-denanni/dev-institute-final-project
   ```
   
2. **Download the Dataset**
   - Download `UrbanScape Apparel SEO Performance Dataset 1.xlsx`.  

3. **Install Dependencies**
   It’s recommended to use a virtual environment:
   ```bash
   pip install pandas numpy seaborn matplotlib scikit-learn statsmodels scipy sqlalchemy
   ```
   (If a `requirements.txt` is available, use `pip install -r requirements.txt` instead.)

4. **Run the Notebook**
   - Open `seo_analysis_urbanscape_apparel.ipynb` in Jupyter Lab/Notebook or Google Colab.  
   - Execute all cells sequentially to reproduce the full analysis and models.

***

## ✅ Conclusion

This project provides a **data-driven blueprint** for understanding and optimizing UrbanScape Apparel’s SEO performance.  
By focusing on **value-centric metrics**, modeling **non-linear relationships**, and leveraging both **cross-sectional** and **time-series** approaches, it supports more informed decisions around:

- Which keywords and content to prioritize  
- How to grow high-quality traffic  
- How to maximize **revenue per click** and **conversion efficiency**

Ultimately, the work highlights that **user intent, content quality, and end-to-end experience** matter more than rankings alone—giving UrbanScape Apparel a strategic edge in organic growth. ✨
