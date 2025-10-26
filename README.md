# 🏠 House Price Prediction — California Housing Dataset

## 🎯 Project Overview
This project aims to **predict median house values in California** using regression models.  
We apply data preprocessing, feature scaling, and multiple regression algorithms to compare performance and determine the most accurate model.

---

## 📊 Dataset
**Source:** [Scikit-learn California Housing Dataset](https://scikit-learn.org/stable/datasets/real_world.html#california-housing-dataset)

- Features include: `MedInc`, `HouseAge`, `AveRooms`, `AveBedrms`, `Population`, `AveOccup`, `Latitude`, `Longitude`
- Target variable: `MedHouseVal` (Median house value in $100,000s)

---

## 🧹 Data Preprocessing
1. Loaded dataset using `fetch_california_housing(as_frame=True)`
2. Checked for **missing values** (none found)
3. Applied **StandardScaler** for numeric feature scaling
4. Split data into **80% train / 20% test**

Since all columns are numeric, no encoding was required.

---

## ⚙️ Models Trained
We implemented and compared three regression models using scikit-learn and XGBoost:

| Model | Library | Notes |
|--------|----------|--------|
| **Linear Regression** | `sklearn.linear_model` | Baseline model |
| **Random Forest Regressor** | `sklearn.ensemble` | Ensemble model to handle non-linearity |
| **XGBoost Regressor** | `xgboost` | Gradient boosting for optimal performance |

---

## 📈 Evaluation Metrics
Models are evaluated using:
- **RMSE (Root Mean Squared Error)**
- **R² (Coefficient of Determination)**

---

## 🧠 Results

| Model | RMSE | R² |
|--------|--------|------|
| Linear Regression | ~0.73 | ~0.60 |
| Random Forest | ~0.47 | ~0.81 |
| XGBoost | ~0.45 | ~0.83 |

*(Exact values may vary slightly depending on runtime.)*

✅ **XGBoost achieved the best performance**, with the lowest RMSE and highest R² score.

---

## 🎨 Visualization

> Scatter plot shows actual vs predicted house prices for the XGBoost model, indicating good model fit.

---

## 🧩 Technologies Used
- Python 🐍
- Pandas, NumPy
- Scikit-learn
- XGBoost
- Matplotlib, Seaborn
- Jupyter Notebook / VS Code

---

## 🚀 How to Run

```bash
# Clone the repository
git clone https://github.com/<your-username>/House-Price-Prediction.git

# Navigate to the project folder
cd House-Price-Prediction

# Create virtual environment (optional)
python -m venv venv
venv\Scripts\activate   # (Windows)
source venv/bin/activate  # (Mac/Linux)

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook House_Price_Prediction.ipynb


👤 Author

Shaik Fayaz Ahamed

📧 [ shaikfayaz1003@gmail.com ]
🔗 [ www.linkedin.com/in/FayazDE ]
