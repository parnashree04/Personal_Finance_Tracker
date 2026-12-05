# Installation and Setup Guide

## 1. Required Software

Install XAMPP, Node.js, npm and Git.

## 2. Project Directory

Place the Personal_Finance_Tracker project inside:

```text
C:\xampp\htdocs\Personal_Finance_Tracker
```

## 3. Start Database and Web Server

Open the XAMPP Control Panel and start Apache and MySQL.

## 4. Import Database

Open phpMyAdmin at `http://localhost/phpmyadmin/`.

Import the `database/schema.sql` file into a fresh installation.

Do not import the schema over an existing database without reviewing and backing up that database.

## 5. Configure Database

From the project root:

```powershell
Copy-Item config/database.example.php config/database.local.php
```

Edit the local configuration with the correct host, username, password, database name and port.

## 6. Install Dependencies

```powershell
npm ci
cd dashboard-react
npm ci
```

## 7. Start Application

```powershell
npm run dev
```

Keep the terminal running.

Open `http://localhost/Personal_Finance_Tracker/` and register a new account.

## 8. Troubleshooting

| Problem | Solution |
|---|---|
| Database connection failed | Check MySQL status, credentials and port |
| Missing database configuration | Create database.local.php from the example |
| Missing script: dev | Run npm commands inside dashboard-react |
| Dashboard not loading | Ensure Vite is running on port 5173 |
| Missing database tables | Verify that schema.sql has been imported |
| 403 on database or config directories | Expected when Apache access protection is enabled |

## 9. Restarting the Application

Start Apache and MySQL, then execute:

```powershell
cd C:\xampp\htdocs\Personal_Finance_Tracker\dashboard-react
npm run dev
```

Dependencies do not need to be reinstalled every time.