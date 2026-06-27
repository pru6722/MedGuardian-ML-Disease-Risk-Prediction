#  MedGuardian ML – Health Risk Prediction Using Machine Learning

##  Overview

**MedGuardian ML** is a machine learning-based healthcare analytics project that predicts an individual's health risk level by combining **sleep health indicators** and **air quality parameters**. The project integrates heterogeneous healthcare and environmental datasets, performs extensive preprocessing and feature engineering, and evaluates multiple supervised machine learning algorithms to identify individuals at risk of adverse health outcomes.

The objective of this project is to support **early health risk assessment** by leveraging predictive analytics, enabling healthcare professionals and researchers to make informed decisions for preventive healthcare.

---

##  Features

* Integration of multiple healthcare datasets
* Data cleaning and preprocessing
* Missing value handling
* Label Encoding for categorical variables
* Feature Engineering
* Feature Scaling using StandardScaler
* Principal Component Analysis (PCA)
* Multiple Machine Learning Algorithms
* Feature Importance Analysis
* Model Performance Comparison
* Confusion Matrix Visualization
* Classification Reports

---

## 📂 Dataset

The project combines two publicly available datasets:

### Sleep Health Dataset

Contains information related to:

* Age
* Gender
* Sleep Duration
* Quality of Sleep
* Physical Activity Level
* Stress Level
* BMI Category
* Heart Rate
* Sleep Disorder

### Air Quality Dataset

Contains environmental parameters including:

* Air Quality Index (AQI)
* PM2.5
* PM10
* NO₂
* SO₂
* O₃
* Temperature
* Humidity
* Health Impact Score

Both datasets are merged to create a unified healthcare dataset used for prediction.

---

##  Feature Engineering

Several engineered features are created to improve predictive performance.

Examples include:

* Normalized Stress Score
* Normalized Sleep Score
* Normalized Physical Activity Score
* Pollution Exposure Score
* Composite Health Risk Score

Individuals are categorized into:

*  Low Risk
*  Medium Risk
*  High Risk

---

## Data Preprocessing

The preprocessing pipeline includes:

* Missing value imputation
* Duplicate checking
* Statistical analysis
* Label Encoding
* Feature Scaling using StandardScaler
* Train-Test Split
* Exploratory Data Analysis (EDA)

---

## 🤖 Machine Learning Models

The following classification algorithms are implemented and evaluated:

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine (SVM)

The models are trained using an 80:20 train-test split and evaluated using multiple performance metrics.

---

##  Evaluation Metrics

The models are evaluated using:

* Accuracy
* Precision
* Recall
* F1 Score
* Confusion Matrix
* Classification Report

A comparative performance analysis is performed to identify the best-performing model.

---

##  Dimensionality Reduction

Principal Component Analysis (PCA) is used to:

* Reduce feature dimensionality
* Visualize data distribution
* Analyze explained variance

---

##  Feature Importance Analysis

Random Forest Feature Importance is used to identify the most influential variables contributing to health risk prediction.

This analysis helps understand which health and environmental factors have the greatest impact on disease risk.

---

##  Technology Stack

**Programming Language**

* Python

**Libraries**

* Pandas
* NumPy
* Scikit-learn
* Matplotlib
* Seaborn

**Machine Learning**

* Logistic Regression
* Decision Tree
* Random Forest
* Support Vector Machine

---

##  Project Structure

```
MedGuardian-ML-Disease-Risk-Prediction
│
├── data/
│   ├── raw/
│   └── processed/
│
├── src/
│   ├── Datasetjoin.py
│   └── disease_prediction.py
│
├── README.md
├── requirements.txt
├── LICENSE
└── .gitignore
```

---

##  Installation

Clone the repository

```bash
git clone https://github.com/pru6722/MedGuardian-ML-Disease-Risk-Prediction.git
```

Navigate to the project folder

```bash
cd MedGuardian-ML-Disease-Risk-Prediction
```

Install dependencies

```bash
pip install -r requirements.txt
```

---

## ▶️ Run the Project

Create the merged dataset

```bash
python src/Datasetjoin.py
```

Run the machine learning pipeline

```bash
python src/disease_prediction.py
```

---

## 📊 Results

The implemented machine learning models successfully classify health risk levels using combined healthcare and environmental data.

The project demonstrates that integrating multiple health indicators with environmental factors can improve predictive analysis and support early health risk assessment.

> **Note:** Update this section with your final experimental result (for example, "Support Vector Machine achieved 96% accuracy") only if it matches your actual evaluation output.

---

##  Future Enhancements

* Deep Learning-based prediction models
* Explainable AI using SHAP or LIME
* Real-time health monitoring
* Wearable device integration
* Web application deployment using Flask or Streamlit
* Federated Learning for privacy-preserving healthcare analytics

---

##  Author

**Prudhvi Sai Lingineni**

B.Tech Computer Science and Engineering (Big Data Analytics)

SRM University AP

GitHub: https://github.com/pru6722
