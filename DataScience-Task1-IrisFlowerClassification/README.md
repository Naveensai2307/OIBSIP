# Iris Flower Classification using Machine Learning

## 📌 Project Overview

This project is developed as part of the **Oasis Infobyte Data Science Internship**.

The objective of this project is to build a Machine Learning Classification model capable of identifying the species of an Iris flower based on its physical measurements.

The Iris dataset is one of the most popular datasets in Machine Learning and is available directly in the **Scikit-Learn** library.

The project demonstrates the complete Machine Learning workflow, including:

- Data Loading
- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Selection Discussion
- Data Preprocessing
- Model Building
- Model Evaluation
- Performance Comparison
- Best Model Selection

---

# 🎯 Objective

To classify an Iris flower into one of the following species:

- Iris Setosa
- Iris Versicolor
- Iris Virginica

using four flower measurements:

- Sepal Length
- Sepal Width
- Petal Length
- Petal Width

---

# 📂 Dataset Description

The project uses the built-in **Iris Dataset** available in the Scikit-Learn library.

```python
from sklearn.datasets import load_iris
```

### Dataset Information

| Attribute | Details |
|------------|----------|
| Dataset | Iris Dataset |
| Source | Scikit-Learn |
| Number of Samples | 150 |
| Number of Features | 4 |
| Number of Classes | 3 |
| Target Variable | Species |

### Input Features

| Feature | Description |
|----------|-------------|
| Sepal Length (cm) | Length of sepal |
| Sepal Width (cm) | Width of sepal |
| Petal Length (cm) | Length of petal |
| Petal Width (cm) | Width of petal |

### Target Classes

- Setosa
- Versicolor
- Virginica

---

# 🛠 Technologies Used

- Python 3.13
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

---

# 📦 Installation Steps

## Step 1

Clone the repository

```bash
git clone https://github.com/Naveensai2307/OIBSIP.git
```

## Step 2

Navigate into the project folder

```bash
cd Iris-Flower-Classification
```

## Step 3

Install the required libraries

```bash
pip install numpy 
pip install pandas 
pip install matplotlib 
pip install seaborn 
pip install scikit-learn
`

## Step 4

Launch Jupyter Notebook

```bash
jupyter notebook
```

## Step 5

Open

```
Iris_Flower_Classification.ipynb
```

and run all cells.

---

# 🔄 Project Workflow

The project follows a complete Machine Learning pipeline.

### Step 1 : Import Required Libraries

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

↓

### Step 2 : Load Dataset

- Load Iris dataset from Scikit-Learn

↓

### Step 3 : Exploratory Data Analysis (EDA)

- Dataset Shape
- Dataset Information
- Data Types
- Missing Values
- Duplicate Values
- Statistical Summary

↓

### Step 4 : Data Visualization

- Pair Plot / Scatter Plot
- Box Plot
- Correlation Heatmap

↓

### Step 5 : Feature Selection Discussion

#### which features are most discriminative?

From the visualizations:
Most discriminative features are

- Petal Length

- Petal Width

#### Reason
These provide the clearest separation among species.

Least discriminative
Sepal Width

#### Summary
The Iris dataset contains four features: Sepal Length, Sepal Width, Petal Length, and Petal Width. Based on the pairplots, Petal Length and Petal Width show the clearest separation among the three Iris species. In contrast, Sepal Width and Sepal Length exhibit greater overlap between species. Therefore, Petal Length and Petal Width are the most discriminative features for this classification task.

↓

### Step 6 : Split Dataset

Train-Test Split

- Training Data : 80%
- Testing Data : 20%

↓

### Step 7 : Train Machine Learning Models

Two classification models were trained:

- Logistic Regression
- Random Forest Classifier

↓

### Step 8 : Model Evaluation

Each model was evaluated using:

- Accuracy Score
- Confusion Matrix
- Precision
- Recall
- F1-Score

↓

### Step 9 : Model Comparison

Both models were compared based on their performance metrics.

↓

### Step 10 : Best Model Selection

The model with the highest accuracy and best evaluation metrics was selected as the final model.

---

# 📊 Results

## Logistic Regression

| Metric | Value |
|---------|-------|
| Accuracy | **96.67%** |
| Precision | 0.97 |
| Recall | 0.97 |
| F1 Score | 0.97 |

---

## Random Forest Classifier

| Metric | Value |
|---------|-------|
| Accuracy | **93.33%** |
| Precision | 0.93 |
| Recall | 0.93 |
| F1 Score | 0.93 |

---

## 🏆 Best Performing Model

After evaluating both models,

**Logistic Regression** achieved the highest classification performance.

### Why Logistic Regression?

- Highest Accuracy (96.67%)
- Highest F1 Score (0.97)
- Better Precision and Recall
- Only one misclassification in the confusion matrix
- Better overall generalization on the test dataset

Therefore,

**Logistic Regression** is selected as the final model.

---

# 📷 Screenshots

Include screenshots of the following:

```
Dataset Preview

Pair Plot / Scatter Plot

Box Plot

Logistic Regression Accuracy

Logistic Regression Confusion Matrix

Logistic Regression Classification Report

Random Forest Accuracy

Random Forest Confusion Matrix

Random Forest Classification Report
```

Example Folder Structure

```
Images/

├── pairplot.png

├── box plot _ sepal length.png

├── box plot _ sepal width.png

├── box plot _ petal length.png

├── box plot _ petal width.png

├── Logistic Regression Accuracy.png

├── Logistic Regression Confusion Matrix.png

├── Logistic Regression Classification Report.png

├── Random Forest Accuracy.png

├── Random Forest Confusion Matrix.png

├── Random Forest Classification Report.png
```

---

# 📈 Future Improvements

Some possible enhancements include:

- Train additional Machine Learning models such as Support Vector Machine (SVM), Decision Tree, K-Nearest Neighbors (KNN), and XGBoost.
- Perform Hyperparameter Tuning using GridSearchCV or RandomizedSearchCV.
- Apply Cross-Validation for more robust model evaluation.
- Develop a Streamlit web application for real-time Iris flower prediction.
- Save the trained model using Joblib or Pickle for deployment.
- Deploy the application using Streamlit Cloud, Render, or Heroku.

---

# 📁 Project Structure

```
DataScience-Task1-IrisFlowerClassification/

├── Iris_Flower_Classification.ipynb

├── README.md

├── Images/

├── pairplot.png

├── box plot _ sepal length.png

├── box plot _ sepal width.png

├── box plot _ petal length.png

├── box plot _ petal width.png

├── Logistic Regression Accuracy.png

├── Logistic Regression Confusion Matrix.png

├── Logistic Regression Classification Report.png

├── Random Forest Accuracy.png

├── Random Forest Confusion Matrix.png

├── Random Forest Classification Report.png


```

---

# 📚 Libraries Used

- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-Learn

---

# 🎓 Learning Outcomes

After completing this project, I learned:

- Exploratory Data Analysis (EDA)
- Data Visualization
- Feature Selection
- Classification Algorithms
- Model Evaluation
- Confusion Matrix Interpretation
- Precision, Recall & F1-Score
- Machine Learning Workflow

---

# 👨‍💻 Author Details

**Name:** Naveen Sai Kumar Aduri

**Internship:** Oasis Infobyte – Data Science Internship

**Project:** Iris Flower Classification

**GitHub:** https://github.com/Naveensai2307/OIBSIP

**LinkedIn:** https://www.linkedin.com/in/naveen-sai-kumar-aduri-628001186/

---