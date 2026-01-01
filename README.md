Data Preprocessing and Feature Extraction Project

This project is about cleaning data and preparing it for machine learning.

What I did:
- Cleaned the data
- Handled missing values
- Converted text to numbers
- Selected useful features

Tools used:
- Python
- Pandas
- NumPy
- Scikit-learn

File:
- ML_01.ipynb
- 📈 Linear Regression Model

A Linear Regression model was trained on the cleaned and feature-engineered dataset to predict the target variable (charges).

📊 Model Evaluation

R² Score – Measures how well the model explains variance in the target.

Adjusted R² Score – Penalizes unnecessary features for a more reliable evaluation.

🧮 Adjusted R² Formula
Adjusted 
𝑅
2
=
1
−
(
1
−
𝑅
2
)
(
𝑛
−
1
)
(
𝑛
−
𝑝
−
1
)
Adjusted R
2
=1−
(n−p−1)
(1−R
2
)(n−1)
	​

✅ Key Insight

Adjusted R² was used to ensure model performance was not inflated by adding extra features.
