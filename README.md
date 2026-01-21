# 🏠 House Price Prediction using Machine Learning

## 📌 Project Overview
This project focuses on predicting **house prices** using **machine learning regression models**.  
The goal is to analyze housing features, perform data preprocessing and visualization, and build predictive models to estimate house prices accurately.

The project demonstrates the complete **machine learning pipeline**, including:
- Data loading
- Data preprocessing
- Feature scaling
- Exploratory Data Analysis (EDA)
- Model training
- Model evaluation and comparison

---

## 🎯 Project Objectives
- Understand relationships between housing features and price
- Perform Exploratory Data Analysis (EDA)
- Apply feature scaling and encoding techniques
- Build regression models for price prediction
- Compare model performance using evaluation metrics

---

## 📂 Dataset Information
- **Dataset Name**: Housing.csv
- **Records**: 545 houses
- **Target Variable**: `price`

### 🔢 Features Description
| Feature | Description |
|------|------------|
| price | House price (target variable) |
| area | Area of the house |
| bedrooms | Number of bedrooms |
| bathrooms | Number of bathrooms |
| stories | Number of floors |
| mainroad | Access to main road (yes/no) |
| guestroom | Guest room availability |
| basement | Basement availability |
| hotwaterheating | Hot water heating availability |
| airconditioning | Air conditioning availability |
| parking | Number of parking spaces |
| prefarea | Preferred area |
| furnishingstatus | Furnishing status |

---

## 🔧 Data Preprocessing
- Checked and confirmed **no missing values**
- Converted categorical variables (`yes/no`) into numerical format
- Encoded `furnishingstatus` into numeric labels
- Applied **StandardScaler (Z-score normalization)** on numerical features
- Verified data types for model readiness

---

## 📊 Exploratory Data Analysis (EDA)
- Correlation heatmap to understand relationships between variables
- Histograms for all features to analyze distributions
- Scatter plots between important features and house prices
- Identified strong influence of features such as:
  - Area
  - Bathrooms
  - Air conditioning
  - Parking

---

## 🧠 Machine Learning Models Used

### 🔹 Linear Regression
- Used as a baseline regression model
- Captures linear relationships between features and price

### 🔹 Decision Tree Regressor
- Implemented with **GridSearchCV**
- Tuned hyperparameters such as:
  - max_depth
  - min_samples_split
  - min_samples_leaf
  - max_features
  - criterion

### 🔹 SGD Regressor
- Implemented using gradient descent optimization
- Demonstrated prediction using both `predict()` and `numpy.dot()`

---

## 📈 Model Evaluation
Models were evaluated using **R² Score**:

| Model | R² Score |
|-----|----------|
| Linear Regression | ~0.65 |
| Decision Tree Regressor | ~0.49 |

- Linear Regression performed better on this dataset
- Scatter plots of **Predicted vs Actual values** were used for visual evaluation

---

## 📊 Visualizations
- Correlation heatmap
- Feature histograms
- Predicted vs actual price scatter plots
- Target vs prediction comparison plots

---

## 🛠️ Technologies & Libraries Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

---

## ▶️ How to Run the Project
1. Clone the repository
2. Place `Housing.csv` in the project directory
3. Open the Jupyter Notebook
4. Run all cells sequentially

---

## 📈 Future Improvements
- Use ensemble models (Random Forest, Gradient Boosting)
- Perform feature selection
- Improve performance using hyperparameter tuning
- Deploy the model using Flask or FastAPI

---

## 👤 Author
**Yash Bhupesh Aware**  
Engineering Student | AIML Enthusiast

---

## 📜 License
This project is for educational and academic purposes only.
