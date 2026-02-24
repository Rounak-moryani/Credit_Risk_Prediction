## Credit Risk Prediction Using Machine Learning

### **Project Overview**

The objective of this project is to predict whether a customer is a **good credit risk** or a **bad credit risk** using historical application and credit records. The system helps financial institutions make data-driven lending decisions and reduce default risk.

---

## **Dataset Description**

The project uses **two datasets**:

1. **Application Records** – Contains customer demographic and financial information
2. **Credit Records** – Contains historical credit behavior and repayment status

Both datasets were **merged using a common column: `ID`** to create a unified dataset for analysis and modeling.

---

## **Phase 1: Data Preprocessing**

The following preprocessing steps were performed:

* Merged datasets on **ID**
* Handled **missing values**
* Fixed **data type mismatches**
* Removed irrelevant or duplicate columns
* Encoded categorical variables
* Created a new target column:
  **`Credit_Risk_Status`**

  * Based on previous credit status history
  * Labeled as:

    * **1 → Good**
    * **0 → Bad**

This converted the problem into a **binary classification task**.

---

## **Phase 2: Exploratory Data Analysis (EDA)**

EDA was performed to understand relationships between features and credit risk:

* Distribution analysis of income, age, and employment
* Credit history vs repayment behavior
* Correlation heatmap for feature relationships
* Good vs bad customer comparison across key variables

This helped identify **important predictors of credit risk**.

---

## **Phase 3: Machine Learning Models**

Three classification algorithms were applied:

### 1. Logistic Regression

* Baseline model for binary classification
* Achieved **99% accuracy**

### 2. Random Forest Classifier

* Ensemble learning method
* Captures non-linear relationships
* Achieved **100% accuracy**

### 3. XGBoost Classifier

* Gradient boosting algorithm
* High performance on structured data
* Achieved **100% accuracy**

---

## **Hyperparameter Tuning**

Hyperparameter tuning was applied (although results were already optimal) to:

* Validate model robustness
* Check for performance improvements

No significant change in accuracy was observed.

---

## **Key Insights**

* Credit history is the **strongest predictor** of risk
* Income and employment stability positively influence good credit classification
* Ensemble models outperformed logistic regression

---

## **Conclusion**

The project successfully built a **high-accuracy credit risk prediction system** using machine learning.
Among the tested models, **Random Forest and XGBoost performed best**, achieving perfect classification on the test data.

This solution can assist banks and financial institutions in:

* Reducing default risk
* Automating loan approval decisions
* Improving credit evaluation efficiency

