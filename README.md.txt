Task 1 — Data Cleaning & Preprocessing (Titanic Dataset)

This project demonstrates fundamental data preprocessing steps used in machine learning workflows.
The Titanic dataset is cleaned, transformed, and prepared for further ML tasks.

Steps Completed:-

1) Import & Explore Dataset
• Loaded dataset
• Checked shape, head, datatypes, summary
• Identified missing values and column types

2) Handling Missing Values
• age → filled with median
• embarked, embark_town → filled with mode
• deck → dropped (too many missing values)

3) Encoding Categorical Columns
• sex → label encoded (sex_label)
• embarked, class → one-hot encoded

4) Feature Scaling
Used StandardScaler on:
• age
• fare
• sibsp
• parch

5) Outlier Detection & Removal
• Visualized outliers using boxplots
• Removed extreme outliers in fare using IQR method
• Final cleaned row count: 775

6) Save Cleaned Data
Saved output to:
Data/cleaned_titanic.csv

Project Structure:-

elevate_task1/
│
├── Data/
│   ├── train.csv         
│   └── cleaned_titanic.csv
│
├── Notebooks/
│   └── task1_step1_exploration.ipynb
│
├── Screenshots/        
│
└── README.md

Libraries Used:-
• Pandas
• NumPy
• Matplotlib
• Seaborn
• Scikit-Learn

What I Learned:-
• Importance of data cleaning
• How missing values affect ML
• Encoding (label + one-hot)
• Feature scaling & why it matters
• Detecting/removing outliers using IQR
• Saving & organizing ML project files