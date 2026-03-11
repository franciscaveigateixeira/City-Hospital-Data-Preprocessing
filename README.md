# City Hospital: Data Preprocessing & Analysis (2024)

This project presents a comprehensive and rigorously structured account of the data preparation, transformation, and exploratory analysis conducted on a dataset containing all consultations registered at City Hospital throughout 2024. The primary objective was to prepare a fully reliable Analytical Base Table (ABT) capable of supporting advanced modeling and extracting meaningful insights for hospital strategy.

---

## Project Overview
* **Dataset Size**: 10,008 rows and 16 columns[cite: 27].
* **Data Scope**: Includes demographic attributes, financial indicators, behavioral metrics, insurance information, and patient satisfaction.
* **Core Goal**: Addressing inconsistencies, standardizing structures, and ensuring internal integrity within each patient's history.

---

## Data Cleaning Pipeline
An initial review revealed quality issues such as unrealistic ages reaching 195 years and consultation prices exceeding plausible ranges.

### 1. Handling Missing Data
* **Demographics**: Missing age, family history, and education levels were filled using a patient's existing valid records from other visits.
* **Insurance**: Patients with no insurance history across all visits were assigned the category "No Insurance".
* **Annual Income**: Missing values were filled with valid income from other visits; for remaining cases (primarily patients under 25), income was set to zero.
* **Insurance Coverage**: Imputed based on the provider; if no insurance was present, coverage was set to zero.

### 2. Resolving Inconsistencies
* **Static Feature Conflicts**: For attributes like gender, profession, and marital status, the value most frequently observed for each patient (the mode) was used as the definitive value.
* **Data Type Corrections**: Age was converted to integer form, categorical variables were cast to optimize performance, and visit dates were converted to temporal formats.

### 3. Outlier Management
* **Identification**: Outliers were identified in all numerical variables using an Interquartile Range (IQR) approach.
* **Clipping Technique**: Extreme values were adjusted to the upper or lower IQR boundaries rather than being removed.
* **Biological Realism**: The age variable was specifically capped at 110 years.

---

## Feature Engineering & ABT Construction
The Analytical Base Table (ABT) consolidates all cleaned data at the patient level.

* **Static Features**: Demographic features were aggregated by Patient ID, including the mean income across multiple visits.
* **Behavioral Features**: Includes total and average consultation duration, total price, and total insurance coverage.
* **Satisfaction & Activity**: Metrics include mean, median, minimum, and maximum satisfaction scores, as well as the total number of visits and distinct departments visited.

---

