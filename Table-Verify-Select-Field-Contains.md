# Table Verify Select Field Contains

Allows the user to check the options available in a select field for a given table row. All of the options specified in the test must be in the mapped select field, but the select may contain options not specified in the test script. This differs from [[Table Verify Select Field Options]] in that the test script doesn't have to specify all options in the select field.

## Usage
```
[MADCOW:htmlTableReference].table.currentRow.verifySelectFieldContains = [columnName : [List of options]]
```

## Examples
```
#Select contains 'New Zealand','Australia','Singapore','Indonesia', but we only care about Australia and NZ
searchResultsTable.table.currentRow.verifySelectFieldContains = [country : ['New Zealand','Australia'] ] 
```