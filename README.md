# MLEXP1
Machine Learning Technique Lab – Experiment 1
Exploratory Data Analysis and Data Preprocessing
This repository contains the work for Experiment 1 of the Machine Learning Technique Lab.
Aim
To perform Exploratory Data Analysis (EDA) and data preprocessing using Python. The experiment includes analyzing datasets, identifying outliers, handling missing values, removing duplicates, normalizing numerical features, and encoding categorical variables.
Tools and Libraries
- Python
- Pandas
- NumPy
- Matplotlib
- Jupyter Notebook
Datasets
- Stores1a.csv – used for Exploratory Data Analysis (EDA).
- Stores1b.csv – used for Data Preprocessing.
Place both CSV files in the same folder as the notebook before running the code.
Experiment Tasks
Part A – Exploratory Data Analysis
1. Display the number of rows and columns.
2. Identify categorical and numerical columns.
3. Calculate minimum, maximum, and mean values.
4. Calculate the five-number summary and visualize it using a box plot.
5. Identify outliers using the IQR method.
6. Identify outliers using the Z-score method.
7. Calculate correlations between selected numerical features.
8. Identify high positive and negative correlations.
9. Find feature pairs with correlation greater than 60%.
10. Analyze the skewness of the Tax column.
11. Perform univariate analysis using a bar plot.
12. Visualize the Rating column.
13. Display the relationship between Tax and cogs.
14. Analyze Gender and Age.
15. Analyze Gender and Customer using a crosstab.
16. Perform multivariate analysis using selected features and City.
Part B – Data Preprocessing
17. Identify missing values and calculate their percentages.
18. Apply mean imputation to a numerical column.
19. Apply nearest-method imputation to a numerical column.
20. Apply mode imputation to a categorical column.
21. Drop columns with more than 10% missing values.
22. Remove rows containing outliers using the Z-score method.
23. Calculate the percentage of duplicate rows.
24. Remove duplicate rows.
25. Identify duplicates based on selected columns.
26. Remove duplicates based on selected columns.
27. Apply Min-Max normalization to Age.
28. Apply Z-score normalization to Age.
29. Perform label encoding on Payment.
30. Perform one-hot encoding on Payment.
How to Run
1. Clone or download this repository.
2. Install Python and Jupyter Notebook.
3. Install the required libraries:
   pip install pandas numpy matplotlib jupyter
4. Place Stores1a.csv and Stores1b.csv in the notebook folder.
5. Open Jupyter Notebook and run the cells in order.
Result
Exploratory Data Analysis and data preprocessing techniques are applied to the given datasets, including statistical analysis, visualization, missing-value handling, outlier removal, duplicate removal, normalization, and categorical encoding
