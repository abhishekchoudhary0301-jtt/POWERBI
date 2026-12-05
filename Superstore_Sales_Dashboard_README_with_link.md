::: {align="center"}
# 📊 SUPERSTORE SALES ANALYSIS & DASHBOARD

### *Interactive Business Insights and Data Visualization using Microsoft Power BI*

> "Turn raw sales data into meaningful business decisions."
:::

------------------------------------------------------------------------

## 📋 Table of Contents

-   [Overview](#-overview)
-   [Project Objectives](#-project-objectives)
-   [Problem Statement](#-problem-statement)
-   [Dataset Description](#-dataset-description)
-   [Data Preparation](#-data-preparation)
-   [Dashboard Features](#-dashboard-features)
-   [Project Workflow](#-project-workflow)
-   [Key Business Insights](#-key-business-insights)
-   [Tools and Technologies](#️-tools-and-technologies)
-   [Learning Outcomes](#-learning-outcomes)
-   [Conclusion](#-conclusion)
-   [Author](#-author)

------------------------------------------------------------------------

## 📌 Overview

The **Superstore Sales Analysis & Dashboard** project uses Microsoft
Power BI to explore and visualize retail sales data. The aim is to
convert a large spreadsheet into an interactive dashboard that helps
users understand sales, profit, products, customer segments, and
regional performance.

The supplied dataset contains **9,994 records and 21 columns**. For the
analysis described in this project, the data is filtered to retain the
**Consumer** and **Corporate** customer segments and exclude **Home
Office**.

This project demonstrates a basic end-to-end data analytics workflow:
importing a spreadsheet, reviewing and preparing the data, applying
filters, creating visualizations, and presenting useful business
insights.

------------------------------------------------------------------------

## 🎯 Project Objectives

-   Import the Superstore CSV dataset into Microsoft Power BI.
-   Understand the structure and fields of the dataset.
-   Review column data types and data quality.
-   Filter the Segment field to keep Consumer and Corporate and exclude
    Home Office.
-   Analyze sales and profit by category, sub-category, region, and
    customer segment.
-   Present key metrics and comparisons through charts and KPI cards.
-   Build a clear, readable dashboard to support business understanding.

------------------------------------------------------------------------

## 🧩 Problem Statement

A retail business may have thousands of order records. Reviewing each
row manually makes it difficult to identify sales patterns, compare
product categories, and understand regional or customer-segment
performance.

**The problem:** How can the Superstore spreadsheet be transformed into
an easy-to-understand visual report that highlights important sales and
profit information?

**Proposed solution:** Use Power BI to prepare the dataset, apply the
required customer-segment filter, summarize important measures, and
display the results through an interactive dashboard.

------------------------------------------------------------------------

## 📁 Dataset Description

**Source file:** `Superstore DATASET.csv`

  Dataset detail                                                              Value
  ---------------------------------------------- ----------------------------------
  Original records (rows)                                                     9,994
  Columns                                                                        21
  Date coverage                                                          2014--2017
  Customer segments in source                      Consumer, Corporate, Home Office
  Records after keeping Consumer and Corporate                                8,211
  Records excluded (Home Office)                                              1,783

### Important columns

  Column                                      Description
  ------------------------------------------- ----------------------------
  Row ID                                      Unique row identifier
  Order ID                                    Order reference
  Order Date                                  Date the order was placed
  Ship Date                                   Date the order was shipped
  Ship Mode                                   Shipping method
  Customer ID / Customer Name                 Customer details
  Segment                                     Customer segment
  Country, City, State, Postal Code, Region   Geographic details
  Product ID / Product Name                   Product details
  Category / Sub-Category                     Product classification
  Sales                                       Sales value
  Quantity                                    Units ordered
  Discount                                    Discount applied
  Profit                                      Profit or loss value

------------------------------------------------------------------------

## 🧹 Data Preparation

The following preparation steps are part of the project workflow:

1.  **Import data:** Load `Superstore DATASET.csv` into Power BI.
2.  **Review the structure:** Check the available columns and sample
    records.
3.  **Check data types:** Verify that dates, text fields, whole numbers,
    and decimal values have suitable data types.
4.  **Review data quality:** Check for missing values and duplicate
    records.
5.  **Apply the segment filter:** Keep only `Consumer` and `Corporate`;
    exclude `Home Office`.
6.  **Use the prepared data:** Build report visuals from the filtered
    dataset.

### Segment filter result

  Segment                               Records in original dataset
  ----------------------------------- -----------------------------
  Consumer                                                    5,191
  Corporate                                                   3,020
  Home Office (excluded)                                      1,783
  **Consumer + Corporate retained**                       **8,211**

*Note: These counts are calculated from the supplied CSV. They describe
the source dataset and the requested segment filter.*

------------------------------------------------------------------------

## 📊 Dashboard Features

The report can present the following business views, depending on the
visuals included in the Power BI file:

-   **KPI cards:** Show headline measures such as total sales, total
    profit, and quantity.
-   **Category analysis:** Compare Furniture, Office Supplies, and
    Technology.
-   **Sub-category analysis:** Compare product groups within each
    category.
-   **Regional analysis:** Review sales and profit across Central, East,
    South, and West.
-   **Segment analysis:** Compare Consumer and Corporate performance.
-   **Interactive filters:** Use slicers or visual filters to explore
    selected data.

------------------------------------------------------------------------

## 🔄 Project Workflow

1.  Obtain the Superstore CSV file.
2.  Open Power BI Desktop.
3.  Import the CSV using **Get Data → Text/CSV**.
4.  Review the table in Power Query or Data view.
5.  Check and set appropriate data types.
6.  Filter the Segment column to Consumer and Corporate.
7.  Apply the prepared data to the report.
8.  Create KPI cards, charts, and comparisons.
9.  Format titles, labels, colours, and layout.
10. Review the report and present the findings.

------------------------------------------------------------------------

## 📈 Key Business Insights

The figures below are calculated from the **8,211 Consumer and Corporate
records** after excluding Home Office. Currency values are shown in the
dataset's original units; the CSV does not specify a currency symbol.

### Overall filtered results

  Measure                      Result
  -------------------- --------------
  Total Sales            1,867,547.71
  Total Profit             226,098.34
  Total Quantity               31,129
  Distinct Customers              645
  Distinct Orders               4,100

### Sales by category

  Category                 Sales
  ----------------- ------------
  Technology          652,850.02
  Furniture           620,069.10
  Office Supplies     594,628.60

### Sales by region

  Region           Sales
  --------- ------------
  West        588,736.05
  East        551,317.51
  Central     410,027.25
  South       317,466.90

### Segment comparison

  Segment              Sales       Profit
  ----------- -------------- ------------
  Consumer      1,161,401.34   134,119.21
  Corporate       706,146.37    91,979.13

### Observations

-   Technology has the highest sales among the three product categories
    in the filtered data.
-   The West region has the highest sales among the four regions.
-   Consumer contributes more sales and profit than Corporate in this
    filtered dataset.
-   These summaries can be explored further through the Power BI
    visuals.

------------------------------------------------------------------------

## 🛠️ Tools and Technologies

  Tool / Technology            Purpose
  ---------------------------- --------------------------------------------
  Microsoft Power BI Desktop   Data analysis and dashboard creation
  Power Query                  Data preparation and filtering
  CSV / Spreadsheet            Source dataset
  Power BI visuals             KPI cards, charts, and report presentation

------------------------------------------------------------------------

## 🎓 Learning Outcomes

Through this project, I practised:

-   Importing CSV data into Power BI.
-   Understanding rows, columns, and data types.
-   Reviewing data quality.
-   Filtering data based on customer segments.
-   Summarizing sales, profit, and quantity.
-   Creating and formatting data visualizations.
-   Presenting data findings in a dashboard.

------------------------------------------------------------------------

## ✅ Conclusion

The Superstore Sales Analysis & Dashboard project demonstrates how a
large retail dataset can be converted into a visual business report. By
filtering the data to Consumer and Corporate segments and comparing
sales and profit across categories, regions, and segments, the dashboard
makes important patterns easier to understand.

This project provided practical experience with the basic stages of data
analysis in Power BI, from importing and preparing data to building
visual reports and communicating insights.

------------------------------------------------------------------------

## 👤 Author

::: {align="center"}
### **Abhishek Choudhary**

**Role:** BCA Second-Year Student \| Data Analytics Learner\
**Location:** India\
**Project:** Superstore Sales Analysis & Dashboard\
**Tool:** Microsoft Power BI
**Project Dashboard / File:** [Open in Google Drive](https://drive.google.com/file/d/1eaeZpoTlHJlY0uVBIk2GdKdQ8PFNBRpe/view?usp=sharing)\

> *"Learning from data, one insight at a time."*
:::

------------------------------------------------------------------------

::: {align="center"}
*Prepared as a student data analytics project.*
:::
