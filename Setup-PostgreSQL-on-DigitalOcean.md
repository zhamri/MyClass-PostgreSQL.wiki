## 1. Create a file Using touch
```
touch zhamri_compose_postgresql.yml
```

## 2. Open the file using Vim
```
vim zhamri_compose_postgresql.yml
```

## 3. Enter INSERT Mode
Inside vim:

Press:
```
i
```

You will see:
```
-- INSERT --
```
at the bottom.


## 4. Paste the Docker Compose Content
```yml
services:

  postgres:
    image: postgres:16-alpine
    container_name: postgres-container

    environment:
      POSTGRES_USER: student
      POSTGRES_PASSWORD: password
      POSTGRES_DB: studentdb

    ports:
      - "5432:5432"

    restart: unless-stopped

    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

## 5. Save and Exit Vim
Press:
```
ESC
```

Then type:
```
:wq
```

Then press:
```
ENTER
```

Explanation:
```
: → command mode
w → write/save
q → quit
```

## Important Vim Commands

| Action            | Command |
| ----------------- | ------- |
| Insert mode       | `i`     |
| Save              | `:w`    |
| Quit              | `:q`    |
| Save & Quit       | `:wq`   |
| Quit without save | `:q!`   |

## 6. Verify File Content
```
cat zhamri_compose_postgresql.yml
```

## 7. Run Docker Compose
```
docker compose -f zhamri_compose_postgresql.yml up -d
```

## Complete Workflow
```
touch zhamri_compose_postgresql.yml

vim zhamri_compose_postgresql.yml

docker compose -f zhamri_compose_postgresql.yml up -d
```

## Start & Stop
### Stop
```
docker compose -f zhamri_compose_postgresql.yml stop
```

### Start Again
```
docker compose -f zhamri_compose_postgresql.yml start
```

## Remove Container
```
docker compose -f zhamri_compose_postgresql.yml down
```

## Difference Between Commands

| Command   | Meaning                        |
| --------- | ------------------------------ |
| `up -d`   | Create + start                 |
| `start`   | Start existing container       |
| `stop`    | Stop container                 |
| `restart` | Restart container              |
| `down`    | Stop + remove container        |
| `down -v` | Remove container + volume/data |


## Verify PostgreSQL Works
```
docker exec -it postgres-container psql -U student -d studentdb
```

If successful:
```
studentdb=#
```
