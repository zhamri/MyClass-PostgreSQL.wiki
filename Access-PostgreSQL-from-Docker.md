# Access PostgreSQL from Inside a Docker Container

## Step 1. Enter the Docker container

```bash
docker exec -it postgres-container sh
```

You should see something like:

```text
/ #
```

or

```text
#
```

---

## Step 2. Start PostgreSQL (`psql`)

Since `psql` defaults to connecting to a database with the same name as the user, specify the database explicitly.

Connect to the default `postgres` database:

```bash
psql -U zhamri -d postgres
```

or, if your database is `zhamridb`:

```bash
psql -U zhamri -d zhamridb
```

---

## Step 3. Verify the connection

Check the current database:

```sql
SELECT current_database();
```

Check the current user:

```sql
SELECT current_user;
```

Example output:

```text
 current_database
------------------
 zhamridb

 current_user
-------------
 zhamri
```

---

## Step 4. List all databases

```sql
\l
```

---

## Step 5. Switch to another database

```sql
\c studentdb
```

or

```sql
\c zhamridb
```

---

## Step 6. Exit PostgreSQL

```sql
\q
```

---

## Step 7. Exit the Docker container

```bash
exit
```

---

# Complete Example

```bash
# Enter the Docker container
docker exec -it postgres-container sh

# Inside the container, connect to PostgreSQL
psql -U zhamri -d postgres

# PostgreSQL commands
\l
SELECT current_database();
\c zhamridb
\dt
\q

# Exit the Docker container
exit
```

---

# Troubleshooting

### Error

```text
FATAL: database "postgres" does not exist
```

This means the `postgres` database does not exist in your PostgreSQL instance.

To list all available databases:

```bash
psql -U zhamri -l
```

Example output:

```text
                                   List of databases
     Name      | Owner  | Encoding | Collate | Ctype
---------------+--------+----------+---------+--------
 postgres      | zhamri | UTF8     | C.UTF-8 | C.UTF-8
 studentdb     | zhamri | UTF8     | C.UTF-8 | C.UTF-8
 zhamridb      | zhamri | UTF8     | C.UTF-8 | C.UTF-8
```

Then connect to the desired database:

```bash
psql -U zhamri -d zhamridb
```