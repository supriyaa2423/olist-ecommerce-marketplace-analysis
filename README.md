# Olist E-commerce Marketplace Performance & Customer Analytics

## Project Overview

This project focuses on analysing a real-world Brazilian e-commerce marketplace dataset using Microsoft SQL Server.

The analysis aims to uncover insights into marketplace sales performance, customer purchasing behaviour, order trends, product categories, seller performance, payment patterns, and customer satisfaction.

The project follows an end-to-end SQL analysis approach, from dataset preparation and data quality validation to business-focused queries and actionable insights.

## Business Objectives

- Evaluate overall order and sales performance.
- Understand customer purchasing and ordering patterns.
- Identify high-performing product categories.
- Analyse seller performance and contribution.
- Examine payment methods and customer reviews.
- Identify business trends and opportunities for improvement.

## Tools & Technologies

- Microsoft SQL Server 2025 Express
- SQL Server Management Studio (SSMS)
- T-SQL

## SQL Skills Demonstrated

Planned areas of implementation:

- Data exploration and data quality checks
- Joins and aggregations
- Subqueries and Common Table Expressions (CTEs)
- Window functions
- Date-based analysis
- Business KPI calculations

## Dataset

**Source:** [Brazilian E-Commerce Public Dataset by Olist – Kaggle](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce)

The dataset contains anonymized commercial e-commerce records covering customers, orders, products, sellers, payments, reviews, and geolocation.

**Licence:** CC BY-NC-SA 4.0. The original dataset will not be redistributed in this repository.

## Database Setup & Initial Validation

The dataset was imported into a dedicated SQL Server database named `Olist_Analytics`.

### Database Structure
- 9 imported tables
- 8 primary keys
- 6 foreign key constraints

### Initial Data Validation
- Verified record counts across all nine tables.
- Checked primary key uniqueness.
- Validated candidate foreign key relationships before creating constraints.
- Identified 13 product records belonging to two categories missing from the translation table.
- Preserved original records and documented the translation exception.
- Identified missing geolocation coordinates without replacing or inventing values.

Further data quality checks and exploratory analysis are in progress.

## Project Status

**Current Status: Database Setup and Initial Relationship Validation Completed**

### Completed
- Created the Olist_Analytics database in Microsoft SQL Server.
- Imported all nine original dataset tables.
- Resolved data import issues and validated record counts.
- Identified and created eight primary keys.
- Validated six foreign key relationships.
- Created and verified six foreign key constraints.
- Identified unmatched product category translations and documented the data quality exception.

### In Progress
- Systematic data quality checks.
- Exploratory Data Analysis (EDA).
- Business KPI identification.
- Business-focused SQL analysis.

### Upcoming
- Advanced SQL analysis using joins, CTEs and window functions.
- Business insights and recommendations.
- Project documentation and final findings.

## Author

Supriyaa
