# Machine learning portfolio

Seven projects on public datasets. Each folder holds a Jupyter notebook.

## [01 Diabetes diagnosis](./01_Diabetes_Diagnostics)
Classification with XGBoost on imbalanced classes, using `scale_pos_weight`. I compared the models on recall and precision, because in diagnosis a missed case costs more than a false alarm.

## [02 California housing](./02_California_Housing)
Regression. A baseline model first, then engineered ratios such as rooms per household, and a random forest tuned by 5-fold grid search over tree depth and split criteria.

## [03 News article classification](./03_News_NLP_Classification)
Text cleaned with regular expressions, converted to TF-IDF features and sorted into several categories by logistic regression.

## [04 Titanic survival](./04_Titanic_Survival)
Binary classification. Imputation and scaling are fitted on the training split only, so that no information leaks from the test set, and a tree model's feature importances show which passenger variables drive the predictions.

## [05 Customer segmentation](./05_Customer_Segmentation)
K-means clustering of unlabelled customer data. The number of clusters is chosen with the elbow method and silhouette scores, and each cluster is described as a group of customers.

## [06 Breast cancer data with PCA](./06_Breast_Cancer_PCA)
The same classifier trained on the raw features and on features compressed by PCA. PCA shortened training but lost variance and interpretability, so for this dataset the raw features were the better choice.

## [07 Wine cultivars](./07_Wine_Cultivars)
Multi-class classification of features standardised for their different measurement scales. A random forest and a logistic regression both reached 100% accuracy on the test set, and I kept the logistic regression as the simpler model.

## Tools

Python, SQL, pandas, NumPy, scikit-learn, XGBoost, Matplotlib, seaborn, Jupyter, Git

[LinkedIn](https://www.linkedin.com/in/micheal-okanlawon/)
