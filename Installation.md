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

## References:

1. [Download postgresql](https://www.postgresql.org/download/)