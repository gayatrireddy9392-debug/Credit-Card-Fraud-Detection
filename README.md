# Credit Card Fraud Detection

## Project Overview

This project uses Machine Learning to detect fraudulent credit card transactions.

The dataset contains highly imbalanced transaction data, where fraudulent transactions represent only a very small percentage of all transactions.

## Dataset

The Credit Card Fraud Detection dataset contains 284,807 transactions and 492 fraudulent transactions.

The target variable is:

- 0 = Genuine transaction
- 1 = Fraudulent transaction

## Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Logistic Regression
- Random Forest

## Methodology

1. Loaded the credit card transaction dataset.
2. Checked for missing values.
3. Analyzed the fraud and genuine transaction distribution.
4. Standardized the transaction Amount feature.
5. Removed the Time feature.
6. Split the dataset into training and testing sets using stratification.
7. Applied class balancing using class weights.
8. Trained Logistic Regression and Random Forest models.
9. Evaluated the models using Accuracy, Precision, Recall, F1 Score, ROC-AUC and PR-AUC.
10. Created a confusion matrix.
11. Analyzed the most important features using Random Forest.

## Random Forest Results

| Metric | Score |
|---|---:|
| Accuracy | 99.96% |
| Precision | 91.95% |
| Recall | 81.63% |
| F1 Score | 86.48% |
| ROC-AUC | 96.73% |
| PR-AUC | 86.64% |

## Confusion Matrix

The Random Forest model produced:

- True Negatives: 56,857
- False Positives: 7
- False Negatives: 18
- True Positives: 80

The model detected most fraudulent transactions while producing very few false alarms.

## Important Features

The top features identified by Random Forest were:

1. V10
2. V14
3. V4
4. V12
5. V11
6. V17
7. V3
8. V7
9. V16
10. V2

## Business Insights

Fraud detection models can help financial institutions identify suspicious transactions and reduce financial losses.

Since fraudulent transactions are rare, recall and precision are particularly important. A model should detect as many fraudulent transactions as possible while keeping false alarms low.

## Conclusion

The Random Forest model successfully detected fraudulent credit card transactions with strong performance. It achieved 99.96% accuracy, 91.95% precision, 81.63% recall and an F1 score of 86.48%.

The project demonstrates how Machine Learning can be applied to real-world financial fraud detection problems.

## How to Run

Install the required libraries:

pip install -r requirements.txt

Run the project:

python fraud_detection.py