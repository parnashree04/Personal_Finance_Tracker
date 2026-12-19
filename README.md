# FloStack — Personal Finance Tracker

FloStack is a web-based personal finance management application designed to help users track income, expenses, transactions and savings goals through an interactive dashboard.

## Features

- User registration and authentication
- User profile management
- Income and expense tracking
- Transaction management
- Financial dashboard and charts
- Savings goal management
- Financial reporting and PDF export
- Persistent database storage

## Technology Stack

| Technology | Purpose |
|---|---|
| PHP | Backend logic and API development |
| React.js | Interactive frontend dashboard |
| Vite | Frontend development and build tool |
| JavaScript | Application functionality |
| Bootstrap | User interface styling |
| HTML5 and CSS3 | Website structure and design |
| MySQL / MariaDB | Database management |
| XAMPP | Local development environment |
| Node.js and npm | JavaScript dependency management |
| Git and GitHub | Version control |

## Project Structure

```text
Personal_Finance_Tracker/
├── api/
├── assets/
├── auth/
├── config/
│   ├── .htaccess
│   ├── database.php
│   ├── database.example.php
│   └── database.local.php
├── dashboard-react/
│   ├── public/
│   ├── src/
│   │   ├── components/
│   │   ├── hooks/
│   │   ├── pages/
│   │   └── styles/
│   ├── package.json
│   └── vite.config.js
├── database/
│   ├── .htaccess
│   └── schema.sql
├── docs/
│   ├── API.md
│   ├── DATABASE.md
│   └── SETUP.md
├── profile/
├── .gitignore
├── index.php
├── package.json
├── package-lock.json
└── README.md
```

The local database configuration and generated dependency folders are excluded from version control.

## Prerequisites

- XAMPP with Apache, PHP and MariaDB
- Node.js and npm
- Git
- Visual Studio Code or another code editor

## Installation

### 1. Project location

Place the project inside the XAMPP `htdocs` directory:

```text
C:\xampp\htdocs\Personal_Finance_Tracker
```

### 2. Start XAMPP

Start Apache and MySQL from the XAMPP Control Panel.

### 3. Database setup

Open phpMyAdmin:

```text
http://localhost/phpmyadmin/
```

Import `database/schema.sql` into a fresh database environment.

### 4. Database configuration

Create the local configuration file:

```powershell
Copy-Item config/database.example.php config/database.local.php
```

Update `config/database.local.php` with the appropriate database credentials and MySQL port.

The default MySQL port is `3306`. Change it to `3307` if required by your local XAMPP configuration.

### 5. Install dependencies

From the project root:

```powershell
npm ci
cd dashboard-react
npm ci
```

### 6. Start the React dashboard

```powershell
npm run dev
```

### 7. Open the application

```text
http://localhost/Personal_Finance_Tracker/
```

The React dashboard runs at:

```text
http://localhost:5173/
```

Keep Apache, MySQL and the React development server running.

## Production Build

From the `dashboard-react` directory:

```powershell
npm run build
```

The generated frontend files are stored in the `dist/` directory. Production hosting requires additional API URL, authentication and server configuration.

## Database Structure

The application uses four primary database tables:

- `users`
- `categories`
- `transactions`
- `savings_goal`

The database schema is available in `database/schema.sql`.

## Security Configuration

- Local database credentials are excluded from Git.
- Database and configuration directories use Apache access restrictions.
- The distributed database schema does not contain personal financial records.
- Detailed database connection errors are logged rather than displayed to users.

Further security testing is required before public deployment.

## Documentation

- [Installation Guide](docs/SETUP.md)
- [API Documentation](docs/API.md)
- [Database Documentation](docs/DATABASE.md)

## Project Status

The application is configured for local development. The React production build has been successfully generated. Additional functional testing, security improvements and performance optimization are recommended before production deployment.

## Application Screenshots

The following screenshots demonstrate the main features and user interface of FloStack.

### 1. Dashboard
![FloStack Dashboard](screenshots/Dashboard.png)

### 2. Transactions
![Transactions Page](screenshots/Transactions_Page.png)

### 3. Adding a Transaction
![Adding Transaction](screenshots/Adding_Transaction.png)

### 4. Savings Goals
![Savings Goals](screenshots/Savings_goals.png)

### 5. Savings Goal Records
![Savings Goal Records](screenshots/Savings_Goal_Records.png)

### 6. Reports
![Reports Page](screenshots/Reports_Page.png)

### 7. User Profile
![Profile Page](screenshots/Profile_page.png)

### 8. Settings
![Settings Page](screenshots/Settings_Page.png)

### 9. Dark Mode
![Dark Mode](screenshots/Dark_Mode.png)
