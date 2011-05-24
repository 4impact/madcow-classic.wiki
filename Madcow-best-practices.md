# Madcow Best Practices

## Re-use test steps using templates rather than copy-and-paste

Rather than copying sections of Grass scripts between test scripts, use data parameters, default parameters  and templates to generalise the steps for re-use. Although this increases the complexity of writing a single script it has a number of advantages:

* If the "shared" page changes you only need to fix the shared template and not all the tests.
* Hide unimportant steps from the test making it easier to see what the test is doing.
* Save time when writing your next script.
* Give sections in your test meaningful names instead of Grass steps. e.g.

```
importTemplate  = Login
....
```

instead of 
```
@username.default = Fred
@password.default = Flintstone

invokeUrl = TEST_SITE

usernameField.value = @username
passwordField.value = @password

submitButton.click
...
```
