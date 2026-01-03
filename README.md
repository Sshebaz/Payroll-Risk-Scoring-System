# Payroll Risk Scoring System

## Project Goal  
The objective of this project is to build a **Payroll Risk Scoring System** that identifies high-risk payroll records using employee attendance, leave behavior, and salary change patterns. The system is designed to be explainable, data-driven, and suitable for real-world HR and payroll use cases.

---

## Problem Statement  
Payroll risk often arises from irregular attendance, excessive leave usage, or unusual salary changes. Manually detecting such patterns is time-consuming and error-prone. This project automates the process by analyzing historical payroll data and predicting whether a record should be considered **high risk**.

---

## Feature Engineering  
Key features were engineered from three main areas:

### 1. Attendance Patterns  
- Days present  
- Days absent  
- Attendance rate  

### 2. Leave Frequency  
- Leaves taken  
- Leave ratio  

### 3. Salary Changes  
- Previous salary  
- Current salary  
- Salary change percentage  

These features were chosen because they directly reflect employee behavior and payroll consistency.

---

## Exploratory Data Analysis (EDA)  
EDA was performed to understand data distributions and relationships between features.  
Correlation analysis showed that:
- Attendance rate is negatively correlated with payroll risk  
- Leave ratio and salary change are positively correlated with risk  

These findings support the feature engineering logic used in the models.

---

## Modeling Approach  

Three classification models were trained and evaluated:

1. **Logistic Regression**  
2. **Decision Tree Classifier**  
3. **Random Forest Classifier**

Each model was trained on the same feature set to ensure a fair comparison.

---

## Model Comparison & Selection  
Models were compared using:
- Accuracy  
- Precision  
- Recall  
- F1-score  

A comparison table is included in the notebook to clearly show performance differences.  
The final model was selected based on **overall predictive performance and mathematical reliability**, balancing both accuracy and generalization.

---

## Feature Importance  
Feature importance analysis was conducted to understand which variables influence payroll risk the most.  
Attendance-related features emerged as the strongest predictors, followed by leave frequency and salary change indicators.

---

## Project Outcomes  
✔ Jupyter Notebook containing EDA, feature engineering, modeling, and evaluation  
✔ Feature importance analysis for interpretability  
✔ Model comparison table across three algorithms  
✔ A clear, explainable payroll risk scoring approach  

---

## Tools & Technologies  
- Python  
- Pandas, NumPy  
- Matplotlib, Seaborn  
- Scikit-learn  
- Jupyter Notebook  

---

## Conclusion  
This project demonstrates that payroll risk can be effectively predicted using simple, well-engineered features. Attendance consistency plays the most critical role, while leave behavior and salary changes provide additional context. The resulting system is transparent, scalable, and practical for real payroll risk assessment.

---

## Author  
**Shebaz Shaikh**