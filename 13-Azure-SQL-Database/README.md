# Azure SQL Database – Server Creation and Ubuntu VM Connectivity

## 1. Project Overview

In this practical, I created an Azure SQL Server and SQL Database using the Microsoft Azure Portal. I then connected to the database from an Ubuntu Virtual Machine using SQL Server Command-Line Tools (`sqlcmd`).

The objective was to understand how a cloud-hosted relational database can be accessed securely from a virtual machine.

### Project Details

| Component | Details |
|---|---|
| Cloud Provider | Microsoft Azure |
| Database Service | Azure SQL Database |
| SQL Server | `amber-sql-server-2026` |
| Database | `AmberDB` |
| SQL Administrator | `sqladmin` |
| Virtual Machine | `VMDATABASE` |
| Operating System | Ubuntu 24.04.5 LTS |
| VM Username | `azureuser` |
| Database Client | sqlcmd |
| Database Table | `Students` |
| SQL Port | TCP 1433 |

## 2. Architecture Overview

The practical used the following connection architecture:

```text
My Windows Computer
        |
        | SSH Connection
        v
Azure Ubuntu Virtual Machine
VMDATABASE
        |
        | SQL Connection
        | TCP Port 1433
        v
Azure SQL Server
amber-sql-server-2026
        |
        v
Azure SQL Database
AmberDB
        |
        v
Students Table
```

The Ubuntu VM acted as the client machine, while Azure SQL Database hosted the relational database.

## 3. Create Azure SQL Server and Database

### Step 1: Open Azure Portal

1. Open the Microsoft Azure Portal.
2. Search for **SQL databases**.
3. Select SQL databases.
4. Click **Create**.

### Step 2: Configure SQL Database

During database creation, configure the required subscription, resource group, database name, and server.

Database name used:

```text
AmberDB
```

### Step 3: Create SQL Server

Create a new logical SQL Server with the following name:

```text
amber-sql-server-2026
```

Configure the SQL administrator login:

```text
Username: sqladmin
Password: YourStrongPassword
```

**Important:** Never upload the actual SQL administrator password to GitHub.

### Step 4: Review and Create

1. Review the configuration.
2. Click Create.
3. Wait for Azure deployment to complete.
4. Open the SQL Database resource and verify that it is deployed.

## 4. Configure SQL Server Firewall

Azure SQL Server restricts incoming database connections through firewall rules.

To allow the Ubuntu VM to connect:

1. Open the SQL Server resource.
2. Navigate to **Networking**.
3. Open the firewall settings.
4. Add the VM's public IP address to the allowed IP rules.
5. Save the configuration.

The VM's public IP used during this practical was:

```text
20.2.68.56
```

**Why was this required?**

SQL Server uses TCP port 1433 for database connections. The firewall must allow the connecting client's public IP address.

Allowing only the required IP is safer than opening database access to everyone.

## 5. Connect to Ubuntu Virtual Machine

The Ubuntu VM used for this practical was:

```text
VM Name: VMDATABASE
Username: azureuser
OS: Ubuntu 24.04.5 LTS
Private IP: 172.16.0.4
Public IP: 20.2.68.56
```

Connect to the VM through SSH from the local terminal:

```bash
ssh -i "VMDATABASE_key.pem" azureuser@20.2.68.56
```

After successful login, the Ubuntu terminal is ready for database client setup.

## 6. Install SQL Server Command-Line Tools

To connect to Azure SQL Database from Ubuntu, SQL Server command-line tools are required.

The `sqlcmd` utility allows users to execute SQL statements from a terminal.

The SQL tools used in this practical were available at:

```text
/opt/mssql-tools18/bin/sqlcmd
```

Verify the installation:

```bash
/opt/mssql-tools18/bin/sqlcmd -?
```

## 7. Connect to Azure SQL Database

Run the following command from the Ubuntu terminal:

```bash
/opt/mssql-tools18/bin/sqlcmd \
-S tcp:amber-sql-server-2026.database.windows.net,1433 \
-d AmberDB \
-U sqladmin \
-N \
-l 60
```

Enter the SQL administrator password when prompted.

### Command Explanation

| Parameter | Purpose |
|---|---|
| `-S` | Specifies the SQL Server address |
| `tcp:` | Uses TCP protocol |
| `1433` | SQL Server port |
| `-d` | Selects the database |
| `-U` | Specifies SQL login username |
| `-N` | Enables encrypted connection |
| `-l 60` | Sets connection timeout to 60 seconds |

After successful connection, the SQL prompt appears:

```text
1>
```

This indicates that the SQL command-line session is ready.

## 8. Work with the Students Table

The database contained a table named:

```text
Students
```

To inspect its structure, execute:

```sql
EXEC sp_help 'Students';
GO
```

This command displays information about the existing table, including its columns and data types.

### Understanding SQL Commands

SQL commands are used to manage relational database records.

Common operations include:

| Operation | SQL Command |
|---|---|
| Create a table | `CREATE TABLE` |
| Insert records | `INSERT INTO` |
| Read records | `SELECT` |
| Update records | `UPDATE` |
| Delete records | `DELETE` |

Example of reading records:

```sql
SELECT * FROM Students;
GO
```

**Note:** The exact column structure of the existing `Students` table should be checked using `sp_help` before performing INSERT or UPDATE operations. The insert attempt in this practical encountered a column mismatch error.

## 9. Errors Encountered and Solutions

### Error 1: SQL Login Timeout

**Problem:** The connection attempt timed out.

**Possible causes:**
- Incorrect server address.
- SQL Server firewall not allowing the VM's public IP.
- Network connectivity problems.
- SQL Server not accepting the connection.

**Solution:** Verify the server hostname, firewall configuration, TCP port 1433, and SQL credentials.

### Error 2: Login Failed for User `sqladmin`

**Problem:** SQL Server rejected the login.

**Solution:** Verify the SQL administrator username and password. Ensure that SQL authentication is configured correctly.

### Error 3: SQL Commands Entered in Bash

**Problem:** SQL statements entered directly into the Linux shell produced syntax errors.

**Solution:** First connect using `sqlcmd`. Enter SQL statements only after the SQL prompt appears.

```text
azureuser@VMDATABASE:~$  Linux terminal

1>                              SQL prompt
```

### Error 4: Students Table Already Exists

**Problem:** Creating the `Students` table again returned:

```text
Msg 2714
There is already an object named 'Students' in the database.
```

**Solution:** The table already existed. Inspect its structure instead of creating it again.

```sql
EXEC sp_help 'Students';
GO
```

### Error 5: INSERT Column Mismatch

**Problem:** An INSERT statement returned:

```text
Msg 213
Column name or number of supplied values does not match table definition.
```

**Reason:** The supplied values did not match the existing table's column structure.

**Solution:** Inspect the table structure first and provide the correct column names and matching values.

## 10. What I Learned

Through this practical, I learned:

1. How to create an Azure SQL logical server and database.
2. How to configure SQL Server firewall access.
3. How to connect to an Ubuntu VM using SSH.
4. How to use SQL Server command-line tools on Linux.
5. How to connect to Azure SQL Database using `sqlcmd`.
6. How to inspect an existing SQL table using `sp_help`.
7. How to understand common SQL connection and query errors.
8. Why database firewall rules and secure authentication are important.

## 11. Security Best Practices

- Never publish SQL administrator passwords on GitHub.
- Do not commit private SSH keys.
- Avoid allowing database access from all public IP addresses.
- Allow only the required client IP addresses.
- Use encrypted database connections.
- Use restricted database permissions for application users instead of administrator credentials.

## 12. Final Verification Checklist

- [x] Azure SQL Server created.
- [x] Azure SQL Database `AmberDB` created.
- [x] Ubuntu VM `VMDATABASE` available.
- [x] SQL firewall configured for VM access.
- [x] SQL command-line tools used.
- [x] Connected to Azure SQL Database.
- [x] Existing `Students` table inspected.
- [x] Connection and SQL errors investigated.

---

**Project Status:** Azure SQL Database creation and Ubuntu VM connectivity practical completed.

**Technologies:** Microsoft Azure, Azure SQL Database, Ubuntu Linux, SSH, SQL Server Command-Line Tools, T-SQL.
