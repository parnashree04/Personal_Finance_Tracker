# FloStack — Personal Finance Tracker

FloStack is a full-stack personal finance management application that helps users track income, expenses, transactions and savings goals through an interactive dashboard. It combines a React.js frontend with PHP APIs and a MySQL/MariaDB database.

## Features

- Home page with navigation to Login and Sign Up
- User registration (Sign Up) and Login authentication
- User profile management
- Income and expense tracking
- Add, edit and delete transactions with a dedicated Actions column
- Financial dashboard and charts
- Savings goal management
- Financial reporting and PDF export
- Persistent database storage
- Light and dark mode

## Application Screenshots

### Home Page

![FloStack Home Page](screenshots/Home_Page.png)

### Login and Sign Up

| Login | Sign Up |
| --- | --- |
| ![Login Page](screenshots/Login_Page.png) | ![Sign Up Page](screenshots/Signup_Page.png) |

### Dashboard

![FloStack Dashboard](screenshots/Dashboard.png)

### Key Features

| Transactions | Adding a Transaction |
| --- | --- |
| ![Transactions Page](screenshots/Transactions_Page.png) | ![Adding Transaction](screenshots/Adding_Transaction.png) |
| **Savings Goals** | **Savings Goal Records** |
| ![Savings Goals](screenshots/Savings_goals.png) | ![Savings Goal Records](screenshots/Savings_Goal_Records.png) |
| **Financial Reports** | **Dark Mode** |
| ![Reports Page](screenshots/Reports_Page.png) | ![Dark Mode](screenshots/Dark_Mode.png) |

<details>
<summary>View user profile and settings</summary>

| User Profile | Settings |
| --- | --- |
| ![Profile Page](screenshots/Profile_page.png) | ![Settings Page](screenshots/Settings_Page.png) |

</details>

## Recent Updates

- Added a dedicated Actions column to the transaction table.
- Grouped and centered Edit and Delete buttons.
- Updated the transaction deletion logic to use the latest React state.
- Added Home, Login and Sign Up page previews.
- Added screenshots of the dashboard and other application features.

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
| jsPDF | PDF report generation |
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
├── screenshots/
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

Import `database/schema.sql` into a fresh database environment. Back up an existing database before re-importing the schema.

### 4. Database configuration

If the local configuration file does not already exist, create it from the example:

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

## Future Scope

- Monthly budget limits and spending alerts.
- Automated transaction categorization.
- Optional bank statement import.
- Deployment with improved security and performance.
