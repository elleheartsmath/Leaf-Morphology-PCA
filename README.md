# Leaf-Morphology-PCA
Utilize principal component analysis to identify plant species based on leaf shape.

# Project Overview
This project was completed for MATH 513. The objective here is to observe the results of principal component analysis on plant species identification using shape descriptors. 

# Data
Binary images of 100 plant species were obtained from the UCI Machine Learning Repository:
The https://archive.ics.uci.edu/dataset/241/one+hundred+plant+species+leaves+data+set

There are 1600 samples of leaves representing 100 species. The 64-dimensional shape descriptors are observed in this study. Download the dataset, extract the file data_Sha_64.txt, and put it in the same location as leaf_pca.py.

# Packages
-Python
-NumPy
-pandas
-Matplotlib
-scikit-learn

# Results

For this dataset, you should obtain:
-PC1 Variance: 73.38%
-PC2 Variance: 18.31%
-Total Explained Variance: 91.69
-Classification Accuracy with PCA: 40.62%
-Classification Accuracy without PCA: 63.44
