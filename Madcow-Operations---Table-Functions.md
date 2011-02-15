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
</table>
```

## Before Using an Operation - Select a Row

Before performing any `*.table.currentRow.*` operation on a table you must first use the `*.table.selectRow` 
command to select the row, this then enables performing table commands on the selected row using the `*.table.currentRow.*` syntax.

## Table Count Rows

<table>
<tr><th>Operation</th><th align="left">table.countRows.</th></tr>
<tr><td>Description</td><td>Operation to count the rows for the HTML table, this allows subsequent verification commands test against the number of rows. <br/>
<ul>
<li>equals</li>
<li>greatherThan</li>
<li>greaterThanOrEquals</li>
<li>lessThan</li>
<li>lessThanOrEquals</li>
</ul></td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].table.countRows.[verification command] = [number to verify]</td></tr>
<tr><td>Examples</td><td>searchResultsTable.table.countRows.equals = 1<br/>  searchResultsTable.table.countRows.greaterThan = 1 <br/><br/>  searchResultsTable.table.countRows.lessThanOrEquals = 2</td></tr>
</table>

## Table Select Row

<table>
<tr><th>Operation</th><th align="left">table.selectRow</th></tr>
<tr><td>Description</td><td>Operation to select a row for the HTML table, this allows subsequent table commands to reference this row using the currentRow syntax.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].table.selectRow = [columnName1 : 'columnValue1', columnName2 : 'columnValue2']</td></tr>
<tr><td>Examples</td><td>searchResultsTable.table.selectRow = [country : 'New Zealand']</td></tr>
</table>

## Table Click Link

<table>
<tr><th>Operation</th><th align="left">table.currentRow.clickLink</th></tr>
<tr><td>Description</td><td>Clicks a link within a specific column on the current selected row in an HTML table.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlTableReference].table.currentRow.clickLink = [columnName]</td></tr>
<tr><td>Examples</td><td>searchResultsTable.table.currentRow.clickLink = 'Id'</td></tr>
</table>

## Table Check Value

<table>
<tr><th>Operation</th><th align="left">table.currentRow.checkValue</th></tr>
<tr><td>Description</td><td>Checks a table cell contains a given text value for the specified column on the current selected row in an HTML table.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlTableReference].table.currentRow.checkValue = [columnName : columnValue, columnName2 : columnValue2]</td></tr>
<tr><td>Examples</td><td>searchResultsTable.table.currentRow.checkValue = [country : 'New Zealand'] <br/>  searchResultsTable.table.currentRow.checkValue = [country : 'New Zealand', province : 'Otago']</td></tr>
</table>

## Table Value

<table>
<tr><th>Operation</th><th align="left">table.currentRow.value</th></tr>
<tr><td>Description</td><td>Sets a table cell text value with a given text value for the specified column on the current selected row in an HTML table.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlTableReference].table.currentRow.value = [columnName : columnValue, columnName2 : columnValue2]</td></tr>
<tr><td>Examples</td><td>searchResultsTable.table.currentRow.value = [country : 'New Zealand'] <br/>  searchResultsTable.table.currentRow.value = [country : 'New Zealand', province : 'Otago']</td></tr>
</table>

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