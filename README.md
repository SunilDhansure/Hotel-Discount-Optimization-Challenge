# Hotel Discount Optimization Challenge

## Overview
This project analyzes hotel reservation snapshots to identify the most effective discount strategies across different hotels, dates, and star ratings. The goal is to optimize occupancy while protecting revenue by understanding how discounts affect bookings.

---

## Dataset
- Key fields: `Original Price`, `Discount Price`, `Discount Code`, `Available Rooms`, `Hotel Name`, `Hotel Stars`, `Snapshot Date`, `Checkin Date`.  
- After cleaning, only rows with `Available Rooms >= 0` were used for modeling.

---

## Data Cleaning & Feature Engineering
- Removed rows with invalid or missing values (`Available Rooms = -1`) and duplicates.  
- Calculated `discount_pct = (Original Price - Discount Price)/Original Price`.  
- Extracted features from dates:
  - `lead_time` → days between snapshot and checkin  
  - `checkin_month` → month of checkin  
  - `checkin_dow` → day of week of checkin  
- Encoded categorical variable `Hotel Name` using **one-hot encoding** followed by **PCA** to reduce dimensionality.  
- Scaled features using **StandardScaler** for regression models.

---

## Regression Modeling
- **Target variable:** `Available Rooms`  
- Models tested:
  - **Random Forest Regressor**
    - `n_estimators=200`, `max_depth=20`, `random_state=24`
    - **Training R²:** 0.9486  
    - **Testing R²:** 0.8822  
    - **RMSE:** 19.01  
  - **XGBoost Regressor**
    - `n_estimators=200`, `max_depth=15`, `learning_rate=0.1`, `subsample=0.8`, `colsample_bytree=0.8`  
    - **Training R²:** 0.9992  
    - **Testing R²:** 0.9449  

> The models predict available rooms based on discount percentages, prices, hotel stars, and other engineered features.
> Predicts Available Rooms to understand how discounts and hotel features affect demand

---

## Clustering (Hotel Segmentation)
- **Features used:** `Original Price`, `discount_pct`, `Hotel Stars`  
- Applied **KMeans Clustering** to segment hotels:  
  - **Optimal clusters:** 4 (based on highest silhouette score = 0.45)  
- **Cluster interpretation:**
  1. **Budget Hotels** → Low price, low stars, small discount  
  2. **Standard Hotels** → Medium price, high stars, small discount  
  3. **Discounted Mid-range** → Medium price, medium-high stars, high discount
  4. **Luxury Hotels** → High price, high stars, small discount)
- Visualized clusters using scatter plot (Price vs Discount %).  

---

## Key Insights
- Discounts have varying effectiveness depending on hotel type:  
  - Budget hotels have minimal discounts.  
  - Mid-range hotels benefit from higher discounts.  
  - Luxury hotels maintain small discounts.  
- Predictive models can help hotel managers **adjust discounts to maximize bookings without unnecessary revenue loss**.  

---

## Libraries Used
- numpy, pandas, seaborn, matplotlib, scikit-learn, xgboost
