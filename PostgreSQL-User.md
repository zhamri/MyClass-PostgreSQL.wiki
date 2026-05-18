## Typical Workflow
```
Install PostgreSQL
        ↓
Create Database
        ↓
Create User
        ↓
Grant Privileges
        ↓
Connect Using JDBC
        ↓
Develop Application
```

## Important User Concepts
### 1. LOGIN
Allows user to connect.

### 2. SUPERUSER
Full admin access.

### 3. CREATEDB
Can create databases.

Example:
```sql
ALTER USER student CREATEDB;
```

### 4. CREATEROLE
Can create/manage users.

Example:
```sql
ALTER USER student CREATEROLE;
```

### 5. Default PostgreSQL User
After installation, PostgreSQL usually creates:
```
postgres
```
>This is the default administrator user.

Equivalent to:
```
root
```
in MySQL.

### 6. Login Using User
```
psql -U postgres
```

### 7. Login Using User + Database
```
psql -U postgres -d studentdb
```

## Create User
### 1. Create New User
Basic Syntax
```sql
CREATE USER student
WITH PASSWORD 'password';
```

### 2. Create User with Login Permission
```sql
CREATE USER student
WITH LOGIN
PASSWORD 'password';
```

### 3. Create User with Superuser Permission
```sql
CREATE USER admin
WITH SUPERUSER
PASSWORD 'admin123';
```
>Superuser can do EVERYTHING.

Usually only for:
- database administrators,
- server administrators.

## View All Users
Inside psql:
```
\du
```

Example output:
```
 Role name | Attributes
-----------+----------------
 postgres  | Superuser
 student   |
 ```

## Change User Password
```sql
ALTER USER student
WITH PASSWORD 'newpassword';
```

## Delete User
```sql
DROP USER student;
```

## Grant Database Access
Creating a user alone is NOT enough. Need to grant permissions.

Example:
```sql
GRANT ALL PRIVILEGES
ON DATABASE studentdb
TO student;
```

## Important Commands Summary

| Command       | Purpose           |
| ------------- | ----------------- |
| `\du`         | Show users        |
| `CREATE USER` | Create user       |
| `ALTER USER`  | Modify user       |
| `DROP USER`   | Delete user       |
| `GRANT`       | Give permission   |
| `REVOKE`      | Remove permission |

## Complete Example

```sql
CREATE DATABASE schooldb;

CREATE USER student
WITH PASSWORD 'password';

GRANT ALL PRIVILEGES
ON DATABASE schooldb
TO student;
```

Then connect:
```
psql -U student -d schooldb
```

## Read-Only User Example
```sql
CREATE USER readonly
WITH PASSWORD 'readonly123';

GRANT CONNECT
ON DATABASE studentdb
TO readonly;

GRANT SELECT
ON ALL TABLES IN SCHEMA public
TO readonly;
```

Useful for:
- reporting,
- analytics,
- dashboards.

## Enterprise Concepts
In enterprise systems:
- each application has its own user,
- permissions are limited,
- superuser access is restricted,
- auditing is important.

Example:
- cms_user
- finance_user
- report_user
- api_user
- developer
- readonly_user




