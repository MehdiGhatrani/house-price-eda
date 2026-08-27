
# 🏡 King County House Price Prediction & Exploratory Data Analysis (EDA)

[![Python](https://img.shields.io/badge/Python-3.x-blue.svg)](https://www.python.org/)
[![Pandas](https://img.shields.io/badge/Pandas-Data%20Analysis-orange.svg)](https://pandas.pydata.org/)
[![NumPy](https://img.shields.io/badge/NumPy-Numerical%20Computing-purple.svg)](https://numpy.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-Visualization-red.svg)](https://matplotlib.org/)
[![Seaborn](https://img.shields.io/badge/Seaborn-Statistical%20Plots-green.svg)](https://seaborn.pydata.org/)

## 📊 Project Overview
This project delivers a comprehensive Exploratory Data Analysis (EDA) and data preprocessing pipeline for real estate sales data in King County. By thoroughly inspecting structural, temporal, and geographical attributes, we uncover hidden market patterns, correct data anomalies, and identify key property features that drive housing prices using Python and advanced data science libraries.

---

## 🎯 Business & Technical Objectives
- **Data Quality & Sanitization:** Detect and rectify structural anomalies (such as inverted construction/renovation years) and remove non-market anomalies (zero-price records) using Pandas and NumPy.
- **Distribution Analysis:** Examine the skewed nature of real estate prices and apply logarithmic transformations (`np.log10`) to stabilize variance.
- **Feature Importance Identification:** Quantify linear and multivariate relationships using correlation matrices to determine which property attributes have the most significant impact on final sale prices.
- **Visual Insights:** Leverage Matplotlib and Seaborn to build intuitive distributions, scatter regression plots, and correlation heatmaps.

---

## 🔍 Key EDA Findings & Methodology

- **Data Ingestion & Inspection:** Initial check confirmed 4,600 records across 18 features with complete structural data integrity.
- **Anomaly Correction (Year-Swap Fix):** Discovered that 4.24% of records (195 rows) had a construction year (`yr_built`) later than their renovation year (`yr_renovated`). Surgically swapped these values using NumPy/Pandas boolean masks to restore logical consistency without data loss.
- **Price Distribution & Log Transformation:** The target variable (`price`) showed extreme right-skewness (skewness coefficient: 24.79) driven by luxury properties. Applying a log10 transformation via NumPy successfully normalized the distribution for future modeling.
- **Correlation & Feature Drivers:** Bivariate analysis visualized through Matplotlib and Seaborn revealed that living area (`sqft_living`) is the strongest linear predictor of price (correlation ~0.44), whereas lot size (`sqft_lot`) exhibits minimal direct linear correlation.

---

## 🛠️ Tech Stack & Libraries

- **Python** - Core programming language
- **Pandas** - DataFrame manipulation and data cleaning
- **NumPy** - Mathematical and array operations (e.g., log transformations)
- **Matplotlib** - Figure creation, subplots, and custom plot configurations
- **Seaborn** - Advanced statistical data visualization (histograms, regression lines, heatmaps)

---

## 📂 Project Structure

```text
house-price-eda/
│
├── data/                  # Raw and processed datasets
├── notebooks/             # Jupyter notebooks for EDA and analyses
├── .gitignore             # Files and directories ignored by Git
├── LICENSE                # Open-source license terms
├── README.md              # Project documentation and summary
└── requirements.txt       # Project dependencies and environment packages
```

---

## 👤 Author

**Mehdi**  
*Data Analyst & Data Science Enthusiast*
