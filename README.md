:🛍️ Customers_Analysis..

This project analyzes transactional data from 3,900 purchases to uncover insights into spending patterns, customer segments, and product preferences. The goal is to provide data-driven recommendations for strategic business decisions. 

Tools used - Python Jupyter notebook, MySQL, Power BI, 

2. Tech Stack
Python: Data cleaning, preprocessing, and exploratory data analysis (Pandas, Matplotlib, Seaborn).  

PostgreSQL/Mysql: Advanced data analysis and business querying.  

Power BI: Interactive dashboarding and data visualization.

3. Dataset Summary
Size: 3,900 rows and 18 columns.  

Key Features: Demographics (Age, Gender, Location), Purchase details (Category, Size, Color, Season), and Shopping Behavior (Review Ratings, Subscription Status).  

Data Cleaning: Handled 37 missing values in the Review Rating column using median imputation and standardized columns to snake_case.

4. Key Business Insights
Revenue: Male customers contributed significantly higher revenue ($157,890) compared to female customers ($75,191).  

Subscription Impact: 27% of customers are subscribers, with an average spend nearly identical to non-subscribers (~$59.50).  

Customer Segments: Identified 3,116 Loyal customers, 701 Returning, and 83 New customers.  

Top Products: Gloves, Sandals, and Boots emerged as the highest-rated items.  

Demographics: "Young Adults" are the highest revenue-contributing age group ($62,143)

5. Interactive Dashboard
(Include a screenshot of your Power BI dashboard here)
The dashboard provides a visual breakdown of:

Total Sales and Revenue by Category.

Customer distribution by Subscription Status.

Sales performance across different Age Groups.  

6. Strategic Recommendations
Loyalty Programs: Implement rewards to migrate "Returning" customers into the "Loyal" segment.  

Subscription Growth: Promote exclusive benefits to increase the current 27% subscription rate.  

Targeted Marketing: Focus campaigns on high-revenue age groups (Young Adults) and top-performing categories like Clothing and Accessories.

How to Use This Repo
Data Cleaning: View the Jupyter Notebook for the Python preprocessing steps.

SQL Analysis: Check the queries.sql file for the PostgreSQL scripts used to extract business metrics.

Visualization: Open the .pbix file to interact with the Power BI dashboard.
