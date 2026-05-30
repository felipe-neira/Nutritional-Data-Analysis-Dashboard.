# Nutritional Data Analysis & Interactive UI Dashboard

An End-to-End Exploratory Data Analysis (EDA) and interactive dashboard built to evaluate corporate nutritional data, isolate insights, and model macronutrient correlations. 

The project lifecycle covers raw data cleaning, VBA-optimized feature scaling, linear regression modeling, and user interface (UI) design for executive decision-making.

---

## 🎯 Project Objective & Hypothesis
The analysis was initiated to test a core nutritional hypothesis: 
> *Is there a direct, proportional correlation between an item's caloric density and its dietary fiber content?*

---

## 🛠️ Data Pipeline & Methodology

### 1. Data Cleaning & Transformation
* **Outlier Isolation:** Highly skewed distributions in the fiber variable (extreme values > 30g) were isolated and treated to avoid leverage effects in statistical trends.
* **Granular Calculations (VBA):** Automated multiple pivot table data fields from default Sum values to multi-variable statistical Averages via Excel Immediate execution, preventing structural data fragmentation.

### 2. Analytical Modeling
* **Linear Regression:** Plotted global coordinates to calculate the Coefficient of Determination ($R^2$) between Calories and Fiber.
* **Logarithmic Metric Balancing:** Implemented a log-scale treatment (Base 10) on micronutrient distributions to resolve spatial distortion caused by trace vitamins vs. mass minerals.

### 3. UI/UX Dashboard Architecture
* Developed a responsive **Dark-Mode Executive Dashboard** featuring:
  * Dynamic Slicers mapped through global report connections to synchronize macro-profile KPIs.
  * Isolated global trend charts to prevent multi-group aggregation bias during real-time user cross-filtering.

---

## 📊 Key Findings & Analytical Closure

### 1. Hypothesis Evaluation (R^2)
* **Result: PARTIALLY NOT VALIDATED.**
* The regression model yields an **R^2 = 0.0231**, demonstrating that only **2.31%** of fiber variance is explained by caloric density. The remaining **97.69%** depends on internal botanical properties and industrial processing types rather than energy yield.

### 2. Macronutrient Profiling
* Identified a high density of items clustered in mid-to-high caloric ranges.
* Isolated "General Tso's Chicken" as a primary outlier representing an extreme caloric cap of **1578 Kcal**.

### 3. Micronutrient Distribution
* Logarithmic scaling successfully uncovered exponential variance across trace components.
* Mass minerals massively dominate the overall density, led by **Potassium (Avg: 11,977.0 mg)** and **Phosphorus (Avg: 3,853.49 mg)**, standing multiple scales above trace vitamin concentrations.

---

## 📁 Repository Structure
* `PROYECTO_CALORIAS.xlsx` - Core workspace containing the interactive UI, data mappings, and executive reporting tabs.
* `README.md` - Technical project documentation.
