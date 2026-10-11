## How to check the latest available version
```
brew update
brew search postgresql
```

## How to Confirm What’s Linked Right Now
```
brew list --versions postgresql
brew info postgresql
psql --version
```

## How to install PostgreSQL 16 
### Step 1: Install explicitly
```
brew install postgresql@16
```

### Step 2: Stop old version
```
brew services stop postgresql@14
```

### Step 3: Link new version
```
brew unlink postgresql@14
brew link postgresql@16 --force
```

### Step 4: Start new version
```
brew services start postgresql@16
```

### Step 5: Verify
```
psql --version
```

### Step 6: Log in
On macOS, especially when PostgreSQL is installed via Homebrew, the initial PostgreSQL superuser is often your macOS username rather than postgres.

#### Log in using your macOS username
```
psql -U zhamri -d postgres
```

#### Or simply:
```
psql postgres
```

#### Or use another database name (if already created):
```
psql studentdb
```

## References:

1. [Download postgresql](https://www.postgresql.org/download/)