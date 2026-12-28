# 🛒 QuickCart – Warehouse Stockout Risk Prediction

## 📌 Project Overview

QuickCart Stockout Risk Prediction is a Machine Learning classification project that predicts the inventory stockout risk of products across multiple warehouse stores.

The project classifies inventory into three categories:

- **Safe:** Sufficient stock is available.
- **At-Risk:** Inventory is getting low.
- **Imminent:** Products may run out before the next supplier delivery arrives.

The objective is to help inventory teams identify potential stock shortages and make better inventory management decisions.

## 🎯 Project Objectives

- Predict stockout risk using Machine Learning.
- Analyse daily inventory and sales patterns.
- Identify factors affecting stock availability.
- Understand the impact of festival demand and supplier reliability.
- Support better inventory planning and replenishment decisions.

## 🛠️ Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Google Colab

## 📂 Dataset Description

The project uses five CSV datasets:

| Dataset | Records | Description |
|---|---:|---|
| dim_stores.csv | 12 | Store information |
| dim_skus.csv | 60 | Product information |
| dim_suppliers.csv | 15 | Supplier information |
| dim_events.csv | 30 | Festival and promotional events |
| fact_inventory_daily.csv | 21,600 | Daily inventory records |

The datasets are integrated to create a master dataset for analysis and prediction.

## ⚙️ Project Workflow

1. Data Loading and Understanding
2. Data Cleaning and Preprocessing
3. Data Integration using Pandas Merge
4. Exploratory Data Analysis (EDA)
5. Feature Engineering
6. Training and Testing Data Split
7. Random Forest Classification
8. Model Evaluation
9. Feature Importance Analysis

## 🧠 Machine Learning Model

**Algorithm:** Random Forest Classifier

The model is trained to classify inventory records into Safe, At-Risk and Imminent categories.

### Feature Engineering

The project includes derived features such as:

- Reorder Gap
- Days of Cover Ratio
- Supplier Reliability
- Day of Month
- Days Since Festival Start

### Model Configuration

- Number of Estimators: 100
- Random State: 42
- Class Weight: Balanced
- Train/Test Split: Time-based

## 📊 Model Performance

The initial Random Forest model achieved the following results:

**Accuracy: 94.27%**

| Class | Precision | Recall | F1-Score |
|---|---:|---:|---:|
| At-Risk | 0.81 | 0.96 | 0.88 |
| Imminent | 0.93 | 0.69 | 0.79 |
| Safe | 1.00 | 1.00 | 1.00 |

The model demonstrates strong overall classification performance. Further improvement is needed to increase the recall of the Imminent category.

## 📈 Visualizations

The project includes:
- Stockout Risk Distribution
- Festival Impact on Stockout Risk
- Category-wise Stockout Risk
- Confusion Matrix
- Feature Importance

## 💡 Key Learning Outcomes

- Working with multiple related datasets.
- Data cleaning and preprocessing using Pandas.
- Exploratory Data Analysis and data visualization.
- Feature engineering for Machine Learning.
- Building a classification model using Scikit-learn.
- Evaluating ML models using precision, recall, F1-score and accuracy.

## 🚀 Future Improvements

- Improve Imminent stockout detection.
- Experiment with Gradient Boosting and other classification algorithms.
- Develop an interactive inventory monitoring dashboard.
- Implement real-time stockout risk predictions.
- Integrate automated inventory alerts.

## 👩‍💻 Author

**Mayuri Nilange**

Interested in Data Analytics, Business Analytics and Machine Learning.

---

*This project was developed as part of a supervised Machine Learning classification project.*
