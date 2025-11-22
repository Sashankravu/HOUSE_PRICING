# 🏠 House Price Prediction Project

## 📌 Overview
This project predicts housing prices using multiple regression models.  
I compared **Linear Regression, Ridge, Lasso, and Random Forest** models, applied **standardisation, cross-validation, and hyperparameter tuning (GridSearchCV)**, and achieved a best performance of **R² = 0.81** with a tuned Random Forest.

---

## ⚙️ Workflow
1. **Data Preparation** – Selected key housing features (floors, bedrooms, bathrooms, sqft_living, etc.).  
2. **Standardisation** – Scaled features to improve model stability.  
3. **Model Training** – Trained Linear, Ridge, Lasso, and Random Forest regressors.  
4. **Model Evaluation** – Used R² score and cross-validation for robust performance measurement.  
5. **Hyperparameter Tuning** – Applied GridSearchCV to optimise Random Forest parameters.  
6. **Results & Insights** – Random Forest achieved the best performance with **R² ≈ 0.81**.

---

## 📊 Results
| Model                  | R² Score |
|-------------------------|----------|
| Linear Regression       | ~0.70    |
| Ridge Regression        | ~0.70    |
| Lasso Regression        | ~0.68    |
| Random Forest (default) | ~0.77    |
| Random Forest (tuned)   | **0.81** |

---

## 🚀 Key Learnings
- Linear models struggled with non-linear relationships.  
- Regularisation improved stability but not accuracy.  
- Ensemble methods (Random Forest) captured feature interactions effectively.  
- Hyperparameter tuning significantly boosted performance.  

---

## 📂 Project Structure
- `notebooks/house_price_prediction.ipynb` → Main notebook with code and analysis.  
- `data/` → Dataset (not included here, add your source).  
- `README.md` → Project documentation.  

---

## 🛠️ Technologies Used
- Python  
- Pandas, NumPy  
- Scikit-learn (Linear, Ridge, Lasso, Random Forest, GridSearchCV)  
- Jupyter Notebook  

---

## 📌 Conclusion
Random Forest with GridSearchCV achieved the best performance (**R² = 0.81**).  
Further improvements are possible with **feature engineering** (zipcode, condition, year built) and advanced boosting methods (XGBoost, LightGBM).

---

## 📜 Author
**Sashank** – Data Science & Machine Learning Enthusiast
