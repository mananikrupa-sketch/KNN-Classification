# K-Nearest Neighbors (KNN) Classification

## Objective
The objective of this task is to understand and implement the K-Nearest Neighbors (KNN) algorithm for classification problems using the Iris dataset.

---

## Tools & Libraries Used

- Python
- Pandas
- NumPy
- Matplotlib
- Scikit-learn
- Jupyter Notebook

---

## Dataset

### Iris Dataset

The Iris dataset contains 150 flower samples belonging to three different species:

1. Iris Setosa
2. Iris Versicolor
3. Iris Virginica

Features used:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

Target:

- Species Classification

---

## Workflow

### 1. Import Required Libraries
Imported necessary libraries for data handling, visualization, preprocessing, model building, and evaluation.

### 2. Load Dataset
Loaded the Iris dataset using Scikit-learn.

### 3. Data Exploration
- Checked dataset shape
- Displayed first few records
- Examined features and target classes

### 4. Train-Test Split
Split the dataset into:
- 80% Training Data
- 20% Testing Data

### 5. Feature Normalization
Applied StandardScaler to normalize features because KNN is distance-based and sensitive to feature scales.

### 6. Build KNN Model
Implemented KNeighborsClassifier from Scikit-learn.

### 7. Model Training
Trained the KNN classifier using normalized training data.

### 8. Model Evaluation
Evaluated the model using:
- Accuracy Score
- Confusion Matrix

### 9. Experiment with Different K Values
Tested K values from 1 to 20 and recorded accuracy scores.

### 10. Accuracy vs K Visualization
Plotted Accuracy vs K graph to identify the optimal value of K.

### 11. Decision Boundary Visualization
Visualized decision boundaries using the first two features of the Iris dataset.

---

## Results

### Accuracy Score
The KNN model achieved excellent classification performance on the Iris dataset.

### Confusion Matrix
The confusion matrix was used to evaluate class-wise prediction performance.

### Accuracy vs K
All tested K values achieved high accuracy, indicating that the Iris dataset is well separated.

### Decision Boundary
The decision boundary visualization demonstrated how KNN divides the feature space into different class regions.

---

## Key Concepts Learned

- K-Nearest Neighbors (KNN)
- Instance-Based Learning
- Euclidean Distance
- Feature Scaling / Normalization
- Classification Problems
- Hyperparameter Tuning (K Selection)
- Confusion Matrix
- Decision Boundary Visualization

---

## Project Structure

KNN-Classification/

├── notebook/
│   └── knn_classification.ipynb
│
├── screenshots/
│   ├── accuracy_vs_k.png
│   ├── confusion_matrix.png
│   └── decision_boundary.png
│
├── requirements.txt
├── README.md
└── .gitignore

---

## Conclusion

KNN is a simple and effective supervised machine learning algorithm for classification tasks. Through this task, feature normalization, K selection, model evaluation, and decision boundary visualization were explored using the Iris dataset.