## Why Table Permissions Matter

Example:
| User     | Permission    |
| -------- | ------------- |
| admin    | Full access   |
| lecturer | Read + update |
| student  | Read only     |
| guest    | No access     |

Without permissions:
- anyone may modify data,
- security problems occur,
- applications become unsafe.

## Basic GRANT Syntax
```sql
GRANT permission
ON table_name
TO username;
```

## Common Permissions
| Permission     | Meaning      |
| -------------- | ------------ |
| SELECT         | Read data    |
| INSERT         | Add new rows |
| UPDATE         | Modify rows  |
| DELETE         | Remove rows  |
| ALL PRIVILEGES | Full access  |


### 1. Grant SELECT Permission

Example:
```sql
GRANT SELECT
ON students
TO student;
```

Meaning:
- user can view data,
- cannot modify data.

### 2. Grant INSERT Permission
```sql
GRANT INSERT
ON students
TO student;
```

User can:
- add new records.

### 3. Grant UPDATE Permission
```sql
GRANT UPDATE
ON students
TO lecturer;
```

User can:
- modify existing rows.

### 4. Grant DELETE Permission
```sql
GRANT DELETE
ON students
TO admin;
```

User can:
- remove rows.

### 5. Grant Multiple Permissions
```sql
GRANT SELECT, INSERT, UPDATE
ON students
TO lecturer;
```

### 6. Grant Full Access
```sql
GRANT ALL PRIVILEGES
ON students
TO admin;
```

### 7. Revoke Permissions
Remove permissions using:
```sql
REVOKE INSERT
ON students
FROM student;
```

### 8. View Table Permissions
Inside psql:
```
\z students

OR

\dp students
```

Shows:
- who has access,
- what permissions they have.


## Example Scenario

### Step 1 — Create User
```sql
CREATE USER student
WITH PASSWORD 'password';
```

### Step 2 — Create Table
```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

### Step 3 — Grant Read Permission
```sql
GRANT SELECT
ON students
TO student;
```

Now:
- the student can read,
- cannot insert/update/delete.

## Permissions on All Tables
Useful for applications.
```sql
GRANT SELECT, INSERT, UPDATE
ON ALL TABLES IN SCHEMA public
TO app_user;
```

## Typical Enterprise Example

| User          | Permissions            |
| ------------- | ---------------------- |
| app_user      | SELECT, INSERT, UPDATE |
| readonly_user | SELECT only            |
| admin_user    | ALL PRIVILEGES         |


## Default Privileges
Future tables can automatically inherit permissions.

Example:
```sql
ALTER DEFAULT PRIVILEGES
IN SCHEMA public
GRANT SELECT, INSERT
ON TABLES
TO app_user;
```
>VERY important in enterprise systems.


## Sequence Permission (IMPORTANT)
PostgreSQL uses sequences for:
```
SERIAL
```

Sometimes INSERT fails because:
- user lacks sequence permission.

Solution:
```sql
GRANT USAGE, SELECT
ON SEQUENCE students_id_seq
TO student;
```

## Important Difference from MySQL
In PostgreSQL:
- permissions are stricter,
- access control is more detailed.

This makes PostgreSQL popular in:
- enterprise systems,
- banking,
- government,
- large organizations.

## Grant Database Connection
Sometimes the user cannot connect.

Need:
```sql
GRANT CONNECT
ON DATABASE studentdb
TO student;
```

## Grant Schema Usage
Important in PostgreSQL.
```sql
GRANT USAGE
ON SCHEMA public
TO student;
```

Without schema permission:
- table access may still fail.

## Complete Example
```sql
CREATE DATABASE schooldb;

CREATE USER app_user
WITH PASSWORD 'password';

GRANT CONNECT
ON DATABASE schooldb
TO app_user;

\c schooldb

GRANT USAGE
ON SCHEMA public
TO app_user;

CREATE TABLE students(
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);

GRANT SELECT, INSERT, UPDATE
ON students
TO app_user;

GRANT USAGE, SELECT
ON SEQUENCE students_id_seq
TO app_user;
```

## Real-World Example
University System

| User          | Access                   |
| ------------- | ------------------------ |
| student_user  | SELECT                   |
| lecturer_user | SELECT + UPDATE          |
| finance_user  | SELECT on payment tables |
| admin_user    | ALL PRIVILEGES           |

>This is how enterprise systems secure data.
