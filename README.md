# 🛒 E-commerce Sales and Order Analysis

## 📌 Project Overview

This project focuses on analyzing e-commerce sales and order data to understand customer ordering patterns, product demand, sales performance, and order distribution across different countries and sales channels.

The project uses Python for data cleaning, exploratory data analysis (EDA), and data visualization to identify meaningful business insights and support data-driven decision-making.

## 🎯 Project Objectives

- Analyze e-commerce orders across different countries.
- Identify top-performing products based on net quantity.
- Understand order status distribution (Completed and Refunded).
- Analyze sales performance across different channels.
- Explore monthly order trends.
- Understand order distribution across different currencies.
- Identify patterns through data visualization.

## 🛠️ Tools & Technologies

- **Python** – Data analysis and manipulation
- **Pandas** – Data cleaning and analysis
- **NumPy** – Numerical operations
- **Matplotlib** – Data visualization
- **Seaborn** – Statistical data visualization
- **Jupyter Notebook** – Development environment

## 📂 Project Workflow

### 1. Data Understanding
- Explored dataset structure and dimensions.
- Checked data types and missing values.
- Identified duplicate records.
- Examined categorical and numerical columns.
- Investigated inconsistent values and date formats.

### 2. Data Cleaning
- Removed duplicate records.
- Converted unit prices into numeric format.
- Standardized country names.
- Converted order dates into datetime format.
- Corrected product name encoding issues.
- Standardized product weight values.
- Investigated negative quantities and order total mismatches.

### 3. Exploratory Data Analysis (EDA)
Performed analysis to understand:
- Total orders, customers, and products.
- Country-wise order distribution.
- Product demand based on net quantity.
- Order status distribution.
- Sales channel performance.
- Monthly order trends.
- Order totals by country and currency.

### 4. Data Visualization

Created 11 visualizations to understand business performance:

1. Orders by Country
2. Product Demand Analysis
3. Monthly Order Trend
4. Order Status Distribution
5. Country vs Order Status
6. Orders by Sales Channel
7. Order Quantity Distribution
8. Order Value Distribution by Currency
9. Price vs Quantity Analysis
10. Orders by Currency
11. Country, Sales Channel and Order Status Analysis

## 📊 Key Business Insights

- **Geographical Performance:** The United Kingdom contributes approximately 60.8% of total orders.
- **Product Demand:** Trekking Poles recorded the highest net quantity of 627 units.
- **Order Status:** Approximately 75.1% of orders were completed, while 24.9% were refunded.
- **Sales Channel:** Paid Search generated the highest number of orders (641).
- **Currency Distribution:** GBP accounts for approximately 78.7% of orders, while EUR accounts for 21.3%.
- **Country and Channel Analysis:** In the United Kingdom, Paid Search recorded the highest number of completed orders, while Email recorded the highest number of refunded orders.

## 📁 Project Structure

```text
Ecommerce-Sales-Analysis/
│
├── notebooks/
│   └── ecommerce_sales_analysis.ipynb
│
├── data/
│   ├── 01-ecommerce-orders.csv
│   └── cleaned_ecommerce_orders.csv
│
├── charts/
│   ├── orders_by_country.png
│   ├── product_demand.png
│   ├── monthly_order_trend.png
│   ├── order_status_distribution.png
│   ├── country_order_status_heatmap.png
│   ├── orders_by_sales_channel.png
│   ├── order_quantity_distribution.png
│   ├── order_value_distribution.png
│   ├── price_vs_quantity.png
│   ├── orders_by_currency.png
│   └── country_channel_status_heatmap.png
│
└── README.md
```

## ▶️ How to Run This Project

1. Clone this repository:

```bash
git clone YOUR_REPOSITORY_URL
```

2. Navigate to the project folder:

```bash
cd Ecommerce-Sales-Analysis
```

3. Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

4. Open Jupyter Notebook:

```bash
jupyter notebook
```

5. Open `ecommerce_sales_analysis.ipynb`.

6. Update the dataset file path according to your folder structure and run all cells.

## 📌 Important Notes

- The original dataset is preserved while cleaning is performed on a separate copy.
- Negative quantities and order totals are retained because their business meaning is not confirmed.
- GBP and EUR values are analyzed separately to avoid incorrect currency comparisons.
- Some data corrections, such as product name encoding and weight standardization, are based on observed patterns and assumptions.

## 🎓 What I Learned

Through this project, I gained practical experience in:

- Handling real-world data quality issues.
- Cleaning and transforming datasets using Pandas.
- Performing exploratory data analysis.
- Creating meaningful visualizations.
- Analyzing business trends and patterns.
- Converting raw data into actionable business insights.

## 👩‍💻 Author

**Shivani Ojha**

Aspiring Data Analyst | Python | SQL | Excel | Power BI | Data Cleaning | Data visualization 
