# PostgreSQL Table Commands Cheat Sheet

## 1. List all tables

```sql
\dt
```

---

## 2. Describe a table

```sql
\d student
```

Show more details:

```sql
\d+ student
```

---

## 3. Create a table

```sql
CREATE TABLE student (
    id SERIAL PRIMARY KEY,
    name VARCHAR(100),
    email VARCHAR(100),
    age INT
);
```

---

## 4. View all records

```sql
SELECT * FROM student;
```

---

## 5. View selected columns

```sql
SELECT id, name
FROM student;
```

---

## 6. Insert one record

```sql
INSERT INTO student(name, email, age)
VALUES ('Ali', 'ali@gmail.com', 22);
```

---

## 7. Insert multiple records

```sql
INSERT INTO student(name, email, age)
VALUES
('Ali', 'ali@gmail.com', 22),
('John', 'john@gmail.com', 20),
('Ahmad', 'ahmad@gmail.com', 24);
```

---

## 8. Update a record

```sql
UPDATE student
SET age = 23
WHERE id = 1;
```

---

## 9. Delete a record

```sql
DELETE FROM student
WHERE id = 1;
```

---

## 10. Delete all records

```sql
DELETE FROM student;
```

---

## 11. Remove all records (Fast)

```sql
TRUNCATE TABLE student;
```

Reset auto-increment value:

```sql
TRUNCATE TABLE student RESTART IDENTITY;
```

---

## 12. Drop a table

```sql
DROP TABLE student;
```

Drop only if it exists:

```sql
DROP TABLE IF EXISTS student;
```

---

## 13. Rename a table

```sql
ALTER TABLE student
RENAME TO students;
```

---

## 14. Add a column

```sql
ALTER TABLE student
ADD COLUMN phone VARCHAR(20);
```

---

## 15. Remove a column

```sql
ALTER TABLE student
DROP COLUMN phone;
```

---

## 16. Rename a column

```sql
ALTER TABLE student
RENAME COLUMN name TO full_name;
```

---

## 17. Change a column data type

```sql
ALTER TABLE student
ALTER COLUMN age TYPE BIGINT;
```

---

## 18. Count records

```sql
SELECT COUNT(*)
FROM student;
```

---

## 19. Search records

```sql
SELECT *
FROM student
WHERE age > 20;
```

---

## 20. Sort records

Ascending:

```sql
SELECT *
FROM student
ORDER BY age;
```

Descending:

```sql
SELECT *
FROM student
ORDER BY age DESC;
```

---

## 21. Limit returned rows

```sql
SELECT *
FROM student
LIMIT 5;
```

---

## 22. View table structure using Information Schema

```sql
SELECT
    column_name,
    data_type,
    is_nullable
FROM information_schema.columns
WHERE table_name = 'student';
```

---

## 23. View table size

```sql
SELECT pg_size_pretty(
    pg_total_relation_size('student')
);
```

---

## 24. Copy a table (Structure Only)

```sql
CREATE TABLE student_backup
AS TABLE student
WITH NO DATA;
```

---

## 25. Copy a table (Structure + Data)

```sql
CREATE TABLE student_backup
AS TABLE student;
```

---

## 26. Show indexes

```sql
\di
```

---

## 27. Show constraints

```sql
\d student
```

or

```sql
SELECT *
FROM information_schema.table_constraints
WHERE table_name = 'student';
```

---

## 28. List databases

```sql
\l
```

---

## 29. Connect to another database

```sql
\c studentdb
```

---

## 30. List schemas

```sql
\dn
```

---

## 31. List views

```sql
\dv
```

---

## 32. Exit PostgreSQL

```sql
\q
```

---

# PostgreSQL Table Commands Summary

| Task | Command |
|------|---------|
| List tables | `\dt` |
| Describe table | `\d table_name` |
| Create table | `CREATE TABLE` |
| Insert data | `INSERT INTO` |
| View data | `SELECT * FROM table;` |
| Update data | `UPDATE table SET ...` |
| Delete data | `DELETE FROM table;` |
| Delete all data | `DELETE FROM table;` |
| Remove all rows quickly | `TRUNCATE TABLE table;` |
| Drop table | `DROP TABLE table;` |
| Rename table | `ALTER TABLE ... RENAME TO ...` |
| Add column | `ALTER TABLE ... ADD COLUMN ...` |
| Remove column | `ALTER TABLE ... DROP COLUMN ...` |
| Rename column | `ALTER TABLE ... RENAME COLUMN ...` |
| Change column type | `ALTER TABLE ... ALTER COLUMN ... TYPE ...` |
| Count records | `SELECT COUNT(*)` |
| Search records | `WHERE` |
| Sort records | `ORDER BY` |
| Limit results | `LIMIT` |
| Show indexes | `\di` |
| Show constraints | `\d table_name` |
| List databases | `\l` |
| Switch database | `\c database_name` |
| List schemas | `\dn` |
| List views | `\dv` |
| Exit PostgreSQL | `\q` |

---

# Most Frequently Used Commands

```sql
-- List tables
\dt

-- Describe table
\d student

-- Show all records
SELECT * FROM student;

-- Insert data
INSERT INTO student(name, email, age)
VALUES ('Ali', 'ali@gmail.com', 22);

-- Update data
UPDATE student
SET age = 23
WHERE id = 1;

-- Delete data
DELETE FROM student
WHERE id = 1;

-- Count records
SELECT COUNT(*) FROM student;

-- Remove all rows
TRUNCATE TABLE student RESTART IDENTITY;

-- Drop table
DROP TABLE student;

-- Exit PostgreSQL
\q
```