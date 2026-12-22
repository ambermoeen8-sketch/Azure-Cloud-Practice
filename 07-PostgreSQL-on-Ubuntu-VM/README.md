# PostgreSQL Installation and Node.js Integration on Ubuntu VM

## 1. Objective

The objective of this practical is to install PostgreSQL on an Ubuntu Virtual Machine, create a database and table, insert records, and connect PostgreSQL with a Node.js application.

## 2. What is PostgreSQL?

PostgreSQL is an open-source relational database management system (RDBMS).

It stores data in tables containing rows and columns. It supports SQL queries for creating, reading, updating, and deleting data.

## 3. Architecture

```text
User
  |
  v
Node.js Application
  |
  v
PostgreSQL Database
  |
  v
Users Table
```

Node.js communicates with PostgreSQL using the `pg` package.

## 4. Install PostgreSQL on Ubuntu VM

### Step 1: Update Ubuntu Packages

```bash
sudo apt update
```

This command updates the package information available to Ubuntu.

### Step 2: Install PostgreSQL

```bash
sudo apt install postgresql postgresql-contrib -y
```

This installs PostgreSQL and additional contributed utilities.

### Step 3: Check PostgreSQL Service

```bash
sudo systemctl status postgresql
```

If PostgreSQL is running, the service status should show `active (exited)` or an active service state, depending on the Ubuntu package setup.

Enable PostgreSQL to start automatically:

```bash
sudo systemctl enable postgresql
```

## 5. Access PostgreSQL

Switch to the PostgreSQL administrative account:

```bash
sudo -u postgres psql
```

The PostgreSQL command-line interface opens.

## 6. Create Database and User

### Create Database

```sql
CREATE DATABASE myapp;
```

### Create Application User

```sql
CREATE USER appuser WITH PASSWORD 'CHANGE_THIS_STRONG_PASSWORD';
```

Replace the example password with a strong password. Never publish the real password on GitHub.

### Grant Database Access

```sql
GRANT ALL PRIVILEGES ON DATABASE myapp TO appuser;
```

Connect to the database:

```sql
\c myapp
```

Grant schema permissions:

```sql
GRANT USAGE, CREATE ON SCHEMA public TO appuser;
```

## 7. Create a Table

Create a `users` table:

```sql
CREATE TABLE users (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100) NOT NULL,
    email VARCHAR(150) UNIQUE NOT NULL,
    created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

This table contains:

| Column | Description |
|---|---|
| id | Unique user ID |
| name | User's name |
| email | Unique email address |
| created_at | Record creation time |

## 8. Insert Sample Data

```sql
INSERT INTO users (name, email)
VALUES ('Amber', 'amber@example.com');
```

## 9. Retrieve Records

```sql
SELECT * FROM users;
```

This query displays all records from the users table.

## 10. Connect Node.js with PostgreSQL

### Step 1: Create Node.js Project

On the Ubuntu VM:

```bash
mkdir node-postgres-app
cd node-postgres-app
npm init -y
```

### Step 2: Install Required Packages

```bash
npm install express pg dotenv
```

- `express`: Creates the Node.js web server.
- `pg`: Connects Node.js with PostgreSQL.
- `dotenv`: Loads environment variables.

### Step 3: Create Environment File

Create a `.env` file:

```env
DB_HOST=127.0.0.1
DB_PORT=5432
DB_NAME=myapp
DB_USER=appuser
DB_PASSWORD=YOUR_REAL_PASSWORD
```

Do not upload this file to GitHub.

Add the following to `.gitignore`:

```text
node_modules/
.env
```

### Step 4: Create Database Connection

Create a file named `db.js`:

```javascript
const { Pool } = require('pg');
require('dotenv').config();

const pool = new Pool({
    host: process.env.DB_HOST,
    port: process.env.DB_PORT,
    database: process.env.DB_NAME,
    user: process.env.DB_USER,
    password: process.env.DB_PASSWORD
});

module.exports = pool;
```

This creates a PostgreSQL connection pool using the environment variables.

### Step 5: Create Express Application

Create `app.js`:

```javascript
const express = require('express');
const pool = require('./db');

const app = express();

app.use(express.json());

app.get('/', (req, res) => {
    res.send('Node.js PostgreSQL Application is Running');
});

app.get('/users', async (req, res) => {
    try {
        const result = await pool.query('SELECT * FROM users');
        res.json(result.rows);
    } catch (error) {
        console.error(error);
        res.status(500).json({ error: 'Database query failed' });
    }
});

app.listen(3000, '0.0.0.0', () => {
    console.log('Server running on port 3000');
});
```

### Step 6: Start Application

```bash
node app.js
```

The application starts on port 3000.

## 11. Test the Application

From the Ubuntu VM:

```bash
curl http://127.0.0.1:3000
```

Test the users API:

```bash
curl http://127.0.0.1:3000/users
```

The `/users` endpoint should return the records stored in PostgreSQL.

## 12. Important Networking Concepts

| Component | Port | Purpose |
|---|---:|---|
| Node.js | 3000 | Application access |
| PostgreSQL | 5432 | Database connections |

When Node.js and PostgreSQL run on the same VM, Node.js can connect to PostgreSQL using `127.0.0.1`.

Do not expose PostgreSQL port 5432 to the entire internet. Keep database access restricted to trusted systems.

## 13. Troubleshooting

| Problem | Possible Solution |
|---|---|
| PostgreSQL service not running | Check `sudo systemctl status postgresql` |
| Database connection refused | Verify PostgreSQL service and port |
| Password authentication failed | Check database username and password |
| Database does not exist | Verify database name |
| Node.js module not found | Run `npm install` |
| API returns database error | Check database connection and table permissions |

## 14. Conclusion

In this practical, I learned how to install PostgreSQL on an Ubuntu VM, create a database and user, create a table, insert and retrieve records, and connect PostgreSQL with a Node.js application.

This practical demonstrates how backend applications communicate with relational databases in a cloud-hosted environment.
