# ML-Clustering

# Objective

This project demonstrates unsupervised machine learning techniques using KMeans Clustering and Hierarchical Clustering on the Iris dataset. The purpose is to group similar data points without predefined labels and visualize the clustering results.

# Dataset

The Iris dataset from sklearn.datasets is used for the evaluation, which contains 150 samples of iris flowers with four features each (sepal length, sepal width, petal length, petal width).

# 1. Loading and Preprocessing

Load the dataset from sklearn.datasets.

Handle missing values and perform feature scaling.

Explanation of preprocessing steps included.

# 2. Clustering Techniques Implemented

a) KMeans Clustering


KMeans is a centroid-based clustering algorithm that assigns data points to clusters based on proximity to centroids.

This project applies KMeans with 3 clusters (as there are 3 species of iris).

The results are visualized using scatter plots.

* Scatterplot
  <img width="756" height="497" alt="409661905-473cba8a-3b1f-49c0-ac37-d88e26c48dcb" src="https://github.com/user-attachments/assets/4d52d642-74e7-456e-a133-0cef5b9d011e" />

 # b) Hierarchical Clustering

Hierarchical clustering creates a tree-like structure of nested clusters.


This project applies Agglomerative Clustering with 3 clusters using the Ward linkage method.


A Scatterplot dendrogram is generated to visualize the hierarchical relationships between clusters.


* Scatterplot
  <img width="735" height="466" alt="409662872-c9f92354-d0df-465a-bf49-a6d14065cbfb" src="https://github.com/user-attachments/assets/c56e1519-6ef4-45d7-9bcc-56f1a63b9d4b" />

  * Dendrogram

<img width="885" height="480" alt="Dendrogram" src="https://github.com/user-attachments/assets/8f161f74-4608-4643-8aca-dbde5a91f9e1" />

# Results

KMeans and Hierarchical Clustering successfully group the Iris dataset into three distinct clusters.

The clustering results confirm that the dataset has natural groupings corresponding to different iris species.

# Requirements

# Tools

Jupyter Notebook

# Python Libraries

pandas

numpy

matplotlib

sklearn

seaborn

scipy

# How to Use

Clone this repository..

Open and run the project notebook.

# Conclusion

This project highlights the effectiveness of unsupervised learning in identifying patterns in data. Both KMeans and Hierarchical Clustering demonstrate that the Iris dataset has well-separated clusters, making it as the example for applying clustering algorithms.


