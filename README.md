# Syntecxhub_Customer_segmentation

📊 Customer Segmentation using K-Means Clustering
📌 Project Overview

This project focuses on Customer Segmentation using K-Means Clustering, an Unsupervised Machine Learning technique.
The goal is to group customers based on their income, spending behavior, and purchasing patterns to help businesses improve marketing strategies and decision-making.

🎯 Objectives

Perform data cleaning and preprocessing
Handle missing values
Encode categorical variables
Scale features using StandardScaler
Apply Elbow Method to determine optimal clusters
Implement K-Means clustering
Visualize clusters using PCA

🛠 Technologies Used
Python
Pandas
NumPy
Matplotlib
Seaborn
Scikit-learn

📂 Dataset Information
The dataset contains customer marketing information including:
Income
Recency
Product spending (Wines, Fruits, Meat, Fish, Sweets, Gold)
Number of purchases (Web, Store, Catalog)
Education
Marital Status
Year of Birth

🔎 Project Workflow
1️⃣ Data Preprocessing
Checked and handled missing values
Removed unnecessary columns
Converted date column into customer seniority
Created Age feature from Year of Birth
Applied One-Hot Encoding for categorical variables

2️⃣ Feature Scaling
StandardScaler used to normalize data

3️⃣ Finding Optimal Clusters
Used Elbow Method to determine best K value

4️⃣ Model Implementation
Applied K-Means clustering algorithm
Assigned cluster labels to customers

5️⃣ Visualization
Used PCA for 2D cluster visualization

📈 Results

The model successfully segmented customers into different groups based on purchasing behavior and income patterns.
These segments can help businesses:
Identify high-value customers
Target specific customer groups
Improve marketing strategies
Increase revenue through personalized campaigns

🧠 Key Learnings

Understanding of Unsupervised Learning
Practical implementation of K-Means
Importance of feature scaling
Business application of customer segmentation

🚀 Future Improvements

Use Silhouette Score for better cluster validation
Deploy using Streamlit for interactive UI
Apply advanced clustering algorithms (DBSCAN, Hierarchical)
Perform deeper business analysis

📌 Author

Ishwari Khebade
CSE(DS) Student
