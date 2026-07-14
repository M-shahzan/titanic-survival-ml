# Titanic Survival Prediction

End-to-end machine learning project predicting 
passenger survival on the Titanic.

## Kaggle Score
0.77751 (top ~23% of all submissions)

## Project Structure
- `titanic_final.ipynb` — full notebook with EDA, 
  preprocessing, feature engineering, 
  model selection, and Kaggle submission pipeline
- `submission.csv` — final Kaggle submission

## Dataset
Download from Kaggle:
https://www.kaggle.com/competitions/titanic/data
Place `train.csv` and `test.csv` in the same 
folder as the notebook before running.

## Key Results
- Best model: Random Forest with engineered features
- CV F1: 77.6%
- Features that helped most: Title extraction 
  and FamilySize (+5.6% F1)
- Features tested but dropped: FamilyClass, AgeGroup

## Stack
Python, Pandas, Scikit-learn, Matplotlib, Seaborn