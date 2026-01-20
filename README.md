-----Brand Data Analysis & Visualization Project-----

---Project Overview
   This project focuses on data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and visualization of an e-commerce brand dataset.
The goal is to extract meaningful insights from raw product data such as price, rating, reviews, offers, and sales trends.

---The analysis includes:

--Data cleaning & preprocessing
--Handling missing and inconsistent values
--Univariate, bivariate, and multivariate analysis
--Statistical correlation analysis
--Outlier detection
--Visual storytelling using Matplotlib & Seaborn

---Technologies Used
Python
--Pandas – Data manipulation
--NumPy – Numerical operations
--Matplotlib – Visualization
--Seaborn – Statistical data visualization

📂 Dataset Description
  The dataset contains product-level information including:
---Column Name	               Description
1. Brand_Brand_name	           Brand name
2. Brand_Price	               Selling price
3. Brand_MRP	               Maximum retail price
4. Brand_Offer	               Discount percentage
5. Brand_Rating	               Customer rating
6. Brand_Review_count	       Number of reviews
7. Brand_Past_sales        	   Previous sales volume
8. Brand_Deliver_date	      Estimated delivery date
9. Brand_Deals	              Deal availability

🔹 Data Cleaning & Preprocessing
✔ Performed Operations:
--Removed commas and symbols from numeric fields
--Converted text-based numbers (e.g., 10K+) into integers
--Converted dates into datetime format
--Handled missing values using:
--Median (for numeric columns)
--Mode (for categorical/date columns)
--Converted incorrect datatypes
--Removed duplicate records

✔ Cleaned Columns:
Brand_Price
Brand_MRP
Brand_Offer
Brand_Review_count
Brand_Past_sales
Brand_Rating
Brand_Deliver_date

📊 Exploratory Data Analysis (EDA)
🔹 Univariate Analysis
Price distribution
Review count distribution
Rating spread

🔹 Bivariate Analysis
Price vs Brand
Rating vs Review Count
Offer vs Sales correlation

🔹 Multivariate Analysis
Correlation heatmap of all numeric variables
Relationship patterns between price, rating, offers, and sales

📈 Visualizations Included
✔ Boxplot – Price variation across brands
✔ Histogram – Price distribution
✔ Scatter Plot – Rating vs Review Count
✔ Heatmap – Feature correlations
✔ KDE plots – Outlier detection

📉 Statistical Analysis
Pearson Correlation between:
Brand Offer vs Past Sales
Identified:
Positive/negative relationships
Influencing factors for higher sales

Outlier Detection
Used histogram and KDE plots
Identified anomalies in:
Product prices
Review counts

Key Insights
Brands with higher ratings generally receive more reviews
Discount percentage influences sales volume
Price varies significantly across brands
Some brands show extreme outliers in pricing and reviews
Strong correlation exists between price and MRP

---Conclusion
This project demonstrates:
Real-world data cleaning techniques
Effective EDA practices
Strong visualization and statistical analysis
Business-level insights from raw e-commerce data

It can be extended for:
Machine Learning modeling
Price prediction
Recommendation systems
Sales forecasting



-----Brand Data Analysis & Visualization Project-----

---Project Overview
   This project focuses on data cleaning, preprocessing, exploratory data analysis (EDA), statistical analysis, and visualization of an e-commerce brand dataset.
The goal is to extract meaningful insights from raw product data such as price, rating, reviews, offers, and sales trends.

---The analysis includes:

--Data cleaning & preprocessing
--Handling missing and inconsistent values
--Univariate, bivariate, and multivariate analysis
--Statistical correlation analysis
--Outlier detection
--Visual storytelling using Matplotlib & Seaborn

---Technologies Used
Python
--Pandas – Data manipulation
--NumPy – Numerical operations
--Matplotlib – Visualization
--Seaborn – Statistical data visualization

📂 Dataset Description
  The dataset contains product-level information including:
---Column Name	               Description
1. Brand_Brand_name	           Brand name
2. Brand_Price	               Selling price
3. Brand_MRP	               Maximum retail price
4. Brand_Offer	               Discount percentage
5. Brand_Rating	               Customer rating
6. Brand_Review_count	       Number of reviews
7. Brand_Past_sales        	   Previous sales volume
8. Brand_Deliver_date	      Estimated delivery date
9. Brand_Deals	              Deal availability

🔹 Data Cleaning & Preprocessing
✔ Performed Operations:
--Removed commas and symbols from numeric fields
--Converted text-based numbers (e.g., 10K+) into integers
--Converted dates into datetime format
--Handled missing values using:
--Median (for numeric columns)
--Mode (for categorical/date columns)
--Converted incorrect datatypes
--Removed duplicate records

✔ Cleaned Columns:
Brand_Price
Brand_MRP
Brand_Offer
Brand_Review_count
Brand_Past_sales
Brand_Rating
Brand_Deliver_date

📊 Exploratory Data Analysis (EDA)
🔹 Univariate Analysis
Price distribution
Review count distribution
Rating spread

🔹 Bivariate Analysis
Price vs Brand
Rating vs Review Count
Offer vs Sales correlation

🔹 Multivariate Analysis
Correlation heatmap of all numeric variables
Relationship patterns between price, rating, offers, and sales

📈 Visualizations Included
✔ Boxplot – Price variation across brands
✔ Histogram – Price distribution
✔ Scatter Plot – Rating vs Review Count
✔ Heatmap – Feature correlations
✔ KDE plots – Outlier detection

📉 Statistical Analysis
Pearson Correlation between:
Brand Offer vs Past Sales
Identified:
Positive/negative relationships
Influencing factors for higher sales

Outlier Detection
Used histogram and KDE plots
Identified anomalies in:
Product prices
Review counts

Key Insights
Brands with higher ratings generally receive more reviews
Discount percentage influences sales volume
Price varies significantly across brands
Some brands show extreme outliers in pricing and reviews
Strong correlation exists between price and MRP

---Conclusion
This project demonstrates:
Real-world data cleaning techniques
Effective EDA practices
Strong visualization and statistical analysis
Business-level insights from raw e-commerce data

It can be extended for:
Machine Learning modeling
Price prediction
Recommendation systems
Sales forecasting

---Future Enhancements
Feature engineering for ML models
Predictive modeling (Regression)
Dashboard creation using Power BI / Streamlit
Automated data pipelines

---Future Enhancements
Feature engineering for ML models
Predictive modeling (Regression)
Dashboard creation using Power BI / Streamlit
Automated data pipelines
