Project Overview
This project implements a full Extract, Transform, Load (ETL) pipeline. It takes a raw e-commerce dataset containing transactional records and transforms it into a clean, relational structure consisting of Customers, Products, and Orders tables.

Folder Structure
raw/: Contains the original, unaltered Kaggle CSV file.
processed/: Intermediate storage for cleaned dataframes before splitting.
output/: Final destination for the normalized CSVs and the SQLite database.

ETL Steps
1. Extraction
Source: Kaggle E-commerce CSV.
Action: Data is loaded using Pandas. Initial record counts are logged to ensure data lineage.

2. Transformation (Cleaning & Standardization)
Data Integrity: Removed duplicate entries and rows with missing critical values (e.g., Customer ID).
Standardization: Converted all column headers to snake_case and ensured Date columns are in datetime format.
Feature Engineering: * Margin: Calculated as Sales - Cost.
Segment Flags: Created a high_value_flag for customers with total spend exceeding a specific threshold.

3. Data Normalization
The flat file was split into three distinct entities to reduce redundancy:
Customers Table: Unique attributes for each buyer.
Products Table: Catalog of item names, categories, and prices.
Orders Table: Transactional bridge linking customers and products.

4. Loading
File Export: Each table is saved as a .csv in the output/ folder.
Database: All tables are injected into a SQLite3 database (ecommerce.db) for SQL querying.