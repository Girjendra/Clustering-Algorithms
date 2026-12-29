# Simple Clustering Algorithms

A collection of Python implementations and Jupyter notebooks exploring fundamental clustering algorithms in **unsupervised machine learning**. This repository contains practical demonstrations using small numerical examples and synthetic datasets, along with visualizations to understand how different clustering techniques work.

## Algorithms Covered

| No. | Algorithm | Notebook |
|---|---|---|
| 01 | K-Means Clustering | `01_K_Means.ipynb` |
| 02 | DBSCAN | `02_DBSCAN.ipynb` |
| 03 | Hierarchical Clustering | `03_Hierarchical_Clustering.ipynb` |
| 04 | Gaussian Mixture Models (GMM) | `04_Gaussian_Mixture_Models.ipynb` |
| 05 | Fuzzy C-Means Clustering | `05_Fuzzy_Clustering.ipynb` |

## What You'll Find

- **K-Means:** Cluster assignment, centroid calculation, cluster visualization, and the Elbow Method using WCSS.
- **DBSCAN:** Density-based clustering, noise-point identification, and K-distance graph visualization.
- **Hierarchical Clustering:** Agglomerative clustering, Ward linkage, and dendrogram visualization.
- **Gaussian Mixture Models:** Gaussian distributions, cluster predictions, membership probabilities, means, covariances, and weights.
- **Fuzzy C-Means:** Cluster centres, membership values, fuzzy partition coefficient, and conversion of fuzzy memberships into hard cluster labels.

## Repository Structure

```text
Clustering-Algorithms/
│
├── 01_K_Means.ipynb
├── 02_DBSCAN.ipynb
├── 03_Hierarchical_Clustering.ipynb
├── 04_Gaussian_Mixture_Models.ipynb
├── 05_Fuzzy_Clustering.ipynb
│
├── 01_K_Means.one
├── 02_DBSCAN.one
├── 03_Hierarchical_Clustering.one
├── 04_Gaussian_Mixture_Models.one
├── 05_Fuzzy_Clustering.one
├── 06_All_Clustering_Algorithms_summary.one
│
├── Open Notebook.onetoc2
├── requirements.txt
└── README.md
```

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/Girjendra/Clustering-Algorithms.git
cd Clustering-Algorithms
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open any of the five algorithm notebooks and run the cells to explore the implementations.

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Scikit-Fuzzy
- Jupyter Notebook

## Purpose

This repository documents my learning and practical exploration of clustering techniques. The examples use small numerical and synthetic datasets to understand the working, outputs, and visual behavior of different unsupervised learning algorithms.

## Author

**Girjendra Lodha**

[GitHub](https://github.com/Girjendra)
