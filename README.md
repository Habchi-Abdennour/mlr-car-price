# Car Price Prediction using Multiple Linear Regression 🚗📈

## 📌 Project Overview
This project builds a **Multiple Linear Regression (MLR)** model to predict car prices in the US market based on various numerical and categorical features.

The project focuses on:
- Proper data preprocessing
- Correct handling of categorical variables using **One-Hot Encoding**
- Building a clean regression pipeline
- Evaluating model performance using **R² and RMSE**

This work is intended as a **learning and practice project**, emphasizing correct methodology rather than academic complexity.

---

## 🎯 Business Objective
- Understand which factors significantly affect car prices
- Analyze how car features influence pricing
- Build a baseline regression model that generalizes well

---

## 📂 Dataset
- **File:** `CarPrice_Assignment.csv`
- **Observations:** 205
- **Target Variable:** `price`

### Feature Types
- **Numerical:** wheelbase, enginesize, horsepower, curbweight, mpg, etc.
- **Categorical (Nominal):** fueltype, carbody, drivewheel, brand, etc.
- **Categorical (Ordinal):**
  - `doornumber` → two, four
  - `cylindernumber` → two, three, four, five, six, eight, twelve

---

## 🧹 Data Preprocessing

### 1️⃣ Feature Engineering
- Extracted `brand` from `CarName`
- Dropped irrelevant columns:
  - `car_ID`
  - `CarName`

### 2️⃣ Ordinal Encoding
Converted ordinal categorical variables to numeric values:
- `doornumber`
- `cylindernumber`

### 3️⃣ One-Hot Encoding
- Applied to nominal categorical variables
- Implemented using `OneHotEncoder(drop='first')`
- Handled via `ColumnTransformer`

⚠️ The target variable (`price`) was **never included** in preprocessing to avoid data leakage.

---

## 🧠 Model
- **Algorithm:** Multiple Linear Regression (OLS)
- **Library:** scikit-learn

---

## 📊 Model Evaluation

| Metric | Value |
|------|------|
| R² (Train) | ~0.97 |
| R² (Test) | ~0.88 |
| RMSE | ~1200 USD |

### Interpretation
- Strong explanatory power
- Good generalization on unseen data
- No severe overfitting
- Regularization was not required at this stage

---

## ❓ Why No Standardization?
- Linear Regression (OLS) is not sensitive to feature scaling
- No gradient-based optimization used
- One-hot encoded variables are already binary
- Scaling is more relevant for Ridge/Lasso or gradient-based models

---

## ❓ Why No Regularization?
- Baseline model performance is strong
- Train/Test performance gap is acceptable
- No instability observed in coefficients
- Regularization is applied only when necessary

---

## 🛠️ Tech Stack
- Python
- pandas
- scikit-learn
- Jupyter Notebook

---

## 📁 Repository Structure
