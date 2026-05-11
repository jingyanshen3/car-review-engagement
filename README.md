# Car-Review-Engagement
## Project Objective
This project aims to predict vehicle review engagement using both numerical features and textual data. It also compares model performance with and without incorporating textual information to evaluate its impact on prediction accuracy.

---

## Dataset Overview
- 110,112 total records
- Target variable: **Total Engagement**
  - Likes (thumbs up) + dislikes (thumbs down) + comments
- Text features: review text, favorite features, suggested improvements
- Numerical features:
  - Performance, comfort, fuel economy, fun, interior, exterior, build quality, reliability ratings
  - Average MSRP and vehicle year

---

## Data Preprocessing
- Handled missing values in both text and numerical data
- Cleaned text (lowercasing, punctuation removal, etc.)
- Converted text using **Sentence-BERT embeddings**
  - Model: `all-MiniLM-L6-v2` (Reimers & Gurevych, 2019)
- Applied log transformation to engagement target
- Train/validation/test split: 70% / 20% / 10%

---

## Modeling Approach
- Models tested:
  - Random Forest Regressor
  - XGBoost
  - Linear Regression
  - BERT / Transformer-based models
- Final comparison focused on **Random Forest**
- Two setups:
  - With text + numerical features
  - Numerical features only

---

## Model Results

### With Text Features
- Validation R²: 0.2644  
- Test R²: 0.2589  
- MAE: ~0.61  
- RMSE: ~0.86  

### Without Text Features
- Validation R²: 0.2355  
- Test R²: 0.2795  
- MAE: ~0.61  
- RMSE: ~0.85  

---

## Residual Analysis
- Residuals are centered around 0 → model is generally unbiased
- Residual histogram and scatter plots show acceptable distribution
- With-text model shows tighter clustering around 0 compared to without-text model
- Slight upward trend suggests prediction error increases for higher engagement values

---

## Key Findings
- Text features provide **modest improvement**, but not strong predictive power
- Numerical features alone are already relatively strong predictors
- Engagement is highly **subjective and noisy**, depending on user preferences and opinions
- Sentence embeddings and models struggle to fully capture sentiment and emotional tone

---

## Conclusion
Overall, the models achieved moderate predictive performance, with R² values around 0.25–0.28. The results indicate that vehicle review engagement is highly unpredictable due to subjective human behavior.

While text features slightly improve performance, neither numerical nor textual data alone is sufficient to strongly predict engagement. This highlights the inherent noise and complexity in user-generated review behavior.
