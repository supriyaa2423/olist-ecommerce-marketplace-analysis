# Olist E-Commerce Marketplace Performance & Customer Analytics

## 1. Project Overview

This project explores the Olist Brazilian E-Commerce dataset using Microsoft SQL Server. The analysis focuses on understanding marketplace performance through order trends, sales, customer purchasing behaviour, product categories, payments, seller performance and delivery efficiency.

The project involves exploring a relational dataset, performing data quality checks, establishing table relationships and writing SQL queries to answer practical business questions.

## 2. Tools & Technologies

- Microsoft SQL Server 2025 Express
- SQL Server Management Studio (SSMS)
- SQL

## 3. Dataset

The project uses the publicly available Olist Brazilian E-Commerce dataset, containing anonymised historical e-commerce records from 2016 to 2018.

The database contains nine tables:

| Table | Description |
|---|---|
| Customers | Customer information and location |
| Orders | Order details, timestamps and status |
| Order Items | Products included in each order |
| Order Payments | Payment methods and payment values |
| Order Reviews | Customer review scores |
| Products | Product details and categories |
| Sellers | Seller information and location |
| Geolocation | Postal code and geographic coordinates |
| Product Category Translation | Portuguese-to-English category mapping |

The original CSV files are not included in this repository. Dataset source and licence information are available in `dataset/dataset_source.md`.

## 4. Project Objectives

- Explore the database structure and understand the available data.
- Perform data quality checks to identify missing and inconsistent records.
- Define primary keys and foreign key relationships.
- Analyse order volume and monthly sales trends.
- Calculate average order value.
- Examine customer purchasing and repeat-order behaviour.
- Identify leading product categories and seller performance.
- Analyse payment methods and freight contribution.
- Evaluate delivery time and on-time delivery performance.
- Explore customer review scores.

## 5. SQL Work Performed

The SQL work is organised into four scripts:

| Script | Description |
|---|---|
| `01_database_setup_and_exploration.sql` | Database preparation and initial data exploration |
| `02_data_quality_checks.sql` | Missing values, invalid values and data consistency checks |
| `03_keys_and_relationships.sql` | Primary keys, foreign keys and relationship validation |
| `04_business_analysis.sql` | Business analysis covering orders, sales, customers, products, payments and delivery |

## 6. Key Business Findings

The following findings are based on the SQL analyses performed on the dataset.

### Order Performance
- Total orders: 99,441.
- Delivered orders: 96,478.
- Delivered orders represented approximately 97.02% of all orders.
- November 2017 recorded the highest monthly order volume, with 7,544 orders.

### Sales Analysis
- Total item sales across all order items: approximately R$13.59 million.
- Highest monthly delivered-order item sales occurred in November 2017, at approximately R$987,765.37.
- Average order value for delivered orders: approximately R$137.04.

*Sales calculations use item prices and exclude freight unless otherwise stated.*

### Customer Analysis
- Unique customers with at least one delivered order: 93,358.
- Customers with one delivered order: 90,557.
- Customers with more than one delivered order: 2,801.
- Repeat-customer rate: approximately 3.00%.

*Customer identification uses `customer_unique_id`, rather than the order-specific `customer_id`.*

### Product Category Analysis
- `bed_bath_table` was the leading category by quantity sold, with 11,115 items.
- Total item sales for this category were approximately R$1.04 million.

### Delivery Analysis
- Average delivery time: approximately 12.50 days.
- The calculation included 96,470 delivered orders with available delivery timestamps.
- Orders delivered on or before the estimated delivery date: 88,644.
- On-time delivery rate: approximately 91.89%.

### Customer Review Analysis
- Review score 5 had the highest number of records, with 57,328 reviews.
- This represented approximately 57.78% of the analysed reviews.

### Freight Analysis
- Total freight value across all order items: approximately R$2.25 million.
- Freight represented approximately 14.21% of the combined item and freight value.

## 7. Data Quality Observations

Data validation identified several issues that are important when interpreting the analysis:

- Some orders had missing approval, carrier handover or customer delivery timestamps.
- Some products had missing category or weight information.
- A small number of order records contained unusual timestamp sequences.
- Two product categories did not have corresponding English translations.
- Two payment records had non-positive installment counts.
- Geolocation records contained missing coordinate values.

The source data was retained rather than arbitrarily changing these records. Relevant limitations were considered when performing the analysis.

## 8. Database Relationships

Primary keys were established for eight tables. The geolocation table was left without a primary key because postal code values are repeated.

Six foreign key relationships were established and validated:

- Orders → Customers
- Order Items → Orders
- Order Items → Products
- Order Items → Sellers
- Order Payments → Orders
- Order Reviews → Orders

The category translation relationship was not enforced as a foreign key because some product categories did not have a translation mapping.

## 9. Conclusion

This project demonstrates the application of SQL to a multi-table e-commerce dataset to investigate business performance and customer behaviour.

The analysis covers order trends, sales, customer retention, product categories, seller performance, payments and delivery metrics. It also highlights the importance of data quality checks and clearly defined metrics when interpreting business data.

## 10. Repository Structure

```text
olist-ecommerce-marketplace-analysis/
│
├── README.md
│
├── dataset/
│   └── dataset_source.md
│
└── sql/
    ├── 01_database_setup_and_exploration.sql
    ├── 02_data_quality_checks.sql
    ├── 03_keys_and_relationships.sql
    └── 04_business_analysis.sql
```

## 11. Scope & Limitations

- The dataset represents historical records from 2016–2018, not current marketplace activity.
- Item sales and freight are analysed separately unless explicitly combined.
- Delivery metrics are calculated only for records with the required timestamps.
- Repeat-customer analysis uses the unique customer identifier.
- Missing and inconsistent source records may affect individual analyses.

**This is an independent educational portfolio project and is not affiliated with Olist.**

## Author

Supriyaa
