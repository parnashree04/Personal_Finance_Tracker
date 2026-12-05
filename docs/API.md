# FloStack API Documentation

## 1. Overview

FloStack uses PHP-based JSON API endpoints to connect the React dashboard with the MySQL/MariaDB database.

### Base URL

```
http://localhost/Personal_Finance_Tracker/api/
```

### Frontend URL

```
http://localhost:5173/
```

## 2. Authentication

All API endpoints require an authenticated PHP session.

The backend identifies the logged-in user through:

```php
$_SESSION["user_id"]
```

React requests must include session credentials:

```javascript
credentials: "include"
```

Unauthenticated requests return:

```json
{
  "success": false,
  "message": "User not logged in"
}
```

## 3. Request and Response Format

JSON request bodies should use:

```
Content-Type: application/json
```

The backend returns JSON responses during normal execution.

Successful write operations generally return:

```json
{
  "success": true,
  "message": "Operation completed successfully"
}
```

The message above is illustrative. Actual messages are documented below.

HTTP methods listed in this document describe intended API usage. Explicit server-side method enforcement is not currently implemented.

## 4. API Endpoints

| Endpoint | Intended method | Description |
|---|---|---|
| user.php | GET | Retrieve authenticated user information |
| dashboard.php | GET | Retrieve financial statistics |
| get_transactions.php | GET | Retrieve transactions |
| add_transaction.php | POST | Create a transaction |
| update_transaction.php | POST | Update a transaction |
| delete_transaction.php | POST | Delete a transaction |
| get_savings_goals.php | GET | Retrieve savings goals |
| add_savings_goal.php | POST | Create a savings goal |
| update_savings_goal.php | POST | Update a savings goal |

## 5. User API

### GET /user.php

Returns the authenticated user's name and email address.

Request body: None.

Example response:

```json
{
  "success": true,
  "name": "Demo User",
  "email": "demo@example.com"
}
```

If the user does not exist:

```json
{
  "success": false,
  "message": "User not found"
}
```

## 6. Dashboard API

### GET /dashboard.php

Returns financial statistics for the authenticated user.

Request body: None.

Example response:

```json
{
  "success": true,
  "balance": 24500,
  "income": 25000,
  "expenses": 500,
  "savings": 24500,
  "incomeChange": 0,
  "expenseChange": 0,
  "balanceChange": 0,
  "savingsChange": 0,
  "chartData": [
    {
      "month": "Dec",
      "income": 25000,
      "expense": 500
    }
  ]
}
```

### Response Fields

| Field | Description |
|---|---|
| balance | All-time income minus all-time expenses |
| income | Current calendar month income |
| expenses | Current calendar month expenses |
| savings | Current month income minus expenses |
| incomeChange | Income percentage change compared with the previous month |
| expenseChange | Expense percentage change compared with the previous month |
| balanceChange | All-time balance compared with the previous month's net income |
| savingsChange | Monthly savings percentage change |
| chartData | Monthly income and expense totals |

Percentage changes are rounded to one decimal place. When the relevant previous-month denominator is unavailable or zero, the API returns zero.

Chart entries are grouped chronologically by year and month, but the response includes only abbreviated month names.

## 7. Transaction APIs

### POST /add_transaction.php

Creates a financial transaction.

Example request:

```json
{
  "type": "income",
  "amount": 25000,
  "category": "Salary",
  "description": "Monthly salary",
  "date": "2026-12-06"
}
```

| Parameter | Type | Required |
|---|---|---|
| type | String: income or expense | Yes |
| amount | Number | Yes |
| category | String | Yes |
| description | String | No |
| date | YYYY-MM-DD | Yes |

If the category does not exist for the authenticated user and transaction type, the backend creates it automatically.

Successful response:

```json
{
  "success": true,
  "message": "Transaction added successfully"
}
```

Possible failure messages:

- Please fill all required fields
- Failed to create category
- Failed to add transaction

### GET /get_transactions.php

Returns transactions belonging to the authenticated user.

Request body: None.

Example response:

```json
{
  "success": true,
  "transactions": [
    {
      "id": 1,
      "type": "income",
      "amount": "25000.00",
      "description": "Monthly salary",
      "transaction_date": "2026-12-06",
      "category": "Salary"
    }
  ]
}
```

Transactions are ordered by transaction date and ID in descending order.

An empty transaction history returns an empty transactions array.

Decimal values retrieved