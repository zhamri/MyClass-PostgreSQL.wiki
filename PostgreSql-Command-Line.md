## Login
### 1. Login Using psql
```
psql -U postgres
```

Explanation:
1. psql → PostgreSQL CLI
1. -U → username
1. postgres → default admin user

### 2. Login to Specific Database
```
psql -U postgres -d studentdb
```

### 3. Login Using Host and Port
```
psql -h localhost -p 5432 -U postgres
```

### 4. Common PostgreSQL Prompt
```
postgres=#

OR

studentdb=#
```

## Database
### 1. Show All Databases
```
\l

OR

\list
```

### 2. Create Database
```
CREATE DATABASE studentdb;
```

### 3. Connect to Database
```
\c studentdb
```

Meaning: `connect`

### 4. Delete Database
```
DROP DATABASE studentdb;
```

## Table
### 1. Show Tables
```
\dt
```

### 2. Create Table
```sql
CREATE TABLE students (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100)
);
```

### 3. PostgreSQL SERIAL
Automatically creates auto-increment integer.

Equivalent in MySQL:
```
AUTO_INCREMENT
```

### 4. Describe Table Structure
```
\d students
```

### 5. Insert Data
```sql
INSERT INTO students(name, email)
VALUES ('Ali', 'ali@gmail.com');
```

### 6. Retrieve Data
```sql
SELECT * FROM students;
```

### 7. Update Data
```sql
UPDATE students
SET email='new@gmail.com'
WHERE id=1;
```

### 8. Delete Data
```sql
DELETE FROM students
WHERE id=1;
```

### 9. Delete Table
```sql
DROP TABLE students;
```

## Exit PostgreSQL
```
\q
```

## Important PostgreSQL Meta Commands

| Command     | Purpose          |
| ----------- | ---------------- |
| `\l`        | List databases   |
| `\c dbname` | Connect database |
| `\dt`       | Show tables      |
| `\d table`  | Describe table   |
| `\du`       | Show users       |
| `\q`        | Quit             |


## PostgreSQL Data Types

| Type         | Description    |
| ------------ | -------------- |
| `INTEGER`    | Integer        |
| `SERIAL`     | Auto increment |
| `VARCHAR(n)` | String         |
| `TEXT`       | Long text      |
| `BOOLEAN`    | True/False     |
| `DATE`       | Date           |
| `TIMESTAMP`  | Date + time    |

## PostgreSQL vs MySQL Syntax

| MySQL          | PostgreSQL |
| -------------- | ---------- |
| AUTO_INCREMENT | SERIAL     |
| SHOW TABLES    | \dt        |
| DESCRIBE table | \d table   |
| USE dbname     | \c dbname  |


## Complete Example

```sql
CREATE DATABASE schooldb;

\c schooldb

CREATE TABLE students(
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    program VARCHAR(100)
);

INSERT INTO students(name, program)
VALUES ('Ali', 'Software Engineering');

SELECT * FROM students;
```




