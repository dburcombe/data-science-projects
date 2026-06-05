# Student Dropout Prediction with Supervised Learning

## Business Problem
A 28% increase in UK students taking out loans before dropping out was recorded
between 2018-23, highlighting a critical need for educational providers to identify
at-risk students early. This project builds predictive models to classify whether a
student will complete their course using data from Study Group, an international
student education provider (25,060 entries).

## Methods Used
- Data preprocessing: handling high cardinality, missing values, and mixed data types
- Staged feature introduction (applicant info → student engagement → academic performance)
- XGBoost (baseline + hyperparameter tuned via Random Search)
- Artificial Neural Networks (baseline + hyperparameter tuned via Random Search)
- Model evaluation: accuracy, precision, recall, F1, AUC; confusion matrices

## Technologies Used
- Python, pandas, scikit-learn, XGBoost, TensorFlow/Keras, matplotlib

## Results Achieved
- XGBoost outperformed neural networks across all stages and metrics
- Both models improved significantly as more student journey data was introduced,
  with stage 3 (academic performance) yielding the strongest results
  (XGBoost accuracy: 0.974, AUC: 0.993)
- Class imbalance in the target variable inflated evaluation metrics;
  dropout prediction (minority class) remained the harder classification task
- Neural networks underperformed on this tabular dataset relative to XGBoost,
  consistent with literature on deep learning limitations with structured data