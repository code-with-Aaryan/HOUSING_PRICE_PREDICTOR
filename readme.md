This project is a machine learning system built in Python to predict housing prices using the California Housing dataset. It leverages Random Forest Regression for accurate predictions. The system includes both a training phase to build the model and a prediction phase to generate house price estimates.

Specifications:

Programming Language: Python

Libraries Used: pandas, numpy, scikit-learn, joblib

Preprocessing Techniques:

Handling missing values with SimpleImputer

Scaling numeric features with StandardScaler

Encoding categorical features with OneHotEncoder

Data Splitting: Stratified split based on income category

Model: Random Forest Regressor (with options for Linear Regression or Decision Tree)

Persistence: Model and preprocessing pipeline saved using joblib

Input/Output:

Input CSV: input.csv

Output CSV: output.csv with predicted median_house_value

Advantages:

Accurate housing price predictions with Random Forest

Handles missing data and categorical features automatically

Easy to retrain or update the model with new data

Saves model and pipeline for reuse without retraining

Can be integrated into web or desktop applications for real-time predictions