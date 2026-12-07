# UPI-Transaction-Analysis
The UPI Transaction Analysis Dashboard is an end-to-end data analytics project developed using Microsoft Excel and Power BI to explore digital payment transactions and gain insights into financial activities, customer behaviour and transaction patterns.

Author: Prema Chowdhury | Data Analyst

# Project Overview

This project focuses on analyzing UPI transaction data using Microsoft Excel, Power Query and Power BI to explore transaction trends, financial balances, customer demographics, payment behaviour and geographical transaction patterns.

The project follows an end-to-end data analytics workflow, beginning with raw data inspection and preparation in Excel, followed by data cleaning and transformation using Power Query. The prepared dataset is then used in Power BI for data modelling, analytical exploration and interactive dashboard development.

The final Power BI report consists of two interactive dashboard pages. The first page focuses on monthly transaction amounts and remaining account balances through dynamic line and column charts, while the second page provides a detailed matrix-based analysis of financial information across different cities, currencies and months.

The objective is to transform raw transaction records into meaningful visual insights that make financial and transaction-related information easier to explore, compare and interpret.

# Project Objectives

The primary objective of this project is to understand UPI transaction behaviour and examine financial patterns through interactive reporting.

The analysis focuses on:

- Evaluating monthly transaction amounts and remaining account balances.

- Exploring transaction distribution across cities and banking institutions.

- Understanding customer demographics based on age groups and gender.

- Examining payment methods, transaction types and transaction purposes.

- Comparing financial information across different currencies.

- Developing interactive dashboards for effective data exploration and reporting.

# Tools & Technologies

| Tool | Purpose |
|---|---|
| Microsoft Excel | Source dataset and initial data inspection |
| Power Query | Data cleaning, validation and transformation |
| Power BI Desktop | Data modelling, analytical exploration and interactive dashboard development |

# Dataset Description

The project uses an Excel dataset containing 20,000 UPI transaction records and 20 columns. The dataset covers transaction information for the year 2024 and includes financial details, banking information, customer demographics, merchant attributes and payment-related information.

The dataset provides a foundation for analyzing transaction amounts, remaining balances, customer characteristics and payment behaviour across different dimensions.

### Dataset Structure

| Category | Attributes |
|---|---|
| Transaction Details | TransactionID, TransactionDate, TransactionTime |
| Financial Information | Amount, RemainingBalance, Currency |
| Banking Information | BankNameSent, BankNameReceived |
| Customer Demographics | CustomerAge, Gender, City |
| Transaction Information | TransactionType, Status |
| Payment Information | PaymentMethod, PaymentMode |
| Merchant Information | MerchantName, Purpose |
| Device Information | DeviceType |
| Account Information | CustomerAccountNumber, MerchantAccountNumber |

# Data Cleaning & Transformation – Power Query

Data cleaning and preparation are important stages of this project because the quality and consistency of the source data directly influence the accuracy of the final analysis.

Power Query was used within Power BI to import, inspect, clean and transform the raw Excel dataset before loading it into the reporting environment. The transformation process focused on maintaining appropriate data types, validating data completeness, checking transaction identifiers and preparing the required fields for analysis.

### 1. Data Importation and Initial Inspection

The Excel dataset was imported into Power BI through Power Query. The initial inspection involved reviewing the dataset structure, column names, data types and available transaction records to understand the information contained in the source file.

### 2. Data Type Validation

Appropriate data types were reviewed and assigned to ensure that each column could be used correctly during analysis. TransactionDate was maintained as a Date field, TransactionTime was checked as a Time field, and financial attributes such as Amount and RemainingBalance were handled as numerical fields.

Text-based attributes, including bank names, cities, gender, merchant names and payment methods, were also reviewed to ensure they could be used appropriately in categorical analysis and dashboard filtering.

### 3. Missing Value and Duplicate Validation

The dataset was checked for null values and blank entries across the available columns to ensure data completeness. The original Excel dataset contained no missing or blank values.

TransactionID was also examined to identify duplicate transaction records and maintain transaction-level data integrity. The validation confirmed that there were no duplicate transaction identifiers in the source dataset.

### 4. Data Standardization and Transformation

Categorical fields such as City, Gender, BankNameSent, BankNameReceived, MerchantName, PaymentMethod and TransactionType were reviewed for consistency. This preparation helps ensure that similar categories are grouped correctly during reporting and visualization.

Date and time fields were also validated to support time-based analysis and monthly reporting.

### 5. Age Group Classification

CustomerAge was used to create an additional analytical field called Age Group. This classification allows customer information to be explored through demographic categories rather than relying only on individual age values.

The newly created Age Group field was subsequently incorporated into the Power BI dashboard as an interactive slicer, allowing users to filter transaction information based on customer age categories.

### 6. Final Data Validation and Loading

After completing the cleaning and transformation activities, the prepared dataset was reviewed to ensure that the required numerical and categorical fields were available for reporting.

The transformed data was then loaded into Power BI Desktop for data modelling, analytical exploration and dashboard development.


# Data Modelling

Data modelling was an important part of preparing the dataset for interactive reporting in Power BI.

The project uses a transaction-level data model, with the imported UPI transaction dataset serving as the central table for the analysis. This table contains transaction identifiers, dates, financial values, customer information, banking attributes, merchant details and payment-related fields.

The transaction information is organized to support analysis across different dimensions. For example, TransactionDate supports monthly reporting, while Amount and RemainingBalance provide the numerical values required for financial visualizations. CustomerAge, Gender, City and the derived Age Group field support customer and geographical analysis.

BankNameSent and BankNameReceived allow transactions to be explored from the banking perspective, while MerchantName, PaymentMethod, PaymentMode and TransactionType provide additional analytical dimensions.


### Data Model Components

| Data Component | Attributes | Analytical Purpose |
|---|---|---|
| Transaction | TransactionID, TransactionDate, TransactionTime | Transaction identification and time-based analysis |
| Financial | Amount, RemainingBalance, Currency | Transaction amount and balance analysis |
| Banking | BankNameSent, BankNameReceived | Sending and receiving bank analysis |
| Customer | CustomerAge, Gender, Age Group, City | Customer demographics and geographical analysis |
| Payment | PaymentMethod, PaymentMode, TransactionType, Status | Payment and transaction behaviour |
| Merchant | MerchantName, Purpose | Merchant and transaction-purpose analysis |
| Device | DeviceType | Device-based transaction analysis |

The model provides a common analytical foundation for both dashboard pages, allowing users to explore transaction and balance information through multiple categories and slicers.


# Power BI Dashboard Development

The Power BI report consists of two interactive pages, each designed to present a different perspective of the UPI transaction dataset.

## Page 1 – Monthly Transaction & Balance Analysis

The first dashboard page focuses on understanding monthly transaction amounts and remaining account balances throughout 2024.

The main visualization is designed to display monthly financial trends, allowing users to compare values across all twelve months. To provide flexibility in data interpretation, the dashboard includes four chart selection options, enabling users to switch between line and column charts for both transaction amounts and remaining balances.

### 1. Monthly Balance Analysis – Column Chart

The column chart presents the remaining account balance for each month using vertical columns. This visualization makes it easier to compare balance values across individual months and identify variations throughout the year.

![Monthly Balance Analysis](https://github.com/pcofficial29/UPI-Transaction-Analysis/blob/main/Balance%20By%20Month%20%20-%20Column%20Chart.png)

### 2. Monthly Balance Analysis – Line Chart

The line chart represents monthly remaining balances through connected data points. It provides a visual understanding of how account balances change over time and helps identify monthly variations and overall trends.

![Monthly Balance Analysis](https://github.com/pcofficial29/UPI-Transaction-Analysis/blob/main/Balance%20By%20Month%20-%20Line%20Chart.png)

### 3. Monthly Transaction Analysis – Column Chart

The monthly transaction column chart displays transaction amounts across the twelve months. It allows users to compare monthly transaction values and identify differences in transaction activity throughout the reporting period.

![Monthly Transaction Analysis](https://github.com/pcofficial29/UPI-Transaction-Analysis/blob/main/Transaction%20By%20Month%20-%20Column%20Chart.png)

### 4. Monthly Transaction Analysis – Line Chart

The line chart provides an alternative representation of monthly transaction amounts. By connecting monthly values, it helps users observe changes in transaction activity and understand the movement of transaction amounts over the year.

![Monthly Transaction Analysis](https://github.com/pcofficial29/UPI-Transaction-Analysis/blob/main/Transaction%20By%20Month%20-%20Line%20Chart.png)

### Interactive Dashboard Features

The first page also incorporates multiple slicers to make the dashboard interactive and allow users to explore transaction information based on different attributes.

The available filters include Bank Name Sent, Bank Name Received, City, Device Type, Gender, Age Group, Merchant Name, Payment Method, Purpose and Transaction Type.

These slicers allow users to narrow down the displayed information according to selected categories. Combined with the dynamic chart selection options, they provide flexibility in exploring monthly transaction and balance trends from different perspectives.


## Page 2 – City, Currency & Monthly Transaction Analysis

The second dashboard page focuses on detailed financial analysis using a matrix visualization.

![City, Currency & Monthly Transaction Analysis](https://github.com/pcofficial29/UPI-Transaction-Analysis/blob/main/Page%202.png)

The matrix organizes transaction amounts and remaining balances across different cities and currencies, with monthly breakdowns to support comparisons throughout the year.

Unlike the first page, which emphasizes graphical representations of monthly trends, this page provides a more structured view of financial information. Users can examine values across geographical and currency categories and compare monthly figures within the same reporting layout.

The matrix also uses conditional formatting to improve readability and make variations in financial values easier to identify. Interactive filtering further allows users to explore the information based on the available transaction attributes.



# Key Analytical Areas

The dashboards bring together several analytical perspectives to provide a broader understanding of UPI transaction activity.

| Analytical Area | Description |
|---|---|
| Financial Analysis | Examines monthly transaction amounts and remaining account balances |
| Time-Based Analysis | Explores transaction and balance movements across different months |
| Geographical Analysis | Examines transaction information across different cities |
| Currency Analysis | Organizes financial information according to currency categories |
| Customer Analysis | Supports demographic exploration through age groups and gender |
| Banking Analysis | Provides insights into sending and receiving bank information |
| Payment Analysis | Explores payment methods, payment modes and transaction types |
| Merchant Analysis | Examines merchant information and transaction purposes |
| Device Analysis | Enables exploration of transactions across different device types |

# Project Outcomes

The project demonstrates the complete process of preparing transaction data and converting it into an interactive reporting solution.

A dataset containing 20,000 transaction records was prepared using Power Query, with data type validation, missing value checks, duplicate identification and categorical data preparation incorporated into the workflow.

The creation of the Age Group field introduced an additional dimension for customer demographic analysis. In Power BI, four monthly chart visualizations were developed to represent transaction amounts and remaining account balances through both line and column charts.

The final report brings together two dashboard pages, combining graphical visualizations, matrix reporting, conditional formatting, dynamic chart selection and interactive slicers. This provides a structured way to explore financial information across different transaction, customer, banking, merchant and geographical attributes.

# Skills Demonstrated

Through this project, I applied practical skills in Microsoft Excel, Power Query and Power BI, with a focus on data preparation, validation, transformation, modelling and visualization.

The key technical skills demonstrated include:

**Data Preparation:** Excel data handling, Power Query, data cleaning, data type validation, missing value checks, duplicate validation and data transformation.

**Data Analysis:** Financial data analysis, transaction analysis, customer demographics, monthly trend analysis and multi-dimensional data exploration.

**Power BI Development:** Data modelling, interactive dashboard development, line charts, column charts, matrix visualizations, conditional formatting, slicers and dynamic chart selection.


# Connect

I am continuously developing my skills in Data Analytics, Business Intelligence, and Data Visualization.

Feel free to explore this project, share your feedback, or connect with me.

**LinkedIn:** [My LinkedIn Profile](www.linkedin.com/in/prema-chowdhury-aab8483a6)

**GitHub:** [My GitHub Profile](https://github.com/pcofficial29)

