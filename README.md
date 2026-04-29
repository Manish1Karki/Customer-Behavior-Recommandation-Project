# 🧠 Customer Behavior Analysis & Recommendation System using Machine Learning

## 📊 Project Overview
This project focuses on analyzing customer behavior using machine learning techniques. It segments customers based on their annual income and spending patterns and provides personalized recommendations using clustering and rule-based logic.

---

## 🎯 Objectives
- Analyze customer demographic and behavioral data
- Identify hidden patterns using clustering (K-Means)
- Group customers into meaningful segments
- Build a basic recommendation system based on customer behavior

---

## 🛠️ Technologies Used
- Python 🐍
- Pandas 📊
- Matplotlib 📈
- Scikit-learn 🤖
- Jupyter Notebook 📓

---

## 📁 Dataset Description
The dataset contains the following features:

- CustomerID  
- Age  
- AnnualIncome  
- SpendingScore  

These features are used to understand customer behavior patterns.

---

## ⚙️ Methodology

### 1. Data Preprocessing
- Loaded dataset using Pandas
- Checked data distribution using `describe()`

### 2. Exploratory Data Analysis (EDA)
- Visualized income distribution
- Analyzed spending behavior patterns

### 3. Clustering (K-Means Algorithm)
- Applied K-Means clustering on:
  - Annual Income
  - Spending Score
- Divided customers into 3 clusters

### 4. Recommendation System
- Built rule-based logic to suggest customer targeting strategies:
  - High income & high spending → Premium offers
  - Low income → Discount-based offers
  - Medium group → Standard marketing

---

## 📊 Visualizations
The project includes:
- Income distribution histogram
- Spending score distribution histogram
- Cluster visualization (scatter plot)
- Centroid analysis

---

## 📌 Key Insights
- Customers are grouped into distinct behavioral segments
- High-income customers show potential for premium marketing
- Low-income customers respond better to discount strategies
- Spending behavior varies significantly across groups

---

## 🚀 How to Run This Project

```bash
git clone https://github.com/your-username/customer-behavior-analysis.git