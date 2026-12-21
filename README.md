# 📊 EDA Case Studies

A collection of Exploratory Data Analysis (EDA) projects in Python. 🐍 Each project takes a messy dataset, cleans it, and turns it into clear insights. 💡

## 🤔 What is EDA?
Exploratory Data Analysis is the process of examining a dataset to understand its structure, find problems and discover patterns before any modelling. It helps turn raw, messy data into clear insights.

## 🎯 Why EDA matters
- ✅ Finds errors and bad data early
- 🔍 Shows hidden patterns and relationships
- 📉 Prevents wrong conclusions caused by outliers or missing values
- 🧭 Guides which questions or models to try next

## 🔍 Steps followed in each project
1. 🔎 **Data inspection:** shape, data types and summary statistics
2. 🧹 **Data cleaning:**
   - Missing values: filled with the median, mode or "Unknown", depending on the column
   - Duplicates: removed exact duplicate rows
   - Outliers: detected using the IQR method and treated only when they were unrealistic
3. 📈 **Univariate analysis:** studying one column at a time
4. 🔗 **Bivariate analysis:** studying the relationship between two columns
5. 🌐 **Multivariate analysis:** correlation heatmaps and pattern checks
6. 💡 **Conclusions:** key findings from the data

## 📈 Charts used
| Chart | Used for |
|---|---|
| Histogram | Distribution of a numerical column |
| Box plot | Spotting outliers |
| Count plot | Frequency of categories |
| Scatter plot | Relationship between two numbers |
| Heatmap | Correlation between many columns |

## 🧠 Key concepts practised
- IQR method for outliers
- Choosing between dropping, filling or capping values
- Reading correlation without assuming causation

## 🛠️ Tools
Python, pandas, NumPy, matplotlib, seaborn, Jupyter Notebook

## 📌 Note
The datasets are synthetic (randomly generated for practice), so the findings are not real-world conclusions.

## 🤝 Connect
Feedback and suggestions are welcome! ⭐ Star the repo if you find it useful.
