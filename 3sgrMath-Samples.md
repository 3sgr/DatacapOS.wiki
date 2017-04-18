## Datacap
Please review the following xPath articles before using proceeding with this section:
See [this](https://www.w3schools.com/xml/xpath_intro.asp) link for xPath intro and [this](http://stackoverflow.com/questions/7979705/how-to-use-sum-function-in-xpath) example for more details on how to use it. [Here](https://en.wikipedia.org/wiki/XPath) you can find overall xPath specification.
### Count
Format: __ProcessFormula("\<_some_expression_\> <b>Count(</b>\<_xPath_\><b>)</b>") <br/>
Parameters: String variable formatted in accordance with xPath specification.
Sample: ProcessFormula("<b>@B.TotalPages = Count("//B/D/P")</b>") <br/>
Counts elements of the runtime DCO. Use following \<xPath\> parameter for:
* "*//P"- Counts all pages in Batch (All levels) 
* "//B/D/P" - Counts all pages in Batch (within documents)
* "//B/D/P/V[@n='TYPE' and text()='Main_Page']" - Counts all pages in Batch of type Main_Page
* "//B/D/P/V[@n='STATUS' and text()='1']" - Counts all pages in Batch with Status 1
* "//B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]" - Counts all pages in Batch of type Main_Page and status 1
### Sum
Format: __ProcessFormula("\<_some_expression_\> <b>Sum(</b>\<_xPath_\><b>)</b>") <br/>
Parameters: String variable formatted in accordance with xPath specification.
Sample: ProcessFormula("<b>0 \< sum(//B/D/P/V[@n='STATUS']/text())</b>") <br/>
This sample provides a quick Validation Test that returns false if Sum of all statuses IS NOT equals 0 for all pages on the document level, ignoring batch level pages.

## Algebra
## Trigonometry