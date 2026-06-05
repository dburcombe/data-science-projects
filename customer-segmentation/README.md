# Customer Segmentation with Clustering

## Business Problem
Retail businesses benefit from understanding distinct customer groups 
to improve targeting and marketing strategies. This project segments 
customers from a trans-national e-commerce dataset (951,668 orders) 
into behavioural groups to surface actionable insights.

## Methods Used
- Feature engineering (20 → 5 features: Frequency, Recency, CLV, Avg Unit Cost, Age)
- K-means clustering (k=4, validated via Elbow, Silhouette, and Hierarchical methods)
- Dimensionality reduction for visualisation: PCA and t-SNE

## Technologies Used
- Python, pandas, scikit-learn, matplotlib, seaborn

## Results Achieved
- Identified two primary customer segments: high-value frequent buyers 
  (median age 47) and low-engagement customers (median age 57)
- t-SNE produced clear, separable cluster visualisations; PCA did not
- K-means proved computationally efficient but sensitive to skewed 
  distributions and outliers in the data.