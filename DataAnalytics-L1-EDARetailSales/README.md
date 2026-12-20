# EDA on Retail Sales Data

**Internship:** Oasis Infobyte (OIBSIP), Data Analytics Track
**Task:** Level 1, Task 1: Exploratory Data Analysis on Retail Sales Data
**Author:** Vinay Kumar

## Project Overview

This project is an Exploratory Data Analysis (EDA) of a retail sales dataset. The goal is to understand sales patterns, customer behaviour and product performance, and to turn the findings into practical business recommendations.

## Dataset

- **File:** `retail_sales_dataset.csv`
- **Size:** 1,000 transactions, 9 columns
- **Columns:** Transaction ID, Date, Customer ID, Gender, Age, Product Category, Quantity, Price per Unit, Total Amount
- **Data quality:** no missing values and no duplicate rows

## Tools Used

Python, pandas, matplotlib, seaborn, Jupyter Notebook

## What the Notebook Covers

1. Data loading and inspection
2. Descriptive statistics (mean, median, mode, standard deviation)
3. Time series analysis (monthly and quarterly sales)
4. Customer demographics (age groups and gender)
5. Product analysis (revenue by category, top 10 products)
6. Correlation heatmap
7. Additional insight chart
8. Observations and conclusion with recommendations

## Key Findings

- Total revenue is 456,000 across 1,000 transactions.
- The mean Total Amount (456) is much higher than the median (135), so a few big purchases raise the average.
- May is the strongest month and September is the weakest. Q4 is the strongest quarter and Q3 is the weakest.
- Electronics and Clothing earn the most revenue, and Beauty earns the least.
- Price per Unit is strongly related to Total Amount (0.85). Age has almost no relationship with spending.
- Customers aged 56-64 spend the most on Electronics and the least on Beauty.

## Business Recommendations

1. Run promotions in the weak Q3 period and prepare stock for the strong Q4 period.
2. Promote Electronics to older customers and Beauty to younger customers.
3. Use bundle offers to lift the Beauty category.

## How to Run

1. Install the libraries: `pip install pandas matplotlib seaborn jupyter`
2. Keep `retail_sales_dataset.csv` in the same folder as the notebook.
3. Open `Retail_Sales_EDA.ipynb` in Jupyter Notebook and run all cells.

*Completed as part of the Oasis Infobyte Summer Internship Program. #oasisinfobyte*