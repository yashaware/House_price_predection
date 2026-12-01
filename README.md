<div align="center">
# 🏠 House Price Prediction
### Regression · EDA · Feature Engineering · Model Comparison
Predict house prices from property characteristics using supervised machine learning.
![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-ML-F7931E?style=for-the-badge&logo=scikit-learn&logoColor=white) ![Jupyter](https://img.shields.io/badge/Jupyter-Notebook-F37626?style=for-the-badge&logo=jupyter&logoColor=white)
</div>
---
## Overview
This project builds a supervised-learning workflow to estimate house prices from property attributes.
## 🎯 Objectives
- Understand relationships between housing features and price
- Perform EDA and preprocessing
- Encode categorical variables
- Scale numerical features
- Build regression models
- Compare performance using R²
## 🔄 ML Pipeline
**Data → Cleaning → Encoding → Scaling → EDA → Train/Test → Regression → Tuning → Evaluation**
## 📊 Dataset
The project uses `Housing.csv` with 545 records and `price` as the target.
| Feature | Description |
|---|---|
| `area` | Area of the house |
| `bedrooms` | Number of bedrooms |
| `bathrooms` | Number of bathrooms |
| `stories` | Number of floors |
| `mainroad` | Main-road access |
| `guestroom` | Guest-room availability |
| `basement` | Basement availability |
| `hotwaterheating` | Hot-water heating |
| `airconditioning` | Air-conditioning |
| `parking` | Parking capacity |
| `prefarea` | Preferred area |
| `furnishingstatus` | Furnishing status |
## 🧹 Preprocessing
The workflow includes missing-value inspection, binary categorical encoding, furnishing-status encoding, StandardScaler-based feature scaling and data-type validation.
## 📊 Exploratory Analysis
Correlation heatmaps, feature histograms, scatter plots and predicted-vs-actual plots are used. The original analysis identifies area, bathrooms, air conditioning and parking among influential housing attributes.
## 🤖 Models
**Linear Regression** is used as a baseline. **Decision Tree Regressor** is tuned with GridSearchCV. **SGD Regressor** demonstrates gradient-descent-based regression and prediction.
## 📈 Results
| Model | R² |
|---|---:|
| Linear Regression | ~0.65 |
| Decision Tree Regressor | ~0.49 |
The original project reports Linear Regression performing better in the evaluated setup.
> Results depend on the dataset split and preprocessing configuration.
## 📁 Repository
| File | Purpose |
|---|---|
| `project1` | Main project artifact |
| `housepricepredictionproject.pdf` | Project report |
| `README.md` | Documentation |
## 🛠️ Tech Stack
**Python · Pandas · NumPy · Matplotlib · Seaborn · Scikit-learn · Jupyter**
## 👤 Author
**Yash Bhupesh Aware** · AI / ML · Data Analytics · Python
[GitHub](https://github.com/yashaware) · [LinkedIn](https://linkedin.com/in/yash-aware-a5980330b)
---
*Educational regression project demonstrating practical machine-learning workflow design.*