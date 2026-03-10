Loan Default Classification (Logistic Regression & Random Forest)
📌 Project Overview

This project focuses on building a machine learning model to classify whether a borrower will default on a loan or not.

The objective is to support credit risk analysis by identifying high-risk customers using historical financial data.

This is a binary classification problem where:

1 → Default

0 → Non-Default

Two machine learning algorithms were implemented and compared:

Logistic Regression

Random Forest

The final model outputs the predicted class (0 or 1) indicating whether a borrower is likely to default.

 Exploratory Data Analysis (EDA)

The first stage of the project involved understanding the dataset and identifying potential risk drivers.

Key steps included:

Inspecting dataset structure

Identifying numeric and categorical variables

Handling missing values

Checking feature distributions

Detecting potential outliers

During analysis, several financial indicators showed strong relationships with default behavior, including:

OutstandingDebt

InterestRate

NumCreditInquiries

DelayFromDueDate

Understanding these variables helped guide feature engineering and model development.

Data Preprocessing

Before training the models, several preprocessing steps were performed:

Missing value handling

Feature selection

Data transformation

Preparation for modeling

To improve model interpretability and performance, Weight of Evidence (WoE) transformation was applied to selected variables.

This process included:

Binning: continuous variables grouped into risk-based segments

WoE calculation: measuring the relationship between feature groups and default probability

Information Value (IV): used to identify the most predictive variables

This approach is commonly used in credit scoring models in the banking industry.

Model Development

Two classification algorithms were implemented using scikit-learn:

Logistic Regression

Logistic Regression is widely used in credit scoring because it:

provides interpretable coefficients

aligns with regulatory expectations in financial institutions

performs well on structured financial datasets

Random Forest

Random Forest was used as a second model to capture potential nonlinear relationships between variables and improve predictive performance.

Train-Test Split

The dataset was divided into training and testing sets to evaluate model performance on unseen data.

70% Training Data

30% Testing Data

Model Evaluation

Model performance was evaluated using several classification metrics:

Accuracy – overall correctness of predictions

Precision – proportion of predicted defaults that were correct

Recall – ability to correctly identify actual defaults

F1 Score – balance between precision and recall

ROC-AUC – model’s ability to distinguish between default and non-default borrowers

Confusion Matrix – breakdown of classification outcomes

Special attention was given to Recall, as identifying risky borrowers is critical in credit risk modeling.
