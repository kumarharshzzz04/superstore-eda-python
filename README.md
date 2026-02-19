##Superstore Sales EDA (Python)

Project Overview

This project performs Exploratory Data Analysis (EDA) on the Superstore Sales dataset (~9,994 rows, 21 columns) to identify patterns in sales, profit, discounts, and regional performance.

The goal is to extract meaningful business insights that can help improve profitability and decision-making.


Problem Statement

Businesses often struggle to understand which categories, regions, and discount strategies drive profit versus loss. This analysis explores sales data to uncover performance trends and profitability drivers.


Business Questions Addressed

- Which product category generates the highest revenue?
- Which region contributes the most profit?
- What is the relationship between discount and profit?
- Are there products with high sales but low or negative profit?
- What are the monthly sales and profit trends over time?


Tools and Technologies Used

- Python
- Pandas
- Matplotlib


Dataset Information

- Approximately 9,994 rows
- 21 columns
- Includes features such as Order Date, Region, Category, Sales, Profit, Discount, and Product details
- Publicly available Superstore Sales dataset used for learning purposes


Key Analysis Performed

- Data cleaning and preprocessing
- Category-wise sales aggregation
- Region-wise profit analysis
- Discount versus profit relationship study
- Identification of high revenue but low profit products
- Monthly time-series analysis of sales and profit


Key Insights

- Technology is the highest selling category.
- The West region generates the highest overall profit.
- Higher discounts are associated with reduced profit margins.
- Some products show high sales but negative profit, indicating pricing or discount inefficiencies.
- Sales show an overall upward trend with seasonal fluctuations.


Skills Demonstrated

- Data Cleaning and Handling Missing Values
- GroupBy Operations and Aggregations
- Business Insight Extraction
- Data Visualization
- Trend and Correlation Analysis


Project Structure

superstore-eda-python/
|
|-- superstore_eda.ipynb
|-- dataset.csv
|-- README.md


How to Run

1. Clone the repository
2. Install required libraries:
   pip install pandas matplotlib
3. Launch Jupyter Notebook:
   jupyter notebook superstore_eda.ipynb


Conclusion

This project demonstrates practical data analysis skills by transforming raw sales data into structured insights that can support business strategy and profitability improvement.

