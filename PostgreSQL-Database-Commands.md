# PostgreSQL Database Commands Cheat Sheet

## 1. List all databases

```sql
\l
```

or

```sql
\list
```

---

## 2. Connect to a database

```sql
\c studentdb
```

or

```sql
\connect studentdb
```

---

## 3. Show current database

```sql
SELECT current_database();
```

---

## 4. Create a database

```sql
CREATE DATABASE studentdb;
```

Create with an owner:

```sql
CREATE DATABASE studentdb
OWNER student;
```

---

## 5. Drop a database

```sql
DROP DATABASE studentdb;
```

Drop only if it exists:

```sql
DROP DATABASE IF EXISTS studentdb;
```

> **Note:** You cannot drop the database you are currently connected to. Connect to another database (such as `postgres`) first.

```sql
\c postgres

DROP DATABASE studentdb;
```

---

## 6. Rename a database

```sql
ALTER DATABASE studentdb
RENAME TO universitydb;
```

---

## 7. Show current user

```sql
SELECT current_user;
```

---

## 8. Show PostgreSQL version

```sql
SELECT version();
```

---

## 9. Show all users (roles)

```sql
\du
```

---

## 10. Create a new user

```sql
CREATE USER lecturer
WITH PASSWORD 'password123';
```

---

## 11. Create a role with login permission

```sql
CREATE ROLE lecturer
LOGIN
PASSWORD 'password123';
```

---

## 12. Change a user's password

```sql
ALTER USER lecturer
WITH PASSWORD 'newpassword';
```

---

## 13. Delete a user

```sql
DROP USER lecturer;
```

---

## 14. Grant privileges on a database

```sql
GRANT ALL PRIVILEGES
ON DATABASE studentdb
TO lecturer;
```

---

## 15. Revoke privileges

```sql
REVOKE ALL PRIVILEGES
ON DATABASE studentdb
FROM lecturer;
```

---

## 16. List all schemas

```sql
\dn
```

---

## 17. Create a schema

```sql
CREATE SCHEMA school;
```

---

## 18. Delete a schema

```sql
DROP SCHEMA school;
```

Delete with all objects:

```sql
DROP SCHEMA school CASCADE;
```

---

## 19. Show all tables

```sql
\dt
```

---

## 20. Show all views

```sql
\dv
```

---

## 21. Show all sequences

```sql
\ds
```

---

## 22. Show all indexes

```sql
\di
```

---

## 23. Show all functions

```sql
\df
```

---

## 24. Show all extensions

```sql
\dx
```

---

## 25. Show database size

```sql
SELECT pg_size_pretty(
    pg_database_size('studentdb')
);
```

---

## 26. Show sizes of all databases

```sql
SELECT
    datname,
    pg_size_pretty(pg_database_size(datname))
FROM pg_database;
```

---

## 27. Show active connections

```sql
SELECT *
FROM pg_stat_activity;
```

---

## 28. Terminate a database connection

```sql
SELECT pg_terminate_backend(pid)
FROM pg_stat_activity
WHERE datname = 'studentdb';
```

Useful before dropping a database.

---

## 29. Backup a database

From the terminal (not inside `psql`):

```bash
pg_dump -U student studentdb > studentdb.sql
```

---

## 30. Restore a database

```bash
psql -U student studentdb < studentdb.sql
```

---

## 31. Exit PostgreSQL

```sql
\q
```

---

# PostgreSQL Database Commands Summary

| Task | Command |
|------|---------|
| List databases | `\l` |
| Connect to database | `\c database_name` |
| Current database | `SELECT current_database();` |
| Create database | `CREATE DATABASE` |
| Rename database | `ALTER DATABASE ... RENAME TO` |
| Drop database | `DROP DATABASE` |
| List users | `\du` |
| Create user | `CREATE USER` |
| Change password | `ALTER USER` |
| Delete user | `DROP USER` |
| Grant privileges | `GRANT` |
| Revoke privileges | `REVOKE` |
| List schemas | `\dn` |
| Create schema | `CREATE SCHEMA` |
| Drop schema | `DROP SCHEMA` |
| List tables | `\dt` |
| List views | `\dv` |
| List sequences | `\ds` |
| List indexes | `\di` |
| List functions | `\df` |
| List extensions | `\dx` |
| Database size | `pg_database_size()` |
| Active connections | `pg_stat_activity` |
| Backup database | `pg_dump` |
| Restore database | `psql < backup.sql` |
| Exit PostgreSQL | `\q` |

---

# Most Frequently Used Commands

```sql
-- List databases
\l

-- Connect to a database
\c studentdb

-- Show current database
SELECT current_database();

-- Show current user
SELECT current_user;

-- List users
\du

-- List tables
\dt

-- Create a database
CREATE DATABASE studentdb;

-- Drop a database
DROP DATABASE studentdb;

-- Exit PostgreSQL
\q
```