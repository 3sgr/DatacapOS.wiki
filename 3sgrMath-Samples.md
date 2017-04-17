## Datacap
### Count
Format: __ProcessFormula("\<_some_expression_\> <b>Count(</b>\<_xPath_\><b>)</b>") <br/>
Parameters: String variable formatted in accordance with [xPath](https://en.wikipedia.org/wiki/XPath) rules.
See [this](https://www.w3schools.com/xml/xpath_intro.asp) link for more details. <br/>
Sample: ProcessFormula("<b>@B.TotalPages = Count("//B/D/P")</b>") <br/>
Counts elements of the runtime DCO. Use following \<xPath\> parameter for:
* ".//P"- Counts all pages in Batch (All levels) 
* "//B/D/P" - Counts all pages in Batch (within documents)
* "//B/D/P/V[@n='TYPE' and text()='Main_Page']" - Counts all pages in Batch of type Main_Page
* "//B/D/P/V[@n='STATUS' and text()='1']" - Counts all pages in Batch with Status 1
* "//B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]" - Counts all pages in Batch of type Main_Page and status 1
## Algebra
## Trigonometry