1. Project Overview
This project focuses on analyzing a synthetic Loan Approval Dataset containing 20,000 records of personal and financial data. The goal is to build predictive models to assess loan approval outcomes. The analysis involves classification tasks, feature selection, and model evaluation techniques to predict whether a loan application is likely to be approved or denied.

2. Dataset
The dataset includes a comprehensive range of features such as demographic information, credit history, employment status, income levels, existing debt, and other financial metrics, providing a foundation for developing risk assessment and loan approval models.

Key columns in the dataset:

ApplicationDate: Loan application date.
Age: Applicant’s age.
AnnualIncome: Applicant’s yearly income.
CreditScore: Creditworthiness score.
LoanAmount: Requested loan size.
LoanPurpose: Reason for the loan.
PreviousLoanDefaults: Prior loan defaults.
PaymentHistory: Past payment behavior, and many more.
3. Goals of the Project
The primary objectives of this analysis include:

Data Preparation: Handling missing values, understanding data distributions, and conducting exploratory data analysis (EDA).
Feature Selection: Using Recursive Feature Elimination (RFE) to identify effective features for building the classification models.
Model Building and Evaluation:
Train classification models such as K-Nearest Neighbors (KNN) and evaluate their performance using accuracy and F1-score.
Use grid search to tune hyperparameters and optimize the performance of the KNN model.
Model Comparison: Study the impact of different distance metrics (Euclidean, Manhattan, and Cosine) on the KNN classifier's performance.
4. Project Structure
48216798-Portfolio3.ipynb: The main Jupyter Notebook that contains all the data analysis, feature selection, and model-building steps.
README.md: This file, explaining the project overview and instructions for running the analysis.
5. Installation and Setup
Dependencies
Python 3.x
Jupyter Notebook
Libraries: Pandas, NumPy, Matplotlib, Scikit-learn
6. Analysis Summary
Key Questions Addressed:
Which features are most important for predicting loan approval?
How does the choice of distance metric affect the performance of the KNN model?
What is the optimal number of neighbors (K) for the KNN classifier?
Techniques Used:
Recursive Feature Elimination (RFE): To identify the most relevant features for building models.
K-Nearest Neighbors (KNN): Applied to classify loan approval outcomes, with hyperparameter tuning and performance metrics evaluation.
Grid Search and Cross-Validation: Used to optimize the hyperparameter K and explore performance across different distance metrics.
Results:
The RFE technique identified key features such as Credit Score, Annual Income, and Loan Amount as significant predictors for loan approval.
The KNN model’s performance varied depending on the choice of K and the distance metric. Euclidean distance generally provided the best accuracy and F1-score.
Through hyperparameter tuning, the optimal value of K for the KNN model was determined to be around K=7.
7. Conclusion
This project demonstrated the importance of feature selection in improving model performance and highlighted the impact of hyperparameters and distance metrics on classification accuracy. By combining grid search with cross-validation, the analysis successfully optimized the KNN model for predicting loan approval outcomes.

8. Contact
For any questions or feedback, please contact:

Name: Afnan Farib
Email: afnan.farib@students.mq.edu.au
