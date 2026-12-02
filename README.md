# breast-cancer-svm-classification
Exploratory analysis


"Breast Cancer Classification with SVM"
Predicting whether a breast tumor is malignant or benign using a linear Support Vector Machine in scikit-learn.

Dataset: Breast Cancer Wisconsin (from load_breast_cancer()): 569 tumors, 30 features measured from cell nuclei.

Steps: data exploration → train/test split (80/20) → feature scaling → linear SVM → evaluation

Results:

Test accuracy: 95.6% (train: 98.7%)
109 of 114 test tumors classified correctly
Strongest predictor of malignancy: mean concave points
Tools: Python, pandas, scikit-learn, matplotlib, seaborn


