# Student Pass Prediction

## What it does
Predicts whether a student will pass based on 
study hours, sleep hours, and attendance.

## Models compared
- Logistic Regression
- Random Forest

## Results
- Logistic Regression Accuracy: 0.90
- Random Forest Accuracy: 1.00
- Winner: Random Forest

## Most important feature
Feature Importances:
  - study_hours: 0.491,
  - sleep_hours: 0.102,
  - attendance: 0.407
  
study_hours — this made the biggest difference
in predicting whether a student passes.

## How to run
```bash
pip install -r requirements.txt
python main.py
```

## What I learned
- How to split data into train and test sets
- How to train and compare two ML models
- How to read feature importances
