# Iris Flower Clustering Analysis

## Project Overview

This project applies **K-Means Clustering** to the Iris dataset in order to identify natural groupings between flower species based on their sepal and petal dimensions.

The analysis combines:
- Exploratory Data Analysis (EDA)
- Feature Scaling
- Elbow Method optimization
- K-Means clustering
- Principal Component Analysis (PCA)
- Cluster profiling and interpretation

The main objective of the project was to explore how unsupervised learning techniques can identify patterns and relationships within multidimensional biological data.

---

# Dataset Information

The dataset used in this project is the well-known **Iris Dataset**, which contains measurements from three different flower species.

### Features:
- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

### Target:
Although the species labels exist in the original dataset, the clustering analysis was performed using an **unsupervised learning approach**, meaning the algorithm was not provided with species information during training.

---

# Technologies Used

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

# Methodology

## 1. Exploratory Data Analysis (EDA)

Initial exploratory analysis was performed to:
- Understand variable distributions
- Identify relationships between features
- Detect potential clustering patterns

Scatter plots and descriptive statistics were used during this stage.

---

## 2. Feature Scaling

Feature scaling was applied to ensure that all variables contributed equally to the clustering process and to prevent variables with larger magnitudes from dominating distance calculations.

---

## 3. Elbow Method

The Elbow Method was used to determine the optimal number of clusters by evaluating inertia across multiple K values.

The analysis suggested that **K = 4** provided a suitable balance between model complexity and cluster separation.

---

## 4. K-Means Clustering

K-Means clustering was applied using Scikit-learn to group flowers based on similarities between their petal and sepal measurements.

---

## 5. Principal Component Analysis (PCA)

PCA was used to reduce the four-dimensional dataset into two principal components for visualization purposes while preserving most of the dataset variance.

The PCA analysis revealed that:
- **PC1 was mainly influenced by petal dimensions**
- **PC2 was primarily influenced by sepal dimensions**

This suggests that petal-related features contribute more strongly to species differentiation.

---

## 6. Cluster Profiling

Radar charts were used to analyze the characteristic feature patterns associated with each cluster.

This allowed the identification of distinct flower profiles based on relative petal and sepal dimensions.

---

# Model Evaluation

The clustering model achieved a:

## Silhouette Score: 0.496

This score indicates a moderate cluster structure with reasonable separation between groups. While some overlap exists between certain clusters, the model was able to identify meaningful patterns within the dataset.

---

# Key Findings

- K-Means successfully identified meaningful flower groupings.
- Petal dimensions showed stronger influence on cluster separation compared to sepal dimensions.
- PCA visualization demonstrated clear separation between several clusters.
- Cluster profiling enabled interpretation of the defining characteristics associated with each cluster.

---

# Visualizations

The project includes:
- Exploratory scatter plots
- Elbow Method plot
- PCA cluster visualization
- Radar chart cluster profiling

---

# Future Improvements

Potential improvements for future versions of the project include:
- Comparing K-Means with other clustering algorithms
- Applying hierarchical clustering
- Using t-SNE or UMAP for dimensionality reduction
- Performing automated hyperparameter optimization
- Building an interactive dashboard for cluster exploration

---

# How to Run the Project

1. Clone the repository

```bash
git clone <your_repository_link>
```

2. Install dependencies

```bash
pip install -r requirements.txt
```

3. Run the Jupyter Notebook

```bash
jupyter notebook
```

---

# Author

Brayan Umaña

Aspiring Data Analyst / Data Science Student with a background in Chemistry and Quality Engineering within the Medical Device industry.