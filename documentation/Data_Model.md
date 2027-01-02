# Data Model

## Supermarket Sales Analysis

This document describes the structure, attributes, and relationships within the supermarket sales dataset used in this project.

The dataset is organised around individual supermarket sales transactions. Each record represents a transaction and contains information about the branch, customer, product, payment, sales amount, and transaction date and time.

---

## 1. Data Model Overview

The project currently uses a single transaction-level dataset.

**Primary dataset:** `clean_data.csv`

**Grain:** One row per recorded sales transaction.

The dataset contains 1,000 records and 23 columns.

## 2. Logical Data Structure

The dataset can be understood through the following business dimensions:

| Dimension | Related Columns | Purpose |
|---|---|---|
| Transaction | Invoice ID, Date, Time | Identifies and describes each transaction |
| Branch & Location | Branch, City, Country | Provides geographical information |
| Customer | Customer_type, Gender, Rating | Describes customer-related attributes |
| Product | Product line, Unit price, Quantity | Describes purchased products |
| Payment | Payment | Identifies the payment method |
| Financial | Tax 5%, Total, cogs, gross margin percentage, gross income | Contains financial transaction information |
| Time | Hour, Month, Month No, Weekday, Weekday No | Supports time-based analysis |

## 3. Dataset Schema

| Column | Data Type | Description |
|---|---|---|
| Invoice ID | String | Transaction identifier |
| Branch | String | Supermarket branch |
| City | String | City of the branch |
| Customer_type | String | Customer category |
| Gender | String | Recorded customer gender category |
| Product line | String | Product category |
| Unit price | Float | Price per unit |
| Quantity | Integer | Units purchased |
| Tax 5% | Float | Recorded tax amount |
| Total | Float | Transaction total |
| Date | Date | Transaction date |
| Time | Time | Transaction time |
| Payment | String | Payment method |
| cogs | Float | Cost of goods sold |
| gross margin percentage | Float | Recorded gross margin percentage |
| gross income | Float | Recorded gross income |
| Rating | Float | Customer rating |
| Country | String | Country associated with transaction |
| Hour | Integer | Hour extracted from transaction time |
| Month | String | Month derived from transaction date |
| Month No | Integer | Numeric month |
| Weekday | String | Weekday derived from transaction date |
| Weekday No | Integer | Numeric weekday index |

## 4. Logical Relationship Diagram

```text
                 SUPERMARKET SALES
                        |
                 Transaction Record
                        |
       ┌────────────────┼────────────────┐
       |                |                |
   CUSTOMER           PRODUCT          LOCATION
       |                |                |
 Customer_type      Product line       Branch
 Gender             Unit price         City
 Rating             Quantity           Country
       |                |                |
       └────────────────┼────────────────┘
                        |
                   TRANSACTION
                        |
             ┌──────────┴──────────┐
             |                     |
          PAYMENT                FINANCIAL
             |                     |
          Payment             Tax 5%
                              Total
                              cogs
                              gross income
                              gross margin percentage
                        |
                      TIME
                        |
                   Date / Time
                   Hour / Month
                   Weekday
```

*This is a conceptual view of the transaction data, not a claim that separate dimension tables have already been created.*

## 5. Data Relationships

The current dataset is a flat transaction table rather than a relational database.

The following logical relationships can be used when designing a future Power BI data model:

| Entity | Logical Relationship | Purpose |
|---|---|---|
| Transaction | Customer attributes | Analyse customer purchasing behaviour |
| Transaction | Product attributes | Compare product-line performance |
| Transaction | Branch attributes | Compare branch and city performance |
| Transaction | Payment attributes | Analyse payment preferences |
| Transaction | Date and time attributes | Explore sales trends over time |

## 6. Data Quality Considerations

The following checks should be considered during preprocessing:

- Check for missing values.
- Identify duplicate transaction records.
- Validate Invoice ID uniqueness.
- Verify numerical data types.
- Check date and time formatting.
- Validate calculated financial fields.
- Check categorical values for inconsistencies.
- Verify derived time-based columns against Date and Time.

## 7. Future Data Model Improvements

The current single-table structure is suitable for initial exploratory data analysis.

For more advanced Power BI reporting, the project may be extended into a star schema consisting of:

- **Fact Sales:** Transaction-level sales, quantity, tax, cost, and gross income.
- **Dim Customer:** Customer type and gender attributes.
- **Dim Product:** Product-line information.
- **Dim Branch:** Branch and geographical information.
- **Dim Date:** Calendar date, month, and weekday attributes.
- **Dim Payment:** Payment method information.

This structure can improve organisation and support more advanced business intelligence analysis.

## 8. Purpose

This document provides a reference for understanding the dataset structure and planning future analytical and dashboard development.
