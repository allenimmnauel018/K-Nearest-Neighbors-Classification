# KNN Classification on Iris Dataset with PCA Visualization

## Overview

This project demonstrates how to apply the **K-Nearest Neighbors (KNN)** algorithm to classify the **Iris dataset**, along with **Principal Component Analysis (PCA)** for dimensionality reduction and decision boundary visualization.


---

## Features

* **Data Preprocessing:**

  * Load the Iris dataset from CSV.
  * Encode categorical labels into numerical format.
  * Standardize features.
* **KNN Model Training:**

  * Search for the best `k` value (1 to 10) based on accuracy.
  * Train the model using the optimal `k`.
* **Evaluation:**

  * Compute accuracy score.
  * Display a confusion matrix with proper labels.
* **PCA + Visualization:**

  * Reduce feature space to 2D using PCA.
  * Plot decision boundaries for the trained KNN model.
  * Visualize train/test points with different markers.

---

## Requirements

Install the dependencies before running the notebook:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

---

## How to Run

1. Open the `.ipynb` file in **Jupyter Notebook** or **JupyterLab**.
2. Ensure the dataset file `Iris.csv` is in the same directory.
3. Run all cells sequentially.
4. Observe:

   * Accuracy for different `k` values.
   * Confusion matrix.
   * PCA decision boundary plot.

---


## Output Examples

### Confusion Matrix

A heatmap showing correct and incorrect predictions for each Iris species.

### Decision Boundary Plot

A PCA-based visualization of the KNN classifier's decision regions, with:

* Training points (circles)
* Test points (stars)
* Class regions in different colors

---

## Dataset

The dataset used is the famous **Iris dataset** containing:

* Sepal length
* Sepal width
* Petal length
* Petal width
* Species (Setosa, Versicolor, Virginica)

---

## Author

Developed by **Jenish Allen Immanuel J💙**.
