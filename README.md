# Week1Project
# 🏦 Loan Approval Data Analysis & Feature Engineering

## 📌 Project Overview

This project focuses on **Exploratory Data Analysis (EDA)**, **Data Cleaning**, **Missing Value Handling**, **Outlier Detection**, and **Feature Engineering** using the Loan Approval Dataset.

The objective is to transform raw loan application data into a clean and well-structured dataset that is ready for machine learning models.

---

## 🎯 Objectives

* Understand the dataset using Exploratory Data Analysis (EDA)
* Handle missing values using statistical techniques
* Detect and remove outliers using the IQR method
* Create meaningful new features
* Visualize important patterns in the data
* Prepare the dataset for future machine learning models

---

## 📂 Dataset

**Dataset Name:** Loan Prediction Dataset

The dataset contains information about loan applicants, including:

* Gender
* Married
* Dependents
* Education
* Self Employed
* Applicant Income
* Coapplicant Income
* Loan Amount
* Loan Amount Term
* Credit History
* Property Area
* Loan Status

---

## 🛠️ Technologies Used

* Python
* Pandas
* NumPy
* Matplotlib
* Seaborn

---

## 📊 Exploratory Data Analysis (EDA)

The following analyses were performed:

* Dataset Information
* Statistical Summary
* Missing Value Analysis
* Loan Amount Distribution
* Applicant Income Distribution
* Gender Distribution
* Scatter Plot
* Box Plot
* Correlation Heatmap

---

## 🧹 Data Preprocessing

### Missing Value Handling

### Numerical Columns

* LoanAmount → Median Imputation
* Loan_Amount_Term → Median Imputation

### Categorical Columns

* Gender → Mode Imputation
* Married → Mode Imputation
* Self_Employed → Mode Imputation
* Credit_History → Mode Imputation
* Dependents → Mode Imputation

---

## 📈 Outlier Detection

Outliers were detected using the **Interquartile Range (IQR)** method.

Steps performed:

1. Calculated Q1 and Q3
2. Computed IQR
3. Calculated Lower and Upper Bounds
4. Identified Outliers
5. Removed Outliers

---

## ⚙️ Feature Engineering

Three new features were created:

### TotalIncome

ApplicantIncome + CoapplicantIncome

### HasCoapplicant

Indicates whether the applicant has a co-applicant.

### EmiApproximation

LoanAmount / Loan_Amount_Term

---

## 📊 Project Visualizations

### Loan Amount Distribution

![Loan Amount Distribution](images/loan_amount_distribution.png)

---

### Applicant Income Distribution

![Applicant Income Distribution](images/applicant_income_distribution.png)

---

### Gender Distribution

![Gender Distribution](images/gender_distribution.png)

---

### Loan Amount Boxplot

![Loan Amount Boxplot](images/loan_amount_boxplot.png)

---

### Applicant Income vs Loan Amount

![Applicant Income vs Loan Amount](images/income_vs_loanamount.png)

---

### Correlation Heatmap

![Correlation Heatmap](images/correlation_heatmap.png)
---

## 📁 Project Structure

```
Week1Project/
│
├── data.csv
├── loan_cleaned.csv
├── project.py
├── README.md
└── images/
```

---

## 🚀 How to Run

1. Clone the repository

```bash
git clone https://github.com/NehalKothari/Week1Project.git
```

2. Navigate to the project folder

```bash
cd Week1Project
```

3. Install the required libraries

```bash
pip install pandas numpy matplotlib seaborn
```

4. Run the project

```bash
python project.py
```

---

## 📌 Results

* Successfully handled missing values.
* Removed outliers using the IQR method.
* Performed comprehensive Exploratory Data Analysis.
* Created new engineered features.
* Generated a cleaned dataset ready for machine learning.

---

## 📚 Learning Outcomes

Through this project, I learned:

* Data Cleaning
* Exploratory Data Analysis (EDA)
* Missing Value Handling
* Outlier Detection
* Feature Engineering
* Data Visualization
* Preparing data for Machine Learning

---

## 👨‍💻 Author

**Nehal Kothari**

B.Tech CSE (AI)

Passionate about Data Science, Machine Learning, Artificial Intelligence, and Deep Learning.
