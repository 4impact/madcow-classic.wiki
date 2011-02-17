# Madcow Operations

## Madcow Skip

Tells Madcow to skip this step. Only valid in spreadsheet or csv files.

Used in subsequent tests in the same workbook to skip a step specified in the first test.

### Usage
```
madcowSkip
```

### Examples
```
N/A
```
***

## Check Value

Checks a given HTML element contains a given text value.

### Usage
```
[MADCOW:htmlElementReference].checkValue = [MADCOW:some text value]
```

### Examples
```
countryField.checkValue = "New Zealand"
```
***

## Check Value Not Empty

Checks a given HTML element contains a non empty text value between its opening and closing tags. null, "" and " " are all considered empty text values.

### Usage
```
[MADCOW:htmlElementReference].checkValueNotEmpty
```

### Examples
```
searchResultsField.checkValueNotEmpty
```
***

## Execute Event

Executes a given event on a given HTML element.

### Usage
```
[MADCOW:htmlElementReference].executeEvent = eventType
```

### Notes

The "eventType" must be one of the following.

* submit
* change
* load
* unload
* focus
* focusin
* focusout
* blur
* keydown
* keypress
* input
* keyup
* reset
* beforeunload
* DOMContentLoaded
* propertychange
* readystatechange
* error
```

### Examples
```
ajaxDataEntryField.executeEvent = keyup
```
***

## Execute SQL

Executes some arbitrary SQL. Uses the database defined within the madcow.database.properties file.

### Usage
```
executeSql = [MADCOW:some SQL]
```

### Examples
```
executeSql = "update user set enabled = false where username = 'testUser'"
```
***

## Execute Javascript

Executes some arbitrary Javascript on the current page.

### Usage
```
executeJavascript = [MADCOW:some Javascript]
```

### Examples
```
executeJavascript = document.PAReq.submit()
```
***

## ImportTemplate

Imports a template properties file in place at the point of the import operation in the Madcow properties test.
> The deprecated 'import' operation will delegate to this importTemplate operation

### Usage
```
import = "[MADCOW:The name of the template file]"
```

### Examples
```
importTemplate = "MyTemplateFile"
```
***

## ImportTest

Imports a test properties file in place at the point of the import operation in the Madcow properties test.

### Usage
```
import = "[MADCOW:The name of the test file]"
```

### Examples
```
importTest = "PropertiesFileMadcowTest"
```
***

## Is Radio Button Unselected

Checks a given HTML radio button is not selected.

### Usage
```
[MADCOW:htmlRadioButtonReference].isRadioButtonNotSelected
```

### Examples
```
userEnabled.isRadioButtonNotSelected
```
***

## Is Radio Button Selected

Checks a given HTML radio button is selected.

### Usage
```
[MADCOW:htmlRadioButtonReference].isRadioButtonSelected
```

### Examples
```
userEnabled.isRadioButtonSelected
```
***

## Select Checkbox

Selects a given HTML checkbox.

### Usage
```
[MADCOW:htmlCheckboxReference].selectCheckbox
```

### Examples
```
userEnabled.selectCheckbox
```
***

## Select Field

Selects a given text value field in an HTML select element.

### Usage
```
[MADCOW:htmlSelectReference].selectField = [MADCOW:field value]
```

### Examples
```
countryList.selectField = "New Zealand"
```
***

## Show on Report

Shows the specified element text on the overview report.

### Usage
```
[MADCOW:htmlElement].showOnReport = [MADCOW:name of reported]
```

### Examples
```
country.showOnReport = "SelectedCountry"
```

### Advanced

Show on Report also supports a format string to use when displaying the value on the report.

When displayed, it will replace all occurances of the 'value' name with the text from the element on the page.

```
showOnReport = [xpath: "//*[@id='addressId']",
                value: 'CreatedAddressNumber',
                valueFormatString: '&lt;a href="http://test-site/address/show/CreatedAddressNumber"&gt;View CreatedAddressNumber</a>']
```
***

## Submit Form

Submits a given HTML form element.

### Usage
```
[MADCOW:htmlFormReference].submitForm
```

### Examples
```
paymentForm.submitForm
```
***

## Test Info

Adds some arbitary textual information to the test, this will be printed out in the test report.

### Usage
```
testInfo = [MADCOW:some information about the test]
```

### Examples
```
testInfo = "Test that the customer is able to click pay and succeed with valid data."
```
***

## Unselect Checkbox

Un-selects a given HTML checkbox.

### Usage
```
[MADCOW:htmlCheckboxReference].unselectCheckbox
```

### Examples
```
userEnabled.unselectCheckbox
```
***

## Value

Sets the text value of an HTML element.

### Usage
```
[MADCOW:htmlElementReference].value = [MADCOW:field text value]
```

### Examples
```
country.value = "New Zealand"
```
***

## Verify Text Is Not

Verifies that the text value doesn't exist on the page.

### Usage
```
verifyTextIsNot = [MADCOW:text value to verify is not present]
```

### Examples
```
verifyTextIsNot = "Australia"
```
***

## Verify Select Field Options

Verify the select field contains the given options.

### Usage
```
[MADCOW:htmlSelectReference].verifySelectFieldOptions = [List of options]
```

### Examples
```
countryList.verifySelectFieldOptions = ["Australia", "New Zealand", "Japan"]
```
***

## Wait For Element

Waits for a HTML element to exist on the page, by default waits 20 seconds before reporting a test error.

### Usage
```
[MADCOW:htmlElementReference].waitForElement
```

### Examples
```
statusField.waitForElement
```
***

## Wait For Radio Button Not Selected

Waits until a given HTML radio button element is not selected, by default waits 20 seconds before reporting a test error.

### Usage
```
[MADCOW:htmlRadioButtonReference].waitForRadioButtonNotSelected
```

### Examples
```
theRadioButton.waitForRadioButtonNotSelected
```
***

## Wait For Radio Button Selected

Waits until a given HTML radio button element is selected, by default waits 20 seconds before reporting a test error.

### Usage
```
[MADCOW:htmlRadioButtonReference].waitForRadioButtonSelected
```

### Examples
```
theRadioButton.waitForRadioButtonSelected
```
***

## Wait For Text

Waits for a given text value to exist for a given HTML element, by default waits 20 seconds before reporting a test error.

### Usage
```
[MADCOW:htmlElementReference].waitForText = [MADCOW:text value to wait for]
```

### Examples
```
myCountryField.waitForText = "New Zealand"
```
***

## Wait Seconds

Waits for a given number for seconds before continuing to the next test operation.

### Usage
```
waitSeconds = [MADCOW:number of seconds to wait]
```

### Examples
```
waitSeconds = 10
```
***

## Wait Until Exists

Waits for a given HTML element to exist on the current page, by default waits 20 seconds before reporting a test error.

### Usage
```
[MADCOW:htmlElementReference].waitUntilExists 
```

### Examples
```
macBookProLink.waitUntilExists
```
***

## Click Button

Clicks a given HTML form button element.

### Usage
```
[MADCOW:htmlButtonElementReference].clickButton
```

### Examples
```
payButton.clickButton
```
***

## Click Link

Clicks a given HTML link element.

### Usage
```
[MADCOW:htmlLinkElementReference].clickLink
```

### Examples
```
websiteLink.clickLink
```
***

## Follow Frame

Locates a frame and defines it as the current response for any subsequent Madcow operations.

### Usage
```
[MADCOW:htmlFrameElementReference].followFrame
```

### Examples
```
helpFrame.followFrame
```
***

## Previous Response

This operation provides the ability to revert to the previously loaded response for further testing of the previous page if testing of the current response is complete.

### Usage
```
previousResponse
```

### Examples
```
previousResponse
```
***

## Select Form

This operation can be used to specify a form in the document as the current form. The current form is given precedence when locating the form to use in form-related steps. The name parameter is optional.

### Usage
```
selectForm
```

### Examples
```
selectForm = [name : "nameOfForm"]
```
***

## Set Radio Button

Sets a given HTML radio button.

### Usage
```
[MADCOW:htmlLinkElementReference].setRadioButton
```

### Examples
```
maleRadioButton.setRadioButton
```
***

## Store Cookie

Provides the ability to store an HTTP Cookie value for later checking.

### Usage
```
storeCookie = [name : 'nameOfTheCookie', property : 'propertyToStoreTheCookie' ]
```

### Examples
```
storeCookie = [name : 'cookie1', property : 'cookie1']
```
***

## Store Header

Provides the ability to store an HTTP Header value for later checking.

### Usage
```
storeHeader = [name : 'nameOfTheHeader', property : 'propertyToStoreTheHeader' ]
```

### Examples
```
storeHeader = [name : 'header1', property : 'header1']
```
***

## Store Property

Provides the ability to store a given value into a property. It supports both dynamic properties and traditional ant properties.

### Usage
```
storeProperty = [property : 'nameOfThePropertyToStoreTheValue', value : 'valueToStore' ]
```

### Examples
```
storeProperty = [property : 'userName', value : 'admin']
```
***

## Store RegEx

This operation stores the result of a regular expression into a property.

By specifying a particular group of the regular expression it is easily to extract only a subset of a given regular expression.

### Usage
```
storeRegEx = [property : 'name of property to receive the extracted value', text : 'the regular expression that shall be evaluated' ]
```

### Examples
```
storeRegEx = [property : 'storedRegexValue', text : "/^([MADCOW:a-z0-9_\.{}-]-{}{}{-}+)@([MADCOW:\da-z\.+{-}])\.([MADCOW:a-z\.]\{2,6\})$/", description : "store the email matching the regular expression on the page"]
```
***

## Store XPath

This operation stores the result of an XPath expression into a property.

### Usage
```
storeXPath = [property : 'nameOfProperty', xpath : 'some xpath' ]
```

### Examples
```
storeXPath = [property : 'theStoredId', xpath : "//*[MADCOW:@id='Id']"]
```
***

## Verify Checkbox

This operation is used to verify the state of a checkbox (checked/unchecked).

### Usage
```
[MADCOW:htmlCheckboxElementReference].verifyCheckbox = [checked : 'yes or no' ]
```

### Examples
```
notifyMeCheckbox.verifyCheckbox = [checked : 'yes']
```
***

## Verify Cookie

Provides the ability to check an HTTP Cookie value.

### Usage
```
verifyCookie = [name : 'cookieName', text : 'text of the cookie of interest, if omitted just checks cookie existence ]
```

### Examples
```
verifyCookie = [name : 'theCookie', text '20101022']
```
***

## Verify Element

This operation verifies the existence of a particular HTML element (tag) in the result page. It is identified by its HTML element type (e.g. TITLE, HEAD, etc.) and the text value of the NAME attribute.

### Usage
```
verifyElement = [text : 'text value to verify', type : 'html element type' ]
```

### Examples
```
verifyELement = [text : 'some text', type : 'INPUT']
```
***

## Verify Input Field

This operation verifies the value of a particular input field.

It is typically used to check that input field defaults are correctly set.

### Usage
```
[MADCOW:htmlInputFieldElementReference].verifyInputField = [value : 'value to test' ]
```

### Examples
```
countryInputField.verifyInputField = [value : 'New Zealand', description : 'Check default country is set correctly']
```
***

## Verify Links

This operation checks the validity of all links on the current page.

### Usage
```
verifyLinks
```

### Examples
```
verifyLinks
```
***

## Verify Property

This operation verifies whether the value of a webtest dynamic property or an ant property matches an expected text value. The text value can represent a regular expression. If the text value is omitted, the step simply checks for the presence of the property.

### Usage
```
verifyProperty = [property : 'property to verify', text : 'expected value of the property']
```

### Examples
```
verifyProperty = [property : 'storedProperty', text : '123456789']
```
***

## Verify Text

This operation verifies the existence of the specified string somewhere in the response received from server.

### Usage
```
verifyText = "text to verify"
```

### Examples
```
verifyText = "123456789"
```
***

## Verify Text Area

This operation is a "shortcut" for checkValue = [text : "value to check", type : "TEXTAREA"].

### Usage
```
[MADCOW:htmlTextAreaElementReference].verifyTextArea = "text to verify"
```

### Examples
```
theTextArea.verifyTextArea = "123456789"
```
***

## Verify Title

This operation verifies whether the text enclosed by the HTML title tag (<TITLE> ... </TITLE>) matches some specified text.

### Usage
```
verifyTitle = "text to verify in page title"
```

### Examples
```
verifyTitle = "123456789"
```
***

## Verify XPath

This operation verifies that an XPath expression is true or has a certain value.

### Usage
```
verifyXPath = [xpath : "xpath expression to evaluate", text : "The expected text value" ]
```

### Examples
```
verifyXPath = [xpath : "//*[MADCOW:@id='Id']", text = "100", description : "checks the id is 100"]
```
***

## More Complex Usage of Operations

Any step can be used and passed multiple supported parameters by passing a "map" to the Madcow operation.
```
[Optional HTML Element Id].webTestOperation = [paramter1 : "value1", parameter2 : "value2"]
```

For example:
```
htmlLinkElementId.clickLink = [description : "clicking the html link"]
```

or

```
verifyText = [regex : "/^([a-z0-9_\.-]+)@([\da-z\.-]+)\.([a-z\.]{2,6})$/", description : "checking for the emails"]
```