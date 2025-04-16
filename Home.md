# 📘 Understanding Hierarchical Clustering

Hierarchical Clustering is an **unsupervised learning algorithm** that builds a hierarchy of clusters by recursively merging or splitting existing groups. It’s commonly visualized using **dendrograms**, which show the nested structure of the clusters.

---

## 🧠 What Is Agglomerative Clustering?

This project uses **Agglomerative Clustering**, a bottom-up approach. Each data point starts as its own cluster, and pairs of clusters are merged as you move up the hierarchy.

---

## 🔢 Steps in Agglomerative Clustering

1. **Start with each point as a single cluster**  
2. **Compute distance matrix** between all clusters  
3. **Merge the two closest clusters** based on a linkage rule  
4. **Repeat** until all points are merged into one cluster

---

## 🔗 Linkage Criteria

The "linkage" method determines how distances between clusters are calculated:

- **Ward (used in this project)**: Minimizes the variance within each cluster  
- **Single**: Minimum distance between points in different clusters  
- **Complete**: Maximum distance between points in different clusters  
- **Average**: Mean distance between all pairs across clusters

> In this project, we use `Ward` linkage because it often results in more compact and spherical clusters.

---

## 🌲 Dendrograms

A **dendrogram** is a tree-like diagram that visualizes the merging process.

- Each leaf represents a data point  
- Each U-shaped link shows a cluster merge  
- The height of the U indicates the **distance (or dissimilarity)** between merged clusters

### 🔍 Choosing Number of Clusters
To choose the optimal number of clusters:
- Draw a **horizontal cut** through the longest vertical distance without intersecting another merge  
- The number of intersections = optimal number of clusters (e.g., 5)

---

## 📐 Distance Metric

Agglomerative clustering typically uses **Euclidean distance**, but other metrics (Manhattan, cosine, etc.) can also be used depending on the data type and scale.

---

## 💡 Why Use Hierarchical Clustering?

- No need to predefine number of clusters (unlike K-Means)  
- Visual, interpretable output via dendrogram  
- Suitable for small to medium datasets  
- Doesn’t assume spherical or equal-sized clusters

---

## 🛠️ Libraries Used

- `scipy.cluster.hierarchy` – for dendrogram and linkage  
- `sklearn.cluster.AgglomerativeClustering` – clustering model  
- `matplotlib` – visualizing the clusters and dendrogram

---

## 📚 Resources

- [Scikit-learn Docs – Agglomerative Clustering](https://scikit-learn.org/stable/modules/clustering.html#hierarchical-clustering)
- [SciPy – Hierarchical Clustering](https://docs.scipy.org/doc/scipy/reference/cluster.hierarchy.html)
- [Wikipedia – Hierarchical Clustering](https://en.wikipedia.org/wiki/Hierarchical_clustering)

---

