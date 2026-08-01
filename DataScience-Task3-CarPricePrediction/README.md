# 🚗 Car Price Prediction using Machine Learning

## 📌 Project Overview

The **Car Price Prediction using Machine Learning** project aims to develop a regression model that accurately predicts the selling price of used cars based on various vehicle attributes. The project follows a complete machine learning workflow, including data cleaning, feature engineering, exploratory data analysis (EDA), data preprocessing, model training, evaluation, and feature importance analysis to identify the most suitable regression model for predicting car prices. This project aims to build a predictive model that estimates the selling price accurately, helping both buyers and sellers make better decisions.

Two regression models—**Linear Regression** and **Random Forest Regressor**—were trained and evaluated using standard regression metrics. The Random Forest Regressor achieved the best performance and was selected as the final model.

---

## 📂 Dataset Description

The dataset contains information about used cars collected from the **CarDekho** platform.

### Dataset Features

| Feature | Description |
|---------|-------------|
| name | Name of the car |
| year | Manufacturing year |
| selling_price | Selling price of the car (Target Variable) |
| km_driven | Total kilometers driven |
| fuel | Fuel type (Petrol, Diesel, CNG, LPG) |
| seller_type | Type of seller (Dealer, Individual, Trustmark Dealer) |
| transmission | Transmission type (Manual/Automatic) |
| owner | Number/type of previous owners |
| mileage(km/ltr/kg) | Mileage of the vehicle |
| engine | Engine capacity (CC) |
| max_power | Maximum engine power |
| seats | Number of seats |

### Feature Engineering

The following new features were created:

- **Car Age** = Current Year − Manufacturing Year
- **Brand** = Extracted from the first word of the car name

---

## 🛠️ Technologies Used

- Python
- Jupyter Notebook
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Scikit-learn

---

## ⚙️ Installation Steps

### 1. Clone the repository

```bash
git clone https://github.com/Naveensai2307/OIBSIP.git
```

### 2. Navigate to the project folder

```bash
cd OIBSIP/DataScience-Task3-CarPricePrediction
```

### 3. Install required libraries

```bash
pip install numpy pandas matplotlib seaborn scikit-learn
```

### 4. Launch Jupyter Notebook

```bash
jupyter notebook
```

### 5. Open

```
Car_Price_Prediction_with_Machine_Learning.ipynb
```

Run all the notebook cells sequentially.

---

# 🔄 Project Workflow

### Step 1: Import Libraries

Imported all the required Python libraries for data analysis, visualization, preprocessing, and machine learning.

---

### Step 2: Load Dataset

- Loaded the CarDekho dataset
- Examined dataset structure
- Displayed sample records

---

### Step 3: Data Cleaning

Performed data preprocessing by:

- Handling missing values
- Removing duplicate records
- Standardizing categorical values
- Converting numerical columns into appropriate data types

---

### Step 4: Feature Engineering

Created additional useful features:

- Car Age
- Brand Name

---

### Step 5: Exploratory Data Analysis (EDA)

Performed data visualization using:

- Selling Price Distribution
- Price vs Fuel Type Box Plot
- Price vs Car Age Scatter Plot
- Feature Correlation Heatmap

---

### Step 6: Data Preprocessing

- One-Hot Encoding for categorical variables
- Train-Test Split (80:20)

---

### Step 7: Model Training

Implemented two regression models:

- Linear Regression
- Random Forest Regressor

---

### Step 8: Model Evaluation

Models were evaluated using:

- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R² Score

---

### Step 9: Feature Importance

Generated a Feature Importance chart for the best-performing model (Random Forest Regressor).

---

## 📊 Results

### Model Performance Comparison

| Model | MAE | RMSE | R² Score |
|------|------------:|-------------:|---------:|
| Linear Regression | 165424.44 | 237340.06 | 0.6803 |
| Random Forest Regressor | **73609.25** | **134448.08** | **0.8974** |

### Best Performing Model

✅ **Random Forest Regressor**

Performance:

- MAE: **73,609.25**
- RMSE: **134,448.08**
- R² Score: **0.8974**

The Random Forest Regressor outperformed the Linear Regression model by achieving lower prediction errors and a significantly higher R² score, making it the preferred model for predicting used car prices.

---

## 📸 Screenshots

Include screenshots of the following notebook outputs:

- Scatter plot selling price vs car age
- Box plot selling price vs fuel type
- Histogram plot Distribution of Selling Prices
- Feature Correlation Heatmap
- Feature Importance
- Random Forest Regression Model Evaluation
- Linear Regression Model Evaluation
- Model Comparison

Example folder structure:

```
screenshots/
│── Box plot selling price vs fuel type.png
│── Scatter plot selling price vs car age.png
│── Histogram plot Distribution of Selling Prices.png
│── Feature Correlation Heatmap.png
│── Feature Importance.png
│── Random Forest Regression Model Evaluation.png
│── Linear Regression Model Evaluation.png
│── Model Comparisons.png

```

---

## 🚀 Future Improvements

Future enhancements for this project include:

- Hyperparameter tuning using GridSearchCV or RandomizedSearchCV.
- Implement additional regression models such as XGBoost, LightGBM, and CatBoost.
- Perform advanced feature engineering for improved prediction accuracy.
- Develop a Streamlit or Flask web application for real-time car price prediction.
- Deploy the trained model on cloud platforms for online access.
- Use larger and more diverse datasets to improve model generalization.

---


---

# 👨‍💻 Author Details

**Name:** Naveen Sai Kumar Aduri

**Internship:** Oasis Infobyte – Data Science Internship

**Task:** Task 3 – Car Price Prediction using Machine Learning

**GitHub:** https://github.com/Naveensai2307/OIBSIP

**LinkedIn:** https://www.linkedin.com/in/naveen-sai-kumar-aduri-628001186/

---
