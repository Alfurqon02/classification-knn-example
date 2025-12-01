# Data Mining Course Exercise: KNN Classification

This repository contains the solution for the Data Mining course exercise on classification using the K-Nearest Neighbors (KNN) algorithm.

## Project Overview

The goal of this project is to perform classification on the **Iris Dataset** using the KNN algorithm with **k=5**. The project demonstrates data loading, preprocessing, model training, evaluation, and validation using Cross-Validation.

## Dataset

The dataset used is the famous [Iris Dataset](https://archive.ics.uci.edu/dataset/53/iris) from the UCI Machine Learning Repository.
It contains 150 samples of iris flowers, with 4 features each:
1. Sepal Length
2. Sepal Width
3. Petal Length
4. Petal Width

Target Classes:
- Iris-setosa
- Iris-versicolor
- Iris-virginica

## Files

- `knn_classification.ipynb`: The Jupyter Notebook containing the complete Python code for the analysis.
- `iris/`: Directory containing the dataset files (`iris.data`, etc.).

## Implementation Details

The solution is implemented in Python using the `scikit-learn` library.

### Steps Covered:
1. **Data Loading**: Reading the raw data from `iris/iris.data`.
2. **Data Splitting**: Splitting the dataset into Training (80%) and Testing (20%) sets.
3. **Model Training**: Training a KNN classifier with `n_neighbors=5`.
4. **Evaluation**:
   - Calculating accuracy on the test set.
   - Generating a detailed Classification Report (Precision, Recall, F1-Score).
5. **Cross-Validation**: Performing 10-fold Cross-Validation to ensure the model's robustness and verify the accuracy.

## Results

- **Test Set Accuracy**: The model achieved high accuracy (typically 96%-100%) on the 20% test split.
- **Cross-Validation**: 10-fold cross-validation confirms the model's stability with a high mean accuracy (approx. 96.67%).
