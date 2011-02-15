# Madcow Operations - XPath Extensions

## Ends With

<table>
<tr><td>Command</td><th align="left">madcow:ends-with</th></tr>
<tr><td>Description</td><td>Tests if the supplied xpath query has a text result in which the last part of the text matches the supplied string</td></tr>
<tr><td>Usage</td><td>madcow:ends-with(xpathQuery, text)</td></tr>
<tr><td>Examples</td><td>madcow:ends-with(@id, 'Suburb')</td></tr>
</table>

## Numbers Only

<table>
<tr><td>Command</td><th align="left">madcow:numbers-only</th></tr>
<tr><td>Description</td><td>Strips any non-numeric characters from the supplied xpath string</td></tr>
<tr><td>Usage</td><td>madcow:numbers-only(xpathQuery)</td></tr>
<tr><td>Examples</td><td>madcow:numbers-only(@id)</td></tr>
</table>

## Replace All

<table>
<tr><th>Command</th><th align="left">madcow:replace-all</th></tr>
<tr><td>Description</td><td>Replaces occurances of a string, with another string within the specified xpath text. Supports Java style regular expressions.</td></tr>
<tr><td>Usage</td><td>madcow:replace-all(xpathQuery, replaceThis, withThat)</td></tr>
<tr><td>Examples</td><td>madcow:replace-all(@id, 'a', 'A) \-> replace all 'a' with 'A' within @id</td></tr>
</table>