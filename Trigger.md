# Example:

## Create Table:

```sql
CREATE TABLE COMPANY(
   ID INT PRIMARY KEY     NOT NULL,
   NAME           TEXT    NOT NULL,
   AGE            INT     NOT NULL,
   ADDRESS        CHAR(50),
   SALARY         REAL
);

CREATE TABLE AUDIT(
   EMP_ID INT NOT NULL,
   ENTRY_DATE TEXT NOT NULL
);

```

## Create Trigger:

```sql
CREATE TRIGGER example_trigger AFTER INSERT ON COMPANY
FOR EACH ROW EXECUTE PROCEDURE auditlogfunc();
```

## Create Function:

```sql
CREATE OR REPLACE FUNCTION auditlogfunc() RETURNS TRIGGER AS $example_table$
   BEGIN
      INSERT INTO AUDIT(EMP_ID, ENTRY_DATE) VALUES (new.ID, current_timestamp);
      RETURN NEW;
   END;
$example_table$ LANGUAGE plpgsql;
```

## Insert a record:

```sql
INSERT INTO COMPANY (ID,NAME,AGE,ADDRESS,SALARY)
VALUES (1, 'Paul', 32, 'California', 20000.00 );
```

## Listing TRIGGERS:

```sql
SELECT * FROM pg_trigger;
```

>If you want to list the triggers on a particular table, then use AND clause with table name as follows:

```sql
SELECT tgname FROM pg_trigger, pg_class WHERE tgrelid=pg_class.oid AND relname='company';
```

## References:

1. [PostgreSQL-TRIGGERS](https://www.tutorialspoint.com/postgresql/postgresql_triggers.htm)
1. [Creating the First Trigger In PostgreSQL](http://www.postgresqltutorial.com/creating-first-trigger-postgresql/)