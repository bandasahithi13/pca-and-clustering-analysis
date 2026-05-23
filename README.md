# PCA 

This repository contains a machine learning project focused on dimensionality reduction using Principal Component Analysis (PCA) and clustering analysis using K-Means clustering. The project includes exploratory data analysis (EDA), preprocessing, PCA transformation, clustering evaluation, and comparative analysis between original and PCA-transformed datasets.

## File Included
- `PCA.ipynb` – Complete PCA and clustering workflow implemented in Jupyter Notebook

---

# Project Objective

The main objective of this project is to:
- Reduce dataset dimensionality using PCA
- Apply clustering techniques on original and transformed datasets
- Compare clustering performance before and after dimensionality reduction

---

# Tasks Performed

## 1. Exploratory Data Analysis (EDA)

Performed detailed analysis to understand dataset structure and feature behavior.

### Analysis Included
- Dataset loading
- Data type inspection
- Summary statistics
- Missing value analysis
- Correlation analysis

### Visualizations Used
- Histograms
- Box plots
- Density plots
- Correlation heatmaps

### Objectives
- Understand feature distributions
- Detect outliers
- Explore relationships between variables

---

# 2. Dimensionality Reduction using PCA

Applied Principal Component Analysis (PCA) to reduce dataset dimensionality.

## Steps Performed

### Feature Standardization
- Standardized numerical features
- Ensured mean = 0 and standard deviation = 1

### PCA Implementation
- Applied PCA transformation
- Reduced dimensionality while preserving variance

### Optimal Component Selection
Determined optimal principal components using:
- Scree Plot
- Cumulative Explained Variance

### Dataset Transformation
Converted original dataset into principal component space.

---

# 3. Clustering on Original Dataset

Applied clustering algorithm on original dataset.

## Clustering Technique Used
- K-Means Clustering

## Analysis Included
- Cluster formation
- Cluster visualization
- Performance evaluation

### Evaluation Metrics
- Silhouette Score
- Davies–Bouldin Index

---

# 4. Clustering on PCA-Transformed Dataset

Applied clustering algorithm on PCA-transformed data.

## Workflow
- Performed clustering on reduced-dimensional dataset
- Visualized PCA cluster distributions
- Compared cluster quality with original dataset

---

# 5. Comparative Analysis

Compared clustering results obtained from:
- Original dataset
- PCA-transformed dataset

## Analysis Included
- Cluster separation quality
- Dimensionality reduction impact
- Similarities and differences between clusters
- Visualization comparisons

---

# 6. Conclusion & Insights

Summarized findings from PCA and clustering analysis.

## Discussion Included
- Benefits of dimensionality reduction
- Trade-offs between PCA and original data clustering
- Practical implications in real-world analytics
- Recommendations for using PCA before clustering

---

# Technologies & Libraries Used
- Python 3
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Jupyter Notebook

---

# Machine Learning Concepts Covered
- Exploratory Data Analysis (EDA)
- Data Standardization
- Principal Component Analysis (PCA)
- Dimensionality Reduction
- K-Means Clustering
- Cluster Evaluation
- Silhouette Score
- Davies–Bouldin Index

---

# Learning Outcomes
This project helped develop understanding of:
- Dimensionality reduction techniques
- Clustering algorithms
- Feature transformation
- Cluster evaluation methods
- PCA interpretation
- Data visualization and analysis

---

# Conclusion
The project demonstrates how PCA can improve clustering efficiency and visualization while reducing dataset complexity. It also highlights the trade-offs between information retention and dimensionality reduction.

---

# Future Scope
- Advanced clustering algorithms
- Hierarchical clustering
- DBSCAN implementation
- Automated cluster optimization
- Real-world unsupervised learning applications

---

# Author
Sahithi