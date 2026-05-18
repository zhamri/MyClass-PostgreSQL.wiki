## Why Use PostgreSQL with Docker?

Advantages:
- Easy setup
- Same environment everywhere
- No manual installation
- Easy backup/remove
- Good for teaching and testing
- Excellent for Spring Boot projects
- Portable across machines

## Basic
### 1. Pull PostgreSQL Docker Image
Download official PostgreSQL image:
```
docker pull postgres
```

### 2. Run PostgreSQL Container
Basic example:
```bash
docker run --name postgres-container \
-e POSTGRES_USER=student \
-e POSTGRES_PASSWORD=password \
-e POSTGRES_DB=studentdb \
-p 5432:5432 \
-d postgres
```

### 3. What Happens Automatically?
Docker automatically creates:
```bash
Database: studentdb
Username: student
Password: password
```

### 4. Understand Important Parameters

| Parameter           | Meaning           |
| ------------------- | ----------------- |
| `--name`            | Container name    |
| `POSTGRES_USER`     | Database username |
| `POSTGRES_PASSWORD` | Database password |
| `POSTGRES_DB`       | Database name     |
| `-p 5432:5432`      | Port mapping      |
| `-d`                | Run in background |


### 5. Check Running Containers
```
docker ps
```

### 6. Stop Container
```
docker stop postgres-container
```

### 7. Start Container Again
```
docker start postgres-container
```

### 8. Remove Container
```
docker rm postgres-container
```
>This removes the container only.

### 9. Access PostgreSQL Container
Open shell:
```bash
docker exec -it postgres-container bash
```

### 10. Access PostgreSQL Command Line
Inside container:
```bash
psql -U student -d studentdb
```

### 11. Persistent Storage (VERY IMPORTANT)
Without volume:
- all data disappears when container removed.

Use volume:
```bash
docker run --name postgres-container \
-e POSTGRES_USER=student \
-e POSTGRES_PASSWORD=password \
-e POSTGRES_DB=studentdb \
-v postgres_data:/var/lib/postgresql/data \
-p 5432:5432 \
-d postgres
```

### 12. Why Volume is Important
Volume stores:
- database files,
- tables,
- records,
- users.

Even if the container is deleted:
- data remains.


## Docker Compose (IMPORTANT)
Instead of long docker run commands.

Example:
```yml
services:

  postgres:
    image: postgres
    container_name: postgres-container

    environment:
      POSTGRES_USER: student
      POSTGRES_PASSWORD: password
      POSTGRES_DB: studentdb

    ports:
      - "5432:5432"

    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

### 1. Start Docker Compose
```
docker compose up -d
```

### 2. Stop Docker Compose
```
docker compose down
```

### 3. Common Docker Commands

| Command                 | Purpose         |
| ----------------------- | --------------- |
| `docker ps`             | Show containers |
| `docker images`         | Show images     |
| `docker logs container` | Show logs       |
| `docker exec -it`       | Enter container |
| `docker stop`           | Stop container  |
| `docker start`          | Start container |

### 4. View Container Logs
```
docker logs postgres-container
```

## Backup & Restore
### 1. Backup Database
```bash
docker exec postgres-container \
pg_dump -U student studentdb > backup.sql
```

### 2. Restore Database
```bash
docker exec -i postgres-container \
psql -U student -d studentdb < backup.sql
```

## Complete Example
Docker Run
```bash
docker run --name postgres-container \
-e POSTGRES_USER=student \
-e POSTGRES_PASSWORD=password \
-e POSTGRES_DB=schooldb \
-v postgres_data:/var/lib/postgresql/data \
-p 5432:5432 \
-d postgres
```

## Connect
```bash
docker exec -it postgres-container psql -U student -d schooldb
```

## Create Table
```sql
CREATE TABLE students(
    id SERIAL PRIMARY KEY,
    name VARCHAR(100)
);
```

## JDBC URL
```
jdbc:postgresql://localhost:5432/schooldb
```
