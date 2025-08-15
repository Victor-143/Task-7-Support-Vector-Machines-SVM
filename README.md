# Task 7: Support Vector Machines (SVM)

## Objective
Use Support Vector Machines (SVMs) for linear and non-linear classification.  
This task involves loading a dataset, training SVM models with different kernels, visualizing decision boundaries, tuning hyperparameters, and evaluating the model using cross-validation.

---

## 1. Load and Prepare a Dataset for Binary Classification
- **Purpose:** The first step in any machine learning task is to acquire data and prepare it for the model.
- **Process:**
  - Choose a dataset with two distinct classes (binary classification).
  - Handle missing values if present.
  - Separate features (X) and labels (y).
  - Perform feature scaling (e.g., Standardization) since SVMs are sensitive to the scale of features.
- **Example Dataset:** The Breast Cancer dataset is a popular choice for binary classification.

---

## 2. Train an SVM with Linear and RBF Kernel
- **SVM Overview:**  
  Support Vector Machines classify data by finding the optimal hyperplane that separates classes with the maximum margin.
- **Kernels:**
  - **Linear Kernel:** Suitable when data is linearly separable; finds a straight-line (or hyperplane) boundary.
  - **RBF (Radial Basis Function) Kernel:** Maps data to a higher-dimensional space for non-linear separation.
- **Training:**
  - Choose kernel type (`linear` or `rbf`).
  - Train the model on the prepared dataset.
  - Use a regularization parameter **C** to control the trade-off between maximizing margin and minimizing misclassification.

---

## 3. Visualize Decision Boundary using 2D Data
- **Purpose:** Visualizations help in understanding how the model is classifying data.
- **Process:**
  - Select two features from the dataset to plot in 2D.
  - Plot the data points for each class.
  - Use contour plots to visualize decision boundaries created by the SVM.
- **Note:** Visualization is easier and more meaningful when only two features are used.

---

## 4. Tune Hyperparameters like C and Gamma
- **C (Regularization Parameter):**
  - High C → Focus on classifying all training examples correctly, possibly at the cost of a smaller margin.
  - Low C → Larger margin, allows some misclassification for better generalization.
- **Gamma (for RBF Kernel):**
  - High gamma → Each point’s influence is smaller; leads to more complex decision boundaries and potential overfitting.
  - Low gamma → Broader influence, smoother decision boundaries.
- **Tuning Methods:**
  - Use Grid Search or Random Search to explore multiple values for C and gamma.
  - Evaluate each combination using cross-validation.

---

## 5. Use Cross-Validation to Evaluate Performance
- **Purpose:** To estimate the model's performance on unseen data and reduce overfitting risk.
- **Process:**
  - Split the dataset into k folds (e.g., k=5).
  - For each fold, train on k-1 folds and test on the remaining fold.
  - Average the performance scores across all folds.
- **Metrics:** Accuracy, precision, recall, and F1-score can be used depending on the problem’s requirements.

---

## Summary
This task demonstrates:
1. Preparing a dataset for binary classification.
2. Training SVM models with both linear and non-linear kernels.
3. Visualizing decision boundaries for 2D data.
4. Tuning SVM hyperparameters for optimal performance.
5. Validating model performance using cross-validation.

---

**Tools Used:**  
- **Scikit-learn** for SVM model implementation, hyperparameter tuning, and cross-validation.  
- **NumPy** for numerical computations.  
- **Matplotlib** for visualizing decision boundaries.

**Recommended Dataset:** Breast Cancer Dataset (available via `sklearn.datasets.load_breast_cancer`).
