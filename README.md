# Data-Analytics-Projects
Business Intelligence & Data Analysis Project:

This repository contains a series of data analysis projects using Jupyter Notebooks to derive actionable business intelligence from various datasets. Each notebook focuses on a specific dataset and a unique analytical objective.

About the Project:

This project aims to provide data-driven insights to support business decision-making. By leveraging Python and its powerful data science libraries, we explore, clean, and analyze datasets to uncover trends, identify opportunities, and answer key business questions.

What it does: Provides a comprehensive set of analyses covering different aspects of a business, from sales performance to customer behavior.

Why it was created: To centralize data analysis efforts and provide a clear, documented overview of the insights gained from various data sources.

Technologies used: Python, Pandas, NumPy, Matplotlib, Seaborn, and Jupyter Notebooks.

Project Structure:

This repository is organized into four main analysis sub-projects, each represented by a dedicated Jupyter Notebook.


Notebook 1: Furniture Sales Insights  
Objective: To build a machine learning model that classifies a product as a "high-seller" or "low-seller" and to determine if the discount percentage is a key factor in this classification.

Requirements:
Dataset: Furniture sales transaction data.
Tools: Python libraries including Pandas for data manipulation, and Matplotlib and Seaborn for data visualization.

Key Findings: Look for discount_percentage in the top features. If it's ranked highly, you can conclude that discounts are a significant driver of sales. If it's ranked low, other factors like the product type (identified by words in the title) or the final price are more influential.

Notebook 2: Instagram Account Classifier  
Objective: To develop a machine learning model that can proactively identify and flag fake or spammer accounts on Instagram with high accuracy. 

Requirements: 
Dataset: A dataset containing features of both fake and genuine Instagram accounts.
Tools: Python libraries including Pandas, NumPy, and scikit-learn for machine learning algorithms like Logistic Regression and Random Forest.

Key Findings: Key indicators of fake accounts identified through EDA and the model include:
- Lack of a profile picture.
- High number of follows compared to followers.
- Generic usernames or names that match the username.
This model can be a valuable tool for Instagram to improve platform integrity.

Notebook 3: Laptop Price Estimator  
Objective: To develop a competitive pricing and inventory strategy for an electronics retailer. By analyzing the key features that drive laptop prices, this project aims to build a model that recommends optimal price points to maximize profit margins and identify underpriced or overpriced stock.

Requirements:  
Dataset: A comprehensive dataset of laptop specifications and prices.
Tools: Python libraries including Pandas, NumPy, Matplotlib, Seaborn, and scikit-learn for data preprocessing and building a regression model (e.g., Random Forest Regressor).

Key Findings:Our model, with a high **R-squared score**, provides a strong basis for a data-driven pricing strategy.


Notebook 4: HR Analytics  
Objective: To develop a targeted employee retention framework by creating a "flight risk" score. This project aims to not only predict attrition but also to segment employees into high, medium, and low-risk tiers. 

Requirements:
Dataset: HR Employee Attrition and Performance data.
Tools: Python libraries including Pandas, NumPy, Matplotlib, Seaborn, and machine learning libraries like scikit-learn for classification models (e.g., Random Forest Classifier).

Key Findings: Our model provides a framework for a proactive and efficient retention strategy. Instead of broad, company-wide programs, HR can now implement a targeted action plan based on risk tiers.
