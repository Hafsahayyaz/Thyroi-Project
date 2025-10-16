CLASSIFICATION SUMMARY:
The thyroid recurrence dataset was cleaned by removing duplicates and encoding categorical variables. Since the target variable (“Recurred”) was imbalanced, SMOTE was applied to balance the classes. Five classification models—Logistic Regression, Gaussian Naive Bayes, KNN, SVM, and Random Forest—were trained and evaluated using accuracy, classification reports, and confusion matrices. Random Forest achieved the highest accuracy, effectively handling nonlinear relationships and class imbalance.

REGRESSION SUMMARY:
The regression dataset TSLA consists of 7 columns and 2,417 rows, with no missing or duplicate values. The Date column was transformed into three numerical columns; year, month, and day and the original Date column was subsequently dropped. After comparing the distribution of the data with a theoretical normal distribution curve, a Log1p transformation was applied to minimize the difference between the two.
Regression models were then applied, yielding the following accuracies: Linear Regression (65.02%), Random Forest Regressor (84.77%), Gradient Boosting Regressor (82.37%), Support Vector Regressor (55.06%), and Decision Tree Regressor (75.95%).
The Random Forest Regressor achieved the highest accuracy among all models.
