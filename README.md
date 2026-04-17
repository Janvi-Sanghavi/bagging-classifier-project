Bagging Classifier on Iris Dataset

📌 Project Overview

This project implements a Bagging Classifier using the famous Iris dataset to improve classification performance. It also compares the results with a basic Decision Tree Classifier to demonstrate how ensemble learning enhances model stability and accuracy.

🎯 Objectives

Implement a Decision Tree Classifier as a baseline model
Apply Bagging (Bootstrap Aggregating) technique
Compare model performance
Understand variance reduction using ensemble learning

📂 Dataset

Dataset Used: Iris Dataset (from Scikit-learn)
Total Samples: 150
Features:
Sepal Length
Sepal Width
Petal Length
Petal Width
Target Classes:
Setosa
Versicolor
Virginica

⚙️ Technologies Used

Python
Scikit-learn
NumPy

🧪 Methodology

1. Data Loading
Loaded dataset using load_iris() from Scikit-learn
2. Train-Test Split
Split data into:
80% Training
20% Testing
Used random_state=42 for reproducibility
3. Baseline Model
Applied Decision Tree Classifier
Trained on training data
Evaluated using accuracy score
4. Ensemble Model (Bagging)
Used BaggingClassifier with:
Base Estimator: Decision Tree
Number of Estimators: 100
Max Samples: 80%
OOB Score enabled

📊 Model Performance

🌳 Decision Tree Accuracy

Accuracy calculated using test data

🎯 Bagging Classifier

Improved performance using multiple models
Out-of-Bag (OOB) Score used for validation

📈 Results

Bagging Classifier provides more stable predictions
Reduces overfitting compared to a single Decision Tree
Demonstrates effectiveness of ensemble learning

💡 Key Learnings

Difference between single model vs ensemble model
How Bagging reduces variance
Importance of multiple estimators
Practical use of OOB score

🚀 Future Improvements

Compare with Random Forest
Perform hyperparameter tuning
Add visualization (confusion matrix, graphs)
Deploy model using Flask or Streamlit

👩‍💻 Author

Janvi Sanghavi
