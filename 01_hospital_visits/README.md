# 🏥 Hospital Visits: Exploratory Data Analysis

An exploratory data analysis of 2,750 hospital visit records, covering data cleaning, outlier handling and visualization in Python. 📊

> ⚠️ **Note:** The dataset is synthetic (randomly generated for practice), so the findings are not real medical conclusions.

## 📁 Dataset
| Column | Description |
|---|---|
| patient_id | Unique patient ID |
| visit_date | Date of visit |
| age, gender | Patient details |
| department | Cardiology, Orthopedics, General or Neurology |
| systolic_bp | Systolic blood pressure |
| cholesterol | Cholesterol level |
| stay_days | Days stayed in hospital |
| bill_amount | Total bill |
| insured | Whether the patient is insured |
| readmitted | Whether the patient was readmitted |

## 🧹 Data Cleaning
- **Duplicates:** Removed 150 duplicate rows.
- **Data types:** Converted `visit_date` to a date format.
- **Missing values:**
  - `department` and `insured` were filled with "Unknown", so no category was artificially inflated.
  - `systolic_bp` and `cholesterol` were filled with the median.
- **Outliers (IQR method):**
  - `cholesterol`: removed 48 extreme values.
  - `systolic_bp`, `stay_days`, `bill_amount`: kept, as these values can be valid.

✅ Final dataset: **2,552 rows × 11 columns**.

## 📈 Analysis
- **Univariate:** Histograms of numerical columns and count plots of categorical columns.
- **Bivariate:** Stay days vs bill amount, and department vs readmission.
- **Multivariate:** Correlation heatmap of numerical features.

## 🛠️ Tools
Python 🐍, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## 📂 Files
- `hospital_visits.ipynb`: full analysis
- `hospital_visits.csv`: raw data
- `hospital_visits_cleaned.csv`: cleaned data
