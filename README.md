# K-Means Clustering Lab Assignment

## Overview
This project implements the **K-Means Clustering Algorithm from scratch** using only:

- NumPy
- Matplotlib
- Math

The implementation performs clustering on a 2D dataset, visualizes the results, and evaluates cluster quality using **Inertia (SSE)** and the **Elbow Method**.

---

## Student Information

| Item | Value |
|--------|--------|
| Student ID | 011320065 |
| Random Seed | 11320065 |
| Dataset | dataset.txt |
| Total Points | 373 |
| Tested K Values | 2, 4, 6, 7 |

---

## Project Workflow

### 1. Load Dataset
- Import required libraries.
- Read the dataset using `numpy.loadtxt()`.
- Verify dataset shape.

### 2. Min-Max Normalization
All features are scaled into the range `[0,1]` using:

```text
(x - min) / (max - min)
```

### Why Normalize?
Normalization ensures that no feature dominates distance calculations because of larger numerical values.

---

### 3. Euclidean Distance Function

Distance between two points:

```text
√((x₂ - x₁)² + (y₂ - y₁)²)
```

Used to determine the nearest cluster center for every data point.

---

### 4. Inertia (SSE)

Inertia is calculated as:

```text
Σ(distance(point, center)²)
```

Lower inertia indicates tighter and better clusters.

---

### 5. K-Means Algorithm

The algorithm follows these steps:

1. Randomly select K initial centers.
2. Assign each point to the nearest center.
3. Recalculate cluster centroids.
4. Measure centroid movement.
5. Repeat until convergence.

Convergence condition:

```text
total_shift < 1e-6
```

---

### 6. Visualization

The project generates:

- Cluster scatter plots
- Cluster centers shown as stars
- Separate visualization for:
  - K = 2
  - K = 4
  - K = 6
  - K = 7

Output:

```text
kmeans_result.png
```

---

### 7. Elbow Method

The elbow curve compares inertia values for different K values.

Output:

```text
elbow_curve.png
```

---

## Results

| K | Inertia (SSE) |
|---|---:|
| 2 | 20.573932 |
| 4 | 8.497120 |
| 6 | 4.694852 |
| 7 | 3.656628 |

### Analysis

- K=2 produces high inertia and poor cluster fitting.
- K=4 reduces inertia significantly.
- K=6 improves clustering further.
- K=7 gives only a small improvement over K=6.

### Recommended K

The elbow appears around:

```text
K = 4 or K = 6
```

These values provide the best trade-off between model simplicity and clustering quality.

---

## Project Structure

```text
.
├── dataset.txt
├── kmeans.py
├── kmeans_result.png
├── elbow_curve.png
└── README.md
```

---

## Libraries Used

```python
import numpy as np
import math
import matplotlib.pyplot as plt
```

---

## Key Learning Outcomes

- Data preprocessing with normalization
- Euclidean distance computation
- Manual implementation of K-Means
- Cluster visualization
- Inertia calculation
- Elbow method analysis

---

## Conclusion

This project demonstrates a complete implementation of K-Means clustering without using machine learning libraries. The algorithm successfully groups data points into clusters and uses the Elbow Method to identify an appropriate number of clusters.
