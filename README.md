# City Hospital: Data Preprocessing & Analysis (2024)

[cite_start]This project presents a comprehensive and rigorously structured account of the data preparation, transformation, and exploratory analysis conducted on a dataset containing all consultations registered at City Hospital throughout 2024[cite: 13, 14]. [cite_start]The primary objective was to prepare a fully reliable Analytical Base Table (ABT) capable of supporting advanced modeling and extracting meaningful insights for hospital strategy[cite: 17, 18, 20].

---

## Project Overview
* [cite_start]**Dataset Size**: 10,008 rows and 16 columns[cite: 27].
* [cite_start]**Data Scope**: Includes demographic attributes, financial indicators, behavioral metrics, insurance information, and patient satisfaction[cite: 15, 27].
* [cite_start]**Core Goal**: Addressing inconsistencies, standardizing structures, and ensuring internal integrity within each patient's history[cite: 18].

---

## Data Cleaning Pipeline
An initial review revealed quality issues such as unrealistic ages reaching 195 years and consultation prices exceeding plausible ranges[cite: 28, 29].

### 1. Handling Missing Data
* **Demographics**: Missing age, family history, and education levels were filled using a patient's existing valid records from other visits[cite: 40, 47, 50].
* **Insurance**: Patients with no insurance history across all visits were assigned the category "No Insurance"[cite: 44].
* **Annual Income**: Missing values were filled with valid income from other visits; for remaining cases (primarily patients under 25), income was set to zero[cite: 56, 58].
* **Insurance Coverage**: Imputed based on the provider; if no insurance was present, coverage was set to zero[cite: 61, 62].

### 2. Resolving Inconsistencies
* **Static Feature Conflicts**: For attributes like gender, profession, and marital status, the value most frequently observed for each patient (the mode) was used as the definitive value[cite: 80, 81].
* **Data Type Corrections**: Age was converted to integer form, categorical variables were cast to optimize performance, and visit dates were converted to temporal formats[cite: 86, 87, 88].

### 3. Outlier Management
* **Identification**: Outliers were identified in all numerical variables using an Interquartile Range (IQR) approach[cite: 94].
* **Clipping Technique**: Extreme values were adjusted to the upper or lower IQR boundaries rather than being removed[cite: 101, 102, 103].
* **Biological Realism**: The age variable was specifically capped at 110 years[cite: 104].

---

## Feature Engineering & ABT Construction
The Analytical Base Table (ABT) consolidates all cleaned data at the patient level[cite: 110, 111].

* **Static Features**: Demographic features were aggregated by Patient ID, including the mean income across multiple visits[cite: 113, 115].
* **Behavioral Features**: Includes total and average consultation duration, total price, and total insurance coverage[cite: 117].
* **Satisfaction & Activity**: Metrics include mean, median, minimum, and maximum satisfaction scores, as well as the total number of visits and distinct departments visited[cite: 120, 121].

---
