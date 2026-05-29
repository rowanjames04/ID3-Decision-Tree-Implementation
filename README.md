# ID3 Decision Tree Implementation

This repository contains a from-scratch implementation of the ID3 (Iterative Dichotomiser 3) Decision Tree algorithm, applied to the classic Iris dataset.

## 🚀 Overview
The goal of this project is to implement a classification model that can categorize Iris flowers into three species based on their sepal and petal measurements. The implementation focuses on the core theoretical components of decision trees, including entropy calculation, information gain, and recursive tree construction.

## 🛠️ Key Features
- **Custom ID3 Implementation**: A purely Python/NumPy implementation of the ID3 algorithm.
- **Continuous Data Handling**: Supports numerical features by finding the optimal binary threshold for each split.
- **Stratified Dataset Splitting**: Ensures balanced class distribution between training and testing sets.
- **Visualisation**: Includes a custom plotting tool to render the resulting decision tree, making the learned rules fully interpretable.
- **Evaluation**: Tested on the Iris dataset with accuracy reporting.

## 📦 Requirements
To run the implementation, you will need:
- Python 3.x
- NumPy
- Scikit-learn (for loading the Iris dataset)
- Matplotlib (for tree visualization)

## 📖 How to Run
1. Clone the repository:
   ```bash
   git clone https://github.com/rowanjames04/ID3-Decision-Tree-Implementation.git
   cd ID3-Decision-Tree-Implementation
   ```
2. Open the `ID3DecisionTree_ML_A2.ipynb` notebook in Jupyter Lab, Jupyter Notebook, or Google Colab.
3. Run the cells sequentially to train the model and view the visualized tree.

## 🧠 Theoretical Basis
The model uses **Entropy** to measure data impurity and **Information Gain** to select the best feature for splitting at each node. This recursive process continues until the nodes are pure or specific stopping criteria are met, creating a piecewise representation of the hypothesis space.

---
*Footnote: This project was developed as part of a university assignment for a Machine Learning course.*
