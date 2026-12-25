# NusaMart Database

A simple relational database schema and dummy dataset for a multi-branch retail store using SQL Server (T-SQL) for the NusaMart franchise.

## Schema Overview

The database consists of the following tables:

- `roles` & `users`: Role-based access control for Admin, Warehouse, and Cashier staff.
- `branches`: Store locations across multiple cities.
- `categories` & `products`: Inventory management with pricing, stock levels, and soft deletion support.
- `suppliers`, `purchases`, & `purchase_details`: Supplier records and restocking transactions.
- `members`: Customer loyalty program tracking points and join dates.
- `sales` & `sale_details`: Point-of-sale transactions supporting multiple payment methods (`CASH`, `DEBIT`, `QRIS`).

## Installation

1. Open SQL Server Management Studio (SSMS) or your preferred SQL Server client.
2. Open `nusamart.sql` and execute the script to create the `nusamart` database, tables, and sample data.

## Usage

This script includes dummy data (branches, products, members, 500 sales transactions, and 750 sale details) ready for querying, reporting, or backend integration. Feel free to customize it further.

## Note

The default plaintext passwords used before SHA-256 hashing for each user seed respectively are:
- ```Admin123!```
- ```Admin456!```
- ```Warehouse123!```
- ```Warehouse456!```
- ```Cashier123!```
- ```Cashier456!```
- ```Cashier789!```
- ```Cashier000!```
