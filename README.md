📊 E-commerce Sales Insights using SQL
--------------------------------------

This project focuses on analyzing an e-commerce sales dataset using **SQL** to uncover valuable business insights. Through a series of structured queries, we explore sales performance, profitability, product rankings, seasonal trends, and customer purchasing behavior.The goal is to demonstrate the power of **SQL for data analytics** and generate actionable insights that can help businesses make data-driven decisions.

📁 Project Structure
--------------------

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   ├── Data analytics project.ipynb   # Jupyter notebook (optional Python connection/analysis)  ├── sql_code.sql                    # All SQL queries and analysis  └── README.md                       # Project documentation   `

🛠️ Tools & Technologies
------------------------

*   **SQL Server / MySQL** – Data analysis and querying
    
*   **Jupyter Notebook / Python** – For data cleaning and visualizing data
    
*   **Excel/CSV** – Source data for import (orders dataset)
    

📌 Objectives
-------------

This project aims to:

*   Explore and clean e-commerce order data.
    
*   Perform business-focused analysis using SQL queries.
    
*   Derive actionable insights for revenue growth, profit optimization, and strategic decision-making.
    

🧠 Key Insights and Analysis Performed
--------------------------------------

Here’s a summary of the types of analysis included:

### 1\. 📍 Basic Queries

*   List of all distinct shipping cities.
    
*   Total selling price and profit for each order.
    
*   Orders from a specific category and shipping mode.
    

### 2\. 📈 Sales & Profitability Analysis

*   Average Order Value (AOV).
    
*   City with the highest product demand.
    
*   Top 10 profit-generating products.
    
*   Top 3 selling products in each region.
    

### 3\. 📊 Time-Series & Growth Analysis

*   Orders placed in the **first quarter (Jan–Mar)**.
    
*   Month-over-month sales growth comparison for **2022 vs. 2023**.
    
*   Highest sales month for each category.
    

### 4\. 📦 Category & Subcategory Insights

*   Subcategory with the highest sales growth year-over-year.
    
*   Most profitable product categories and regions.
    

### 5\. 🧮 Advanced Business Analysis (Suggested Extensions)

*   Market Basket Analysis (commonly ordered product pairs).
    
*   Customer segmentation based on spending.
    
*   Seasonal and shipping trends.
    
*   Customer Lifetime Value (CLV).
    
*   Predictive analysis of future sales trends.
    

📊 Sample Query Examples
------------------------

**1️⃣ - Top 10 Profit-Generating Products:**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   SELECT TOP 10 [Product ID], SUM([Total Profit]) AS profit  FROM orders_data  GROUP BY [Product ID]  ORDER BY profit DESC;   `

**2️⃣ - Month-over-Month Sales Growth (2022 vs 2023):**

Plain textANTLR4BashCC#CSSCoffeeScriptCMakeDartDjangoDockerEJSErlangGitGoGraphQLGroovyHTMLJavaJavaScriptJSONJSXKotlinLaTeXLessLuaMakefileMarkdownMATLABMarkupObjective-CPerlPHPPowerShell.propertiesProtocol BuffersPythonRRubySass (Sass)Sass (Scss)SchemeSQLShellSwiftSVGTSXTypeScriptWebAssemblyYAMLXML`   WITH cte AS (    SELECT       YEAR([Order Date]) AS order_year,      MONTH([Order Date]) AS order_month,      SUM(quantity * Unit_selling_price) AS sales    FROM orders_data    GROUP BY YEAR([Order Date]), MONTH([Order Date])  )  SELECT     order_month,    ROUND(SUM(CASE WHEN order_year = 2022 THEN sales ELSE 0 END), 2) AS sales_2022,    ROUND(SUM(CASE WHEN order_year = 2023 THEN sales ELSE 0 END), 2) AS sales_2023  FROM cte  GROUP BY order_month  ORDER BY order_month;   `

📊 Results & Outcomes
---------------------

*   Identified top-selling products and most profitable categories.
    
*   Discovered cities and regions with highest demand.
    
*   Measured sales growth patterns and seasonal trends.
    
*   Highlighted key opportunities for revenue growth and marketing focus.
    

🚀 Future Improvements
----------------------

*   Automate queries with Python and visualize results using **Tableau** or **Power BI**.
    
*   Integrate real-time dashboards for tracking KPIs.
    
*   Apply predictive analytics for future sales forecasting.
    

🤝 Contribution
---------------

Contributions, issues, and feature requests are welcome!Feel free to fork this repository and submit a pull request.

📬 Contact
----------

**Author:** Rahul Hazra

*   📧 Email: rahulhazra64@gmail.com
    
*   💻 GitHub: [rahulhazra245](https://github.com/rahulhazra245)
    
*   🔗 LinkedIn: [Rahul Hazra](https://www.linkedin.com/in/rahul-hazra-3b1a7528b)
