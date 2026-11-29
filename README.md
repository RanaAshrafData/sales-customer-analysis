# Sales & Customer Analysis (Power BI + Power Query)

Which product lines, countries, customers and deal sizes drive sales? A two-page interactive Power BI report on a sample sales dataset from 2003 to 2005.

## Data
- 2,823 order-line records across 307 distinct order numbers, 109 products and 92 customers, 2003 to 2005.
- The source was not recorded by the author. The column names (ORDERNUMBER, PRODUCTLINE, DEALSIZE, CUSTOMERNAME, YEAR_ID) and the counts match the public Kaggle "Sample Sales Data" by kyanyoga (https://www.kaggle.com/datasets/kyanyoga/sample-sales-data), which credits María Carina Roldán (Pentaho). The data is not published as a separate file. The Power BI file contains an embedded copy of it.
- This is sample data, not real company results.
- Currency is not specified in the data.

## Report preview
![Sales Performance page](images/5-sales-performance.png)
![Customer Analysis page](images/6-customer-analysis.png)

## Contents
- `3-sales-customer-analysis.pbix`: the Power BI report file. Open it with Power BI Desktop.
- `images/`: saved images of the two report pages.

## Method
1. **Prepare (Power Query).** Cleaned types and values for consistency.
2. **Measures.** Total Sales, Total Orders, Total Products, Total Quantity Sold, Total Customers, Avg Order Value, Avg Sales and Avg Sales/Customer.
3. **Page 1, Sales Performance.** KPI cards, sales by product line, sales over time, slicers for country and product line.
4. **Page 2, Customer Analysis.** KPI cards, sales by deal size, top customers, sales by country, slicers for country, deal size and year.

## Read this before quoting numbers
1. The "Total Orders" card counts records (2,823), not distinct order numbers (307). A fix is planned.
2. Single-table analysis from a sample dataset, no star schema.
3. Findings describe this sample, not business results.

## Tools
Power BI, Power Query.

Author: Rana Ashraf. Portfolio: https://ranaashrafdata.github.io/rana-ashraf-portfolio/
