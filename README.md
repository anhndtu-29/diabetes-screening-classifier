# diabetes-screening-classifier
# Diabetes Screening Classifier

**Question:** Can self-reported health and lifestyle factors predict diabetes risk among BRFSS 2015 respondents for early preventive screening?

**Data:** CDC BRFSS 2015 (Diabetes Health Indicators, Kaggle) — [https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset]. 253,680 rows, 21 predictors.
License: CC0: Public Domain.

**Approach:** duplicate removal → stratified 80/20 split → scaling fit on train → stratified
5-fold CV to tune and compare logistic regression, KNN, random forest, gradient boosting, MLP →
threshold chosen on out-of-fold predictions for 80% recall → one evaluation on the test set.

**Results:** [Boosted tree], recall [0.81], precision [0.31], ROC-AUC [0.82] on the held-out test set
(base rate ≈ 15%).

**Limitations:** self-reported labels, cross-sectional survey, some features may be consequences
of diabetes, no survey weights.
