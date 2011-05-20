# Templates

Madcow provides the ability to define a set of templates, which can be imported into a test. This allows for a common set of test functions to be defined and reused throughout multiple tests.

## Defining a Template

Templates are properties files defined *outside* of the default Madcow `test` folder - by default, under `templates`.
They support the same syntax and operations as a normal Madcow properties file test, with the main difference being that are not run as part of the collection of tests.

```
CountryTemplate.properties:

searchResults.table.selectRow = ['Country' : 'New Zealand']
searchResults.table.currentRow.checkValue = ['Country' : 'New Zealand', 'lastColumn' : 'NZD']
```

## Using a Template

A template is included into a Test file, using the Madcow syntax of `import`.
This will put all the contents of the specified template into the test.

To import a template named _CountryTemplate_:
```
testInfo = Test various countries
import = CountryTemplate
```

When executed, this will expand to
```
testInfo = Test various countries

searchResults.table.selectRow = ['Country' : 'New Zealand']
searchResults.table.currentRow.checkValue = ['Country' : 'New Zealand', 'lastColumn' : 'NZD']
```

> When importing a template, exclude the _.properties_ file extension!

## Data Parameters and Templates

As templates support all Madcow operations, they support the use of [[Data Parameters]].
This enables the user to create generic functionality, which can be reused by altering the data passed to the template from a test.

Building on the examples previously, we could pass through the currency and country being searched for in the template from our test.

### Country Template
```
searchResults.table.selectRow = ['Country' : @selectedCountry]
searchResults.table.currentRow.checkValue = ['Country' : '@selectedCountry', 'lastColumn' : '@selectedCountryCurrency']
```

### CountryTest
```
testInfo = Test various countries

@selectedCountry = Australia
@selectedCountryCurrency = AUD
import = CountryTemplate

@selectedCountry = New Zealand
@selectedCountryCurrency = NZD
import = CountryTemplate

@selectedCountry = United States of America
@selectedCountryCurrency = USD
import = CountryTemplate
```

### Expanded version of CountryTest
```
testInfo = Test various countries

searchResults.table.selectRow = ['Country' : 'Australia']
searchResults.table.currentRow.checkValue = ['Country' : 'Australia', 'lastColumn' : 'AUD']

searchResults.table.selectRow = ['Country' : 'New Zealand']
searchResults.table.currentRow.checkValue = ['Country' : 'New Zealand', 'lastColumn' : 'NZD']

searchResults.table.selectRow = ['Country' : 'United States of America']
searchResults.table.currentRow.checkValue = ['Country' : 'United States of America', 'lastColumn' : 'USD']
```

## Default Values for Parameters in Templates

In order to maxamise the flexibility of templates, you can define a default value for any of the parameters used in the template. You can define a default value for a parmeter like so `{parameterName}.default={parameterValue}`. The following example illustrates how.

### Country Template with Defaults
```
@selectedCountry.default=Australia
@selectedCountryCurrency.default=AUD

searchResults.table.selectRow = ['Country' : @selectedCountry]
searchResults.table.currentRow.checkValue = ['Country' : '@selectedCountry', 'lastColumn' : '@selectedCountryCurrency']
```

### CountryTest with Defaults
```
testInfo = Test various countries

# Uses default values - Australia, and AUD
import = CountryTemplate
```