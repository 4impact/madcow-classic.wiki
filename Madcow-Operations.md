# Madcow Operations

## Madcow Skip

<table>
<tr><th>Operation</th><th align="left">madcowSkip</th></tr>
<tr><td>Description</td><td>Tells Madcow to skip this step. Only valid in spreadsheet or csv files. <br/>Used in subsequent tests in the same workbook to skip a step specified in the first test.</td></tr>
<tr><td>Usage</td><td>madcowSkip</td></tr>
<tr><td>Examples</td><td>N/A</td></tr>
</table>

## Check Value

<table>
<tr><th>Operation</th><th align="left">checkValue</th></tr>
<tr><td>Description</td><td>Checks a given HTML element contains a given text value.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].checkValue = [MADCOW:some text value]</td></tr>
<tr><td>Examples</td><td>countryField.checkValue = "New Zealand"</td></tr>
</table>

## Check Value Not Empty

<table>
<tr><th>Operation</th><th align="left">checkValueNotEmpty</th></tr>
<tr><td>Description</td><td>Checks a given HTML element contains a non empty text value between its opening and closing tags. <br/>
null, "" and " " are all considered empty text values.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].checkValueNotEmpty</td></tr>
<tr><td>Examples</td><td>searchResultsField.checkValueNotEmpty</td></tr>
</table>

## Execute Event

<table>
<tr><th>Operation</th><th align="left">executeEvent</th></tr>
<tr><td>Description</td><td>Executes a given event on a given HTML element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].executeEvent = eventType</td></tr>
<tr><td>Notes</td><td>The "eventType" must be one of the following.<br/>
<ul>
<li>submit</li>
<li>change</li>
<li>load</li>
<li>unload</li>
<li>focus</li>
<li>focusin</li>
<li>focusout</li>
<li>blur</li>
<li>keydown</li>
<li>keypress</li>
<li>input</li>
<li>keyup</li>
<li>reset</li>
<li>beforeunload</li>
<li>DOMContentLoaded</li>
<li>propertychange</li>
<li>readystatechange</li>
<li>error</li>
</ul></td></tr>
<tr><td>Examples</td><td>ajaxDataEntryField.executeEvent = keyup</td></tr>
</table>

## Execute SQL

<table>
<tr><th>Operation</th><th align="left">executeSql</th></tr>
<tr><td>Description</td><td>Executes some arbitrary SQL.<br/>Uses the database defined within the madcow.database.properties file.</td></tr>
<tr><td>Usage</td><td>executeSql = [MADCOW:some SQL]</td></tr>
<tr><td>Examples</td><td>executeSql = "update user set enabled = false where username = 'testUser'"</td></tr>
</table>

## Execute Javascript

<table>
<tr><th>Operation</th><th align="left">executeJavascript</th></tr>
<tr><td>Description</td><td>Executes some arbitrary Javascript on the current page.</td></tr>
<tr><td>Usage</td><td>executeJavascript = [MADCOW:some Javascript]</td></tr>
<tr><td>Examples</td><td>executeJavascript = document.PAReq.submit()</td></tr>
</table>

## ImportTemplate

<table>
<tr><th>Operation</th><th align="left">importTemplate</th></tr>
<tr><td>Description</td><td>Imports a template properties file in place at the point of the import operation in the Madcow properties test.</td></tr>
<tr><td>Note</td><td>The deprecated 'import' operation will delegate to this importTemplate operation</td></tr>
<tr><td>Usage</td><td>import = "[MADCOW:The name of the template file]"</td></tr>
<tr><td>Examples</td><td>importTemplate = "MyTemplateFile"</td></tr>
</table>

## ImportTest

<table>
<tr><th>Operation</th><th align="left">importTest</th></tr>
<tr><td>Description</td><td>Imports a test properties file in place at the point of the import operation in the Madcow properties test.</td></tr>
<tr><td>Usage</td><td>import = "[MADCOW:The name of the test file]"</td></tr>
<tr><td>Examples</td><td>importTest = "PropertiesFileMadcowTest"</td></tr>
</table>

## Is Radio Button Unselected

<table>
<tr><th>Operation</th><th align="left">isRadioButtonNotSelected</th></tr>
<tr><td>Description</td><td>Checks a given HTML radio button is not selected.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlRadioButtonReference].isRadioButtonNotSelected</td></tr>
<tr><td>Examples</td><td>userEnabled.isRadioButtonNotSelected</td></tr>
</table>

## Is Radio Button Selected

<table>
<tr><th>Operation</th><th align="left">isRadioButtonSelected</th></tr>
<tr><td>Description</td><td>Checks a given HTML radio button is selected.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlRadioButtonReference].isRadioButtonSelected</td></tr>
<tr><td>Examples</td><td>userEnabled.isRadioButtonSelected</td></tr>
</table>

## Select Checkbox

<table>
<tr><th>Operation</th><th align="left">selectCheckbox</th></tr>
<tr><td>Description</td><td>Selects a given HTML checkbox.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlCheckboxReference].selectCheckbox</td></tr>
<tr><td>Examples</td><td>userEnabled.selectCheckbox</td></tr>
</table>

## Select Field

<table>
<tr><th>Operation</th><th align="left">selectField</th></tr>
<tr><td>Description</td><td>Selects a given text value field in an HTML select element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlSelectReference].selectField = [MADCOW:field value]</td></tr>
<tr><td>Examples</td><td>countryList.selectField = "New Zealand"</td></tr>
</table>

## Show on Report

<table>
<tr><th>Operation</th><th align="left">showOnReport</th></tr>
<tr><td>Description</td><td>Shows the specified element text on the overview report.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElement].showOnReport = [MADCOW:name of reported]</td></tr>
<tr><td>Examples</td><td>country.showOnReport = "SelectedCountry"</td></tr>
<tr><td>Advanced></td><td>Show on Report also supports a format string to use when displaying the value on the report.<br/>
When displayed, it will replace all occurances of the 'value' name with the text from the element on the page.<br/>

showOnReport = [xpath: "//*[@id='addressId']",
                value: 'CreatedAddressNumber',
                valueFormatString: '&lt;a href="http://test-site/address/show/CreatedAddressNumber"&gt;View CreatedAddressNumber</a>']
</td></tr>
</table>

## Submit Form

<table>
<tr><th>Operation</th><th align="left">submitForm</th></tr>
<tr><td>Description</td><td>Submits a given HTML form element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlFormReference].submitForm</td></tr>
<tr><td>Examples</td><td>paymentForm.submitForm</td></tr>
</table>

## Test Info

<table>
<tr><th>Operation</th><th align="left">testInfo</th></tr>
<tr><td>Description</td><td>Adds some arbitary textual information to the test, this will be printed out in the test report.</td></tr>
<tr><td>Usage</td><td>testInfo = [MADCOW:some information about the test]</td></tr>
<tr><td>Examples</td><td>testInfo = "Test that the customer is able to click pay and succeed with valid data."</td></tr>
</table>

## Unselect Checkbox

<table>
<tr><th>Operation</th><th align="left">unselectCheckbox</th></tr>
<tr><td>Description</td><td>Un selects a given HTML checkbox.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlCheckboxReference].unselectCheckbox</td></tr>
<tr><td>Examples</td><td>userEnabled.unselectCheckbox</td></tr>
</table>

## Value

<table>
<tr><th>Operation</th><th align="left">value</th></tr>
<tr><td>Description</td><td>Sets the text value of an HTML element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].value = [MADCOW:field text value]</td></tr>
<tr><td>Examples</td><td>country.value = "New Zealand"</td></tr>
</table>

## Verify Text Is Not

<table>
<tr><th>Operation</th><th align="left">verifyTextIsNot</th></tr>
<tr><td>Description</td><td>Verifies that the text value doesn't exist on the page.</td></tr>
<tr><td>Usage</td><td>verifyTextIsNot = [MADCOW:text value to verify is not present]</td></tr>
<tr><td>Examples</td><td>verifyTextIsNot = "Australia"</td></tr>
</table>

## Verify Select Field Options

<table>
<tr><th>Operation</th><th align="left">verifySelectFieldOptions</th></tr>
<tr><td>Description</td><td>Verify the select field contains the given options.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlSelectReference].verifySelectFieldOptions = [List of options]</td></tr>
<tr><td>Examples</td><td>countryList.verifySelectFieldOptions = ["Australia", "New Zealand", "Japan"]</td></tr>
</table>

## Wait For Element

<table>
<tr><th>Operation</th><th align="left">waitForElement</th></tr>
<tr><td>Description</td><td>Waits for a HTML element to exist on the page, by default waits 20 seconds before reporting a test error.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].waitForElement</td></tr>
<tr><td>Examples</td><td>statusField.waitForElement</td></tr>
</table>

## Wait For Radio Button Not Selected

<table>
<tr><th>Operation</th><th align="left">waitForRadioButtonNotSelected</th></tr>
<tr><td>Description</td><td>Waits until a given HTML radio button element is not selected, by default waits 20 seconds before reporting a test error.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlRadioButtonReference].waitForRadioButtonNotSelected</td></tr>
<tr><td>Examples</td><td>theRadioButton.waitForRadioButtonNotSelected</td></tr>
</table>

## Wait For Radio Button Selected

<table>
<tr><th>Operation</th><th align="left">waitForRadioButtonSelected</th></tr>
<tr><td>Description</td><td>Waits until a given HTML radio button element is selected, by default waits 20 seconds before reporting a test error.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlRadioButtonReference].waitForRadioButtonSelected</td></tr>
<tr><td>Examples</td><td>theRadioButton.waitForRadioButtonSelected</td></tr>
</table>

## Wait For Text

<table>
<tr><th>Operation</th><th align="left">waitForText</th></tr>
<tr><td>Description</td><td>Waits for a given text value to exist for a given HTML element, by default waits 20 seconds before reporting a test error.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].waitForText = [MADCOW:text value to wait for]</td></tr>
<tr><td>Examples</td><td>myCountryField.waitForText = "New Zealand"</td></tr>
</table>

## Wait Seconds

<table>
<tr><th>Operation</th><th align="left">waitSeconds</th></tr>
<tr><td>Description</td><td>Waits for a given number for seconds before continuing to the next test operation.</td></tr>
<tr><td>Usage</td><td>waitSeconds = [MADCOW:number of seconds to wait]</td></tr>
<tr><td>Examples</td><td>waitSeconds = 10</td></tr>
</table>

## Wait Until Exists

<table>
<tr><th>Operation</th><th align="left">waitUntilExists</th></tr>
<tr><td>Description</td><td>Waits for a given HTML element to exist on the current page, by default waits 20 seconds before reporting a test error.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlElementReference].waitUntilExists </td></tr>
<tr><td>Examples</td><td>macBookProLink.waitUntilExists</td></tr>
</table>

## Click Button

<table>
<tr><th>Operation</th><th align="left">clickButton</th></tr>
<tr><td>Description</td><td>Clicks a given HTML form button element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlButtonElementReference].clickButton</td></tr>
<tr><td>Examples</td><td>payButton.clickButton</td></tr>
</table>

## Click Link

<table>
<tr><th>Operation</th><th align="left">clickLink</th></tr>
<tr><td>Description</td><td>Clicks a given HTML link element.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlLinkElementReference].clickLink</td></tr>
<tr><td>Examples</td><td>websiteLink.clickLink</td></tr>
</table>

## Follow Frame

<table>
<tr><th>Operation</th><th align="left">followFrame</th></tr>
<tr><td>Description</td><td>Locates a frame and defines it as the current response for any subsequent Madcow operations.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlFrameElementReference].followFrame</td></tr>
<tr><td>Examples</td><td>helpFrame.followFrame</td></tr>
</table>

## Previous Response

<table>
<tr><th>Operation</th><th align="left">previousResponse</th></tr>
<tr><td>Description</td><td>This operation provides the ability to revert to the previously loaded response <br/>for further testing of the previous page if testing of the current response is complete.</td></tr>
<tr><td>Usage</td><td>previousResponse</td></tr>
<tr><td>Examples</td><td>previousResponse</td></tr>
</table>

## Select Form

<table>
<tr><th>Operation</th><th align="left">selectForm</th></tr>
<tr><td>Description</td><td>This operation can be used to specify a form in the document as the current form.<br/>The current form is given precedence when locating the form to use in form-related steps.<br/>
The name parameter is optional.</td></tr>
<tr><td>Usage</td><td>selectForm</td></tr>
<tr><td>Examples</td><td>selectForm = [name : "nameOfForm"]</td></tr>
</table>

## Set Radio Button

<table>
<tr><th>Operation</th><th align="left">setRadioButton</th></tr>
<tr><td>Description</td><td>Sets a given HTML radio button.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlLinkElementReference].setRadioButton</td></tr>
<tr><td>Examples</td><td>maleRadioButton.setRadioButton</td></tr>
</table>

## Store Cookie

<table>
<tr><th>Operation</th><th align="left">storeCookie</th></tr>
<tr><td>Description</td><td>Provides the ability to store an HTTP Cookie value for later checking.</td></tr>
<tr><td>Usage</td><td>storeCookie = [name : 'nameOfTheCookie', property : 'propertyToStoreTheCookie' ]</td></tr>
<tr><td>Examples</td><td>storeCookie = [name : 'cookie1', property : 'cookie1']</td></tr>
</table>

## Store Header

<table>
<tr><th>Operation</th><th align="left">storeHeader</th></tr>
<tr><td>Description</td><td>Provides the ability to store an HTTP Header value for later checking.</td></tr>
<tr><td>Usage</td><td>storeHeader = [name : 'nameOfTheHeader', property : 'propertyToStoreTheHeader' ]</td></tr>
<tr><td>Examples</td><td>storeHeader = [name : 'header1', property : 'header1']</td></tr>
</table>

## Store Property

<table>
<tr><th>Operation</th><th align="left">storeProperty</th></tr>
<tr><td>Description</td><td>Provides the ability to store a given value into a property. It supports both dynamic properties and traditional ant properties.</td></tr>
<tr><td>Usage</td><td>storeProperty = [property : 'nameOfThePropertyToStoreTheValue', value : 'valueToStore' ]</td></tr>
<tr><td>Examples</td><td>storeProperty = [property : 'userName', value : 'admin']</td></tr>
</table>

## Store RegEx

<table>
<tr><th>Operation</th><th align="left">storeRegEx</th></tr>
<tr><td>Description</td><td>This operation stores the result of a regular expression into a property. <br/>By specifying a particular group of the regular expression it is easily to extract only a subset of a given regular expression.</td></tr>
<tr><td>Usage</td><td>storeRegEx = [property : 'name of property to receive the extracted value', text : 'the regular expression that shall be evaluated' ]</td></tr>
<tr><td>Examples</td><td>storeRegEx = [property : 'storedRegexValue', text : "/^([MADCOW:a-z0-9_\.{}-]-{}{}{-}+)@([MADCOW:\da-z\.+{-}])\.([MADCOW:a-z\.]\{2,6\})$/", description : "store the email matching the regular expression on the page"]</td></tr>
</table>

## Store XPath

<table>
<tr><th>Operation</th><th align="left">storeXPath</th></tr>
<tr><td>Description</td><td>This operation stores the result of an XPath expression into a property.</td></tr>
<tr><td>Usage</td><td>storeXPath = [property : 'nameOfProperty', xpath : 'some xpath' ]</td></tr>
<tr><td>Examples</td><td>storeXPath = [property : 'theStoredId', xpath : "//*[MADCOW:@id='Id']"]</td></tr>
</table>

## Verify Checkbox

<table>
<tr><th>Operation</th><th align="left">verifyCheckbox</th></tr>
<tr><td>Description</td><td>This operation is used to verify the state of a checkbox (checked/unchecked).</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlCheckboxElementReference].verifyCheckbox = [checked : 'yes or no' ]</td></tr>
<tr><td>Examples</td><td>notifyMeCheckbox.verifyCheckbox = [checked : 'yes']</td></tr>
</table>

## Verify Cookie

<table>
<tr><th>Operation</th><th align="left">verifyCookie</th></tr>
<tr><td>Description</td><td>Provides the ability to check an HTTP Cookie value.</td></tr>
<tr><td>Usage</td><td>verifyCookie = [name : 'cookieName', text : 'text of the cookie of interest, if omitted just checks cookie existence ]</td></tr>
<tr><td>Examples</td><td>verifyCookie = [name : 'theCookie', text '20101022']</td></tr>
</table>

## Verify Element

<table>
<tr><th>Operation</th><th align="left">verifyElement</th></tr>
<tr><td>Description</td><td>This operation verifies the existence of a particular HTML element (tag) in the result page.<br/>It is identified by its HTML element type (e.g. TITLE, HEAD, etc.) and the text value of the NAME attribute.</td></tr>
<tr><td>Usage</td><td>verifyElement = [text : 'text value to verify', type : 'html element type' ]</td></tr>
<tr><td>Examples</td><td>verifyELement = [text : 'some text', type : 'INPUT']</td></tr>
</table>

## Verify Input Field

<table>
<tr><th>Operation</th><th align="left">verifyInputField</th></tr>
<tr><td>Description</td><td>This operation verifies the value of a particular input field.<br/>It is typically used to check that input field defaults are correctly set.</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlInputFieldElementReference].verifyInputField = [value : 'value to test' ]</td></tr>
<tr><td>Examples</td><td>countryInputField.verifyInputField = [value : 'New Zealand', description : 'Check default country is set correctly']</td></tr>
</table>

## Verify Links

<table>
<tr><th>Operation</th><th align="left">verifyLinks</th></tr>
<tr><td>Description</td><td>This operation checks the validity of all links on the current page.</td></tr>
<tr><td>Usage</td><td>verifyLinks</td></tr>
<tr><td>Examples</td><td>verifyLinks</td></tr>
</table>

## Verify Property

<table>
<tr><th>Operation</th><th align="left">verifyProperty</th></tr>
<tr><td>Description</td><td>This operation verifies whether the value of a webtest dynamic property or an ant property matches an expected text value. The text value can represent a regular expression.<br/>If the text value is omitted, the step simply checks for the presence of the property.</td></tr>
<tr><td>Usage</td><td>verifyProperty = [property : 'property to verify', text : 'expected value of the property']</td></tr>
<tr><td>Examples</td><td>verifyProperty = [property : 'storedProperty', text : '123456789']</td></tr>
</table>

## Verify Text

<table>
<tr><th>Operation</th><th align="left">verifyText</th></tr>
<tr><td>Description</td><td>This operation verifies the existence of the specified string somewhere in the response received from server.</td></tr>
<tr><td>Usage</td><td>verifyText = "text to verify"</td></tr>
<tr><td>Examples</td><td>verifyText = "123456789"</td></tr>
</table>

## Verify Text Area

<table>
<tr><th>Operation</th><th align="left">verifyTextArea</th></tr>
<tr><td>Description</td><td>This operation is a "shortcut" for checkValue = [text : "value to check", type : "TEXTAREA"].</td></tr>
<tr><td>Usage</td><td>[MADCOW:htmlTextAreaElementReference].verifyTextArea = "text to verify"</td></tr>
<tr><td>Examples</td><td>theTextArea.verifyTextArea = "123456789"</td></tr>
</table>

## Verify Title

<table>
<tr><th>Operation</th><th align="left">verifyTitle</th></tr>
<tr><td>Description</td><td>This operation verifies whether the text enclosed by the HTML title tag (<TITLE> ... </TITLE>) matches some specified text.</td></tr>
<tr><td>Usage</td><td>verifyTitle = "text to verify in page title"</td></tr>
<tr><td>Examples</td><td>verifyTitle = "123456789"</td></tr>
</table>

## Verify XPath

<table>
<tr><th>Operation</th><th align="left">verifyXPath</th></tr>
<tr><td>Description</td><td>This operation verifies that an XPath expression is true or has a certain value.</td></tr>
<tr><td>Usage</td><td>verifyXPath = [xpath : "xpath expression to evaluate", text : "The expected text value" ]</td></tr>
<tr><td>Examples</td><td>verifyXPath = [xpath : "//*[MADCOW:@id='Id']", text = "100", description : "checks the id is 100"]</td></tr>
</table>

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