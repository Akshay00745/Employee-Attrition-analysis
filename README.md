# 👩‍💼👨‍💼 Employee Attrition Analysis

## 📌 Project Overview
This project analyzes employee data to understand the key factors that contribute to
employee attrition and identify patterns that can help organizations improve retention.

The focus is on **exploratory data analysis (EDA)** to uncover actionable insights
before applying machine learning models.

---

## 📊 Dataset Description
The dataset contains employee demographic, job-related, and satisfaction information,
including:

- Age
- Department
- Job Role
- Monthly Income
- Years at Company
- Job Satisfaction
- Work-Life Balance
- Overtime
- Distance from Home
- Attrition (Target Variable)

The dataset contains **no missing values**, making it suitable for direct analysis.

---

## 🔍 Exploratory Data Analysis

### Attrition Distribution
- Attrition rate is approximately **15–20%**
- Dataset is **imbalanced**, which is typical for HR data

---

### Key EDA Insights

#### 💰 Income
- Employees with lower monthly income are more likely to leave

#### ⏱️ Overtime
- Overtime is one of the strongest drivers of attrition
- Employees working overtime show significantly higher churn

#### 😊 Job Satisfaction
- Lower job satisfaction strongly correlates with higher attrition

#### 🕒 Tenure
- Employees with fewer years at the company are more likely to leave
- Early tenure is a critical retention phase

#### 🏢 Department
- Sales department experiences the highest attrition
- R&D and HR show better retention rates

#### 🚗 Commute Distance
- Employees living farther from the workplace have higher attrition

---

## 📈 Business Implications
- Improve compensation for high-risk roles
- Monitor overtime to prevent burnout
- Focus on early-career employee engagement
- Implement department-specific retention strategies
- Consider flexible or remote work options

---

## 🚀 Next Steps
- Build a machine learning model to predict attrition risk
- Handle class imbalance using appropriate techniques
- Identify high-risk employees for proactive HR intervention
