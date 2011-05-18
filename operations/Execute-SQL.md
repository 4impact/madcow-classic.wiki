# Execute SQL

Executes some arbitrary SQL. Please note that a database configuration needs to be defined within the `madcow.database.properties` file.

## Usage
```
executeSql = [some SQL]
```

## Examples
```
executeSql = "update user set enabled = false where username = 'testUser'"
```


