# Ship Engine Anomaly Detection

## Business Problem
Undetected engine faults in maritime vessels can disrupt logistics, increase
costs, and pose safety risks. This project applies anomaly detection techniques
to sensor data from a ship's engine (19,535 observations, 6 features) to
identify abnormal parameter combinations that may indicate potential malfunctions.

## Methods Used
- IQR (statistical, univariate) — outliers flagged when 2+ features breach bounds
- One-Class SVM (machine learning, multivariate) — hyperplane boundary approach
- Isolation Forest (machine learning, multivariate) — recursive partitioning approach
- PCA for dimensionality reduction to visualise detected anomalies

## Technologies Used
- Python, pandas, scikit-learn, matplotlib

## Results Achieved
- All three methods returned anomaly rates within the expected 1–5% range
- Isolation Forest and One-Class SVM both scattered anomalies throughout the
  main data cluster, with less than 50% overlap between any two methods
- Machine learning models outperformed IQR for this dataset due to their
  multivariate nature, capturing interactions between engine features
- Isolation Forest was faster to compute than One-Class SVM
- A key limitation was the unlabelled dataset — detected anomalies could not
  be validated without domain knowledge of actual engine fault history