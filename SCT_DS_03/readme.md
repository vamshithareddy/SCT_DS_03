# Bank Marketing Prediction using Decision Tree

## 📌Project  Overview

This project applies Machine Learning techniques using a Decision Tree Classifier to predict whether a customer will subscribe to a bank term deposit based on demographic and marketing-related information.

The workflow includes data preprocessing, exploratory data analysis (EDA), model training, evaluation, and feature importance analysis.

---

## 🎯 Objectives

* Perform Exploratory Data Analysis (EDA)
* Visualize customer and deposit distributions
* Convert categorical features into numerical format
* Train a Decision Tree Classification model
* Evaluate model performance
* Analyze feature importance

---

## 🛠 Technologies Used

* Python
* Pandas
* Matplotlib
* Seaborn
* Scikit-Learn
* Jupyter Notebook

---

## 📊 Dataset

The dataset contains customer information such as:

* Age
* Job
* Marital Status
* Education
* Housing Loan
* Personal Loan
* Contact Type
* Campaign Information
* Deposit Subscription Status (Target Variable)

### Target Variable:

* Yes → Customer subscribed to deposit
* No → Customer did not subscribe

---

## 📈 Exploratory Data Analysis (EDA)

The following visualizations were created:

📈 Exploratory Data Analysis (EDA)

• Deposit Distribution
• Age Distribution
• Job Distribution

📊 Model Evaluation & Visualization

• Confusion Matrix
• Decision Tree Visualization
• Feature Importance Analysis

---

## 🧹 Data Preprocessing

* Removed target column from feature set
* Applied One-Hot Encoding using `pd.get_dummies()`
* Converted target variable into binary format:

  * Yes → 1
  * No → 0

---

## 🤖 Model Building

Algorithm Used:

* Decision Tree Classifier

Parameters:

* Criterion: Entropy
* Max Depth: 3
* Random State: 42

---

## 📊 Model Evaluation

Performance metrics used:

* Accuracy Score
* Confusion Matrix
* Classification Report

---
## 📌 Key Insights

• Call duration was the most important feature affecting subscription predictions.
• Customers with successful previous campaign outcomes were more likely to subscribe.
• Contact-related features significantly influenced model decisions.
• Age and loan-related features had a smaller impact compared to marketing interaction features.
---

## 📌 Results

The Decision Tree model successfully predicted customer subscription behavior with good accuracy. Feature importance analysis revealed that call duration (duration) was the most influential factor, followed by previous campaign success (poutcome_success) and contact-related features. These insights help identify the key factors that influence customer decisions.
---

## 📁 Output Files

All generated visualizations are stored in the repository:

* `age_distribution.png`
* `job_distribution.png`
* `deposit_distribution.png`
* `confusion_matrix.png`
* `decision_tree.png`
* `feature_importance.png`

---

## 🚀 How to Run This Project

1. Download or clone the repository
2. Open the folder in Jupyter Notebook or VS Code
3. Install required libraries:
   pip install pandas matplotlib seaborn scikit-learn
4. Open the file:
   task3.ipynb
5. Run all cells step by step
6. Check the output graphs and results inside the notebook

---

## ✅ Conclusion

This project demonstrates an end-to-end machine learning workflow including data preprocessing, visualization, model training, and evaluation using a Decision Tree Classifier. It provides interpretable results and insights into customer behavior.

---

## 👤 Author

Jaggari Vamshitha Reddy
