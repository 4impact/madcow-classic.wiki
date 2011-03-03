# Verify XPath

This operation verifies that an XPath expression is true or has a certain value.

## Usage
```
verifyXPath = [xpath : "xpath expression to evaluate", text : "The expected text value" ]
```

## Examples
```
verifyXPath = [xpath : "//*[MADCOW:@id='Id']", text = "100", description : "checks the id is 100"]
```


