# Execute Event

Executes a given event on a given HTML element.

## Usage
```
[MADCOW:htmlElementReference].executeEvent = eventType
```

## Notes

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

## Examples
```
ajaxDataEntryField.executeEvent = keyup
```


