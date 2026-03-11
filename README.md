# City Hospital: Data Preprocessing & Analysis (2024)

[cite_start]This project presents a comprehensive and rigorously structured account of the data preparation, transformation, and exploratory analysis conducted on a dataset containing all consultations registered at City Hospital throughout 2024[cite: 14]. [cite_start]The primary objective was to prepare a fully reliable Analytical Base Table (ABT) capable of supporting advanced modeling[cite: 17, 18].

---

## 📋 Project Overview
* [cite_start]**Dataset Size**: 10,008 rows and 16 columns[cite: 27].
* [cite_start]**Data Scope**: Includes demographic attributes, financial indicators, behavioral metrics, insurance information, and patient satisfaction[cite: 15, 27].
* [cite_start]**Core Goal**: Addressing inconsistencies, standardizing structures, and ensuring internal integrity within each patient's history[cite: 18].

---

## 🛠️ Data Cleaning Pipeline
[cite_start]The dataset was subjected to an initial review which revealed quality issues such as unrealistic ages (up to 195 years) and extreme financial outliers[cite: 26, 29, 30].

### 1. Handling Missing Data
* [cite_start]**Demographics**: Missing age, family history, and education levels were filled using a patient's existing valid records from other visits[cite: 40, 47, 50].
* [cite_start]**Insurance**: Patients with no insurance history across all visits were assigned the category "No Insurance"[cite: 44].
* [cite_start]**Annual Income**: Missing values were filled with valid income from other visits; for remaining missing values (primarily patients under 25), income was set to zero[cite: 56, 58].
* [cite_start]**Insurance Coverage**: Imputed based on the provider; if no insurance was present, coverage was set to zero[cite: 61].

### 2. Resolving Inconsistencies
* [cite_start]**Static Feature Conflicts**: For attributes like gender, profession, and marital status that should remain unchanged, the value most frequently observed for each patient (the mode) was used as the definitive value[cite: 74, 80, 81].
* [cite_start]**Data Type Corrections**: Age was converted to integer form, categorical variables were cast to optimize memory, and visit dates were converted to temporal formats[cite: 86, 87, 88].

### 3. Outlier Management
* [cite_start]**Identification**: Outliers were identified in all numerical variables using an Interquartile Range (IQR) approach[cite: 94].
* [cite_start]**Clipping Technique**: Extreme values were "clipped" to the upper or lower IQR boundaries rather than being removed[cite: 101, 102].
* [cite_start]**Biological Realism**: The age variable was specifically capped at 110 years[cite: 104].



---

## 📊 Feature Engineering & ABT Construction
[cite_start]The Analytical Base Table (ABT) consolidates all cleaned data at the patient level[cite: 110, 111].

* [cite_start]**Static Features**: Demographic features (age, gender, profession, etc.) were aggregated by Patient ID, including the mean income across visits[cite: 113, 115].
* [cite_start]**Behavioral Features**: Includes total and average consultation duration, total price, and total insurance coverage[cite: 117].
* [cite_start]**Satisfaction & Activity**: Metrics include mean, median, minimum, and maximum satisfaction scores, as well as the total number of visits and distinct departments visited[cite: 120, 121].

---



