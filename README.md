# Machine Learning Customer Segmentation and Energy Forecasting

This repository contains two machine learning and analytics projects developed using Python as part of an Applied AI & Analytics school project.

The project focuses on:
- customer behaviour analysis using clustering
- energy consumption forecasting using time series modelling
- extracting meaningful insights from real-world datasets

---

# Part A – Customer Segmentation

This project analyses customer demographics and spending behaviour to identify different customer groups using clustering techniques.

## Key Tasks
- Exploratory Data Analysis (EDA)
- Data preprocessing and feature scaling
- Gender encoding
- K-Means clustering
- Hierarchical clustering
- PCA visualization
- Elbow method and silhouette score evaluation
- Cluster interpretation and business insights

## Dataset Features
- Gender
- Age
- Income
- Spending score

## Key Insights
- Customers showed distinct spending patterns across income groups
- Feature scaling was important due to different variable ranges
- Clustering helped identify meaningful customer segments for potential business targeting

---

# Part B – Energy Consumption Forecasting

This project focuses on forecasting gas, electricity, and water consumption using time series analysis and forecasting models.

## Key Tasks
- Time series preprocessing
- Trend and seasonality analysis
- Seasonal decomposition
- Stationarity testing using ADF test
- First-order differencing
- Train-validation-test split
- ETS / Holt-Winters forecasting
- SARIMAX forecasting
- Forecast evaluation and comparison

## Key Insights
- Electricity consumption showed strong long-term upward trends and seasonality
- Gas consumption showed weaker seasonality with short-term fluctuations
- Differencing improved stationarity for SARIMAX modelling
- Different forecasting models performed better depending on the dataset characteristics

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Statsmodels
- Jupyter Notebook

---

# Repository Structure

```text
datasets/
PartA_Customer_Segmentation
PartB_Energy_Forecasting
slides
README.md
