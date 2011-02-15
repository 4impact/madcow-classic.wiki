# Creating XPath Extensions

Madcow delegates to WebTest (which in turn uses the apache xpath functions) to process the xpath queries in both mappings and test scripts.
WebTest supports much of the XPath 1.0 specification, but sometimes there are xpath functions from other specifications (such as `ends-with` from XPath 2.0),
or simply a helper function to make your xpath cleaner, which will help in the test/mappings creation.

## Create the XPath Function class

In order to implement a custom XPath function, there must be a class which extends one of the apache xpath function base classes - see [Xalan-Java Documentation](http://xml.apache.org/xalan-j/apidocs/org/apache/xpath/functions/package-summary.html).
For this example, we will create an xpath function, _ends-with_, which takes two parameters - one for the xpath query to search within, and the other for the string to check if the supplied xpath query has that text at the end of it.

>The ends-with function is already implemented in Madcow, accessible through `madcow:ends-with`

```java
package au.com.ts4impact.madcow.extension.webtest.xpath


import javax.xml.transform.TransformerException
import org.apache.xpath.XPathContext
import org.apache.xpath.functions.Function2Args
import org.apache.xpath.objects.XObject
import org.apache.xpath.objects.XBoolean

public class EndsWith extends Function2Args {
    public XObject execute(final XPathContext context) throws TransformerException {
        final String xpathQuery = getArg0().execute(context).xstr().toString();
        final String endsWithString = getArg1().execute(context).xstr().toString();
        // returns an xpath boolean, testing that the xpath query ends with the specified string
        return new XBoolean(xpathQuery.endsWith(endsWithString));
    }
}
```

## Register the XPath Namespace and Function with XPathHelper

In order for the xpath function to be accessible from the mappings/test scripts, it must be registered with the XPathHelper object.
This contains static methods to register the namespace and function details.
Continuing with the example of the ends-with function, it will be registered with the XPathHelper, in the _madcow_ namespace, accessed through the syntax of _madcow:ends-with_.

```java
    // register the root namespace, so all functions are prefixed with madcow:
    XPathHelper.registerGlobalNamespace("madcow", "http://4impact.com.au")

    // register the ends with function to delegate to the EndsWith class
    XPathHelper.registerGlobalFunction("http://4impact.com.au", "ends-with", EndsWith.class)
```

>Registration of XPath Namespace and Functions must occur in the _setUp()_ phase of the test script running