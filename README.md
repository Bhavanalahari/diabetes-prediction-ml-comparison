# Diabetes Prediction using Machine Learning Models

## Project Overview
This project focuses on predicting diabetes using multiple machine learning algorithms and comparing their performance under different real-world healthcare scenarios. The study evaluates Support Vector Machine (SVM), Random Forest, Neural Networks, and Ensemble Learning techniques using the Pima Indians Diabetes Dataset.

---

## Technologies Used
- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Machine Learning Models
- Support Vector Machine (SVM)
- Random Forest Classifier
- Neural Network (MLP)
- Voting Ensemble Classifier

---

## Project Workflow
1. Data Collection
2. Data Cleaning & Preprocessing
3. Outlier Detection using IQR
4. Feature Scaling
5. Model Training
6. Model Evaluation
7. Feature Subset Analysis
8. Ensemble Learning

---

## Experimental Phases
### Phase 1 — Full Clinical Setting
- Used all clinical features
- Compared model performance using Accuracy, Precision, Recall, and Confusion Matrix

### Phase 2 — Mobile-Limited Setting
- Removed laboratory-dependent features
- Evaluated model performance under limited-feature conditions

### Phase 3 — Robustness Analysis
- Tested multiple feature subsets
- Analyzed model stability and feature importance

### Phase 4 — Ensemble Learning
- Combined SVM, Random Forest, and Neural Network using Voting Classifier
- Improved prediction reliability and stability

---

## Key Insights
- Glucose is the most important feature for diabetes prediction.
- Random Forest performs better in limited-feature scenarios.
- Neural Networks show strong robustness across feature subsets.
- Ensemble learning improves prediction stability and reliability.

---

## Files Included
- Diabetes_Prediction_Project_Code.ipynb → Complete ML implementation
- diabetes.csv → Dataset used for analysis
- Diabetes_Prediction_Project_Final Report.pdf → Detailed project report

---

## Conclusion
This project demonstrates how machine learning models can be effectively applied in healthcare analytics for diabetes prediction. The study highlights the importance of feature selection, model comparison, and ensemble learning for building reliable predictive healthcare systems.
