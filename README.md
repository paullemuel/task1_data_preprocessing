**Task 1 — Data Cleaning \& Preprocessing (Titanic Dataset):-**

This project demonstrates fundamental data preprocessing steps used in machine learning workflows.

The Titanic dataset is cleaned, transformed, and prepared for further ML tasks.



**Steps Completed**



**1) Import \& Explore Dataset:-**

• Loaded dataset

• Checked shape, head, datatypes, summary

• Identified missing values and column types



**2) Handling Missing Values:-**

• age filled with median

• embarked and embark\_town filled with mode

• deck column dropped due to excessive missing values



**3) Encoding Categorical Columns:-**

• sex label encoded → sex\_label

• embarked and class one-hot encoded



**4) Feature Scaling:-**

Applied StandardScaler on the numeric columns:

• age

• fare

• sibsp

• parch



**5) Outlier Detection \& Removal:-**

• Visualized outliers using boxplots

• Removed extreme outliers in fare using IQR method

• Final cleaned row count: 775



**6) Save Cleaned Data:-**

• Output saved to: Data/cleaned\_titanic.csv



**Libraries Used:**

• Pandas

• NumPy

• Matplotlib

• Seaborn

• Scikit-Learn



**What I Learned:-**

• Importance of data cleaning

• How missing values affect model performance

• Encoding techniques (label encoding and one-hot encoding)

• Feature scaling and its importance

• Detecting and removing outliers using IQR

• Saving and organizing project files properly

