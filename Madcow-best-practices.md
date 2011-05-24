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

## Use a version control system to store tests

Version Control Systems (VCS) like Subversion (SVN) or Git are useful additions to your test development. VCSs give you the ability to retrieve old versions of your tests, share tests with other testers, tag revisions of tests and, branch and merge tests.

Subversion is probably to simplest open-source VCS to learn. For more information see http://subversion.apache.org/

## Spreadsheet versus Properties tests

Spreadsheet tests are useful when you want to create multiple test scenarios with the only difference being the data used in each scenario. They are also useful if you wish to test certain algorithms or calculations being performed by the system under test as these can be modeled in the spreadsheet test.

Properties tests are more flexible than spreadsheet tests and should be used for most of the functional testing. As the test scenarios become more complex the use of data parameters and templates allows re-use of the test scripts as discussed above. 