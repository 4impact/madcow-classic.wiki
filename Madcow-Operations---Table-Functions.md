# Madcow Operations - Table Functions

## Table Format

Table Commands expect a standard HTML table structure. A table with a different structure will need 
to be handled by a custom Madcow Operation plugin.
```
<table>
    <thead>
        <th></th>
    </thead>
    <tbody>
        <tr>
            <td></td>
        </tr>
    </tbody>

```

## Before Using an Operation - Select a Row

Before performing any `*.table.currentRow.*` operation on a table you must first use the `*.table.selectRow` 
command to select the row, this then enables performing table commands on the selected row using the `*.table.currentRow.*` syntax.

## Table Count Rows

Operation to count the rows for the HTML table, this allows subsequent verification commands test against the number of rows.

<ul>
<li>equals</li>
<li>greatherThan</li>
<li>greaterThanOrEquals</li>
<li>lessThan</li>
<li>lessThanOrEquals</li>
</ul>


### Usage
```
[MADCOW:htmlElementReference].table.countRows.[verification command] = [number to verify]
```

### Examples
```
searchResultsTable.table.countRows.equals = 1
searchResultsTable.table.countRows.greaterThan = 1 
searchResultsTable.table.countRows.lessThanOrEquals = 2
```

***

## Table Select Row

Operation to select a row for the HTML table, this allows subsequent table commands to reference this row using the currentRow syntax.

### Usage
```
[MADCOW:htmlElementReference].table.selectRow = [columnName1 : 'columnValue1', columnName2 : 'columnValue2']
```

### Examples
```
searchResultsTable.table.selectRow = [country : 'New Zealand']
```

***

## Table Click Link

Clicks a link within a specific column on the current selected row in an HTML table.

### Usage
```
[MADCOW:htmlTableReference].table.currentRow.clickLink = [columnName]
```

### Examples
```
searchResultsTable.table.currentRow.clickLink = 'Id'
```

***

## Table Check Value

Checks a table cell contains a given text value for the specified column on the current selected row in an HTML table.

### Usage
```
[MADCOW:htmlTableReference].table.currentRow.checkValue = [columnName : columnValue, columnName2 : columnValue2]
```

### Examples
```
searchResultsTable.table.currentRow.checkValue = [country : 'New Zealand'] 
  searchResultsTable.table.currentRow.checkValue = [country : 'New Zealand', province : 'Otago']
```

***

## Table Value

Sets a table cell text value with a given text value for the specified column on the current selected row in an HTML table.

### Usage
```
[MADCOW:htmlTableReference].table.currentRow.value = [columnName : columnValue, columnName2 : columnValue2]
```

### Examples
```
searchResultsTable.table.currentRow.value = [country : 'New Zealand'] 
searchResultsTable.table.currentRow.value = [country : 'New Zealand', province : 'Otago']
```

***

## Special Row Selection Syntax

There are two special values that simplify selecting the first or last row in a table.

### First
Select the first row in a table - `first`
```
myTable.table.selectRow = first
```

### Last
Select the last row in a table - `last`
```
myTable.table.selectRow = 'last'
```

## Special Column Selection Syntax

There are two special values that simplify selecting the first or last column in a table.

### First Column
Select the first column for the current row in a table - `firstColumn`
```
myTable.table.currentRow.clickLink = 'firstColumn'
myTable.table.currentRow.checkValue = ['firstColumn' : 'some value']
myTable.table.currentRow.value = ['firstColumn' : 'some value']
```

### Last Column
Selects the last column for the current row in a table - `lastColumn`
```
myTable.table.currentRow.clickLink = 'lastColumn'
myTable.table.currentRow.checkValue = ['lastColumn' : 'some value']
myTable.table.currentRow.value = ['lastColumn' : 'some value']
```