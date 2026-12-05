# Database Documentation

## Database Overview

- Database name: personal_finance
- Database engine: MySQL / MariaDB
- Storage engine: InnoDB
- Character encoding: utf8mb4
- Schema file: database/schema.sql

## Database Tables

### users

Stores registered user accounts.

| Column | Data type |
|---|---|
| id | INT, Primary Key |
| name | VARCHAR(100) |
| email | VARCHAR(255), Unique |
| password | VARCHAR(255) |
| created_at | TIMESTAMP |

### categories

Stores user-specific income and expense categories.

| Column | Data type |
|---|---|
| id | INT, Primary Key |
| user_id | INT, Foreign Key |
| name | VARCHAR(100) |
| type | ENUM('income','expense') |

### transactions

Stores financial transactions.

| Column | Data type |
|---|---|
| id | INT, Primary Key |
| user_id | INT, Foreign Key |
| category_id | INT, Foreign Key |
| type | ENUM('income','expense') |
| amount | DECIMAL(12,2) |
| description | TEXT |
| transaction_date | DATE |
| created_at | TIMESTAMP |

### savings_goal

Stores user savings goals.

| Column | Data type |
|---|---|
| id | INT, Primary Key |
| user_id | INT, Foreign Key |
| goal_name | VARCHAR(150) |
| target_amount | DECIMAL(12,2) |
| current_amount | DECIMAL(12,2) |
| deadline | DATE |
| created_by | VARCHAR(100) |
| created_at | TIMESTAMP |

## Table Relationships

- One user can have multiple categories.
- One user can have multiple transactions.
- One user can have multiple savings goals.
- One category can be associated with multiple transactions.

## Database Configuration

The database connection is managed by config/database.php.

Local credentials are stored in config/database.local.php, which is excluded from Git.

## Database Privacy

The distributed schema contains table definitions only. Personal accounts, password hashes and financial transactions must not be committed to the repository.

Database backups containing personal information should be stored securely outside the public web directory.