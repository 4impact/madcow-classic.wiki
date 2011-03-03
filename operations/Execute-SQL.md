# Execute SQL

Executes some arbitrary SQL. Uses the database defined within the madcow.database.properties file.

## Usage
```
executeSql = [MADCOW:some SQL]
```

## Examples
```
executeSql = "update user set enabled = false where username = 'testUser'"
```


