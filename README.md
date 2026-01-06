 Predicting-heart-disease
This project applies exploratory data analysis (EDA) and machine learning techniques to predict the presence or absence of heart disease based on clinical and demographic features.

Objective
To build and evaluate machine learning models that can accurately predict whether a patient has heart disease using structured clinical data.

Dataset Description
The dataset contains patient-level clinical and demographic features commonly associated with cardiovascular disease, including:
Age
Sex
Chest pain type
Resting blood pressure
Cholesterol level
Fasting blood sugar
ECG results
Maximum heart rate
Exercise-induced angina
Number of major blood vessels
Thalassemia status
Target variable indicating presence or absence of heart disease

Tools & Technologies
Programming Language: Python

Libraries:
Pandas, NumPy
Matplotlib, Seaborn
Scikit-learn

Techniques:
Exploratory Data Analysis (EDA)
Outlier detection using Interquartile Range (IQR)
Feature scaling
Machine Learning (KNN, Random Forest)
Cross-validation and model evaluation

Methodology
Exploratory Data Analysis
Data Preprocessing 
Model Development using K-Nearest Neighbors (KNN) with cross-validation and Random Forest classifier for comparison

Model Evaluation
Accuracy
Precision
Recall
F1-score
Confusion matrix
Feature importance analysis (Random Forest)

Key Results & Insights

The Random Forest model outperformed KNN in overall predictive performance.
High precision and recall indicate strong capability in identifying both heart disease and non-heart disease cases.
Number of major blood vessels and chest pain type were among the most influential features in predicting heart disease.
The model demonstrated a good balance between minimizing false positives and false negatives, which is critical in healthcare applications.

Conclusion

This project demonstrates how machine learning can be effectively applied to healthcare data for disease prediction. The Random Forest classifier showed strong reliability and interpretability, making it suitable for clinical decision-support scenarios. Further improvements could include handling real-world class imbalance and validating performance on external datasets.



