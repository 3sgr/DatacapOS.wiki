## Datacap
Please review the following xPath articles before using proceeding with this section:
See [this](https://www.w3schools.com/xml/xpath_intro.asp) link for xPath intro and [this](http://stackoverflow.com/questions/7979705/how-to-use-sum-function-in-xpath) example for more details on how to use it. [Here](https://en.wikipedia.org/wiki/XPath) you can find overall xPath specification.<br/>
_**Note:**_ Operations below are only performed with page (aka batch) xml and exclude pages.
### Count
```
ProcessFormula("<some_expression> Count(<xPath)")
```
Parameters: String variable formatted in accordance with xPath specification.
Sample: ProcessFormula("**@B.TotalPages = Count("//B/D/P")**") <br/>
Counts elements of the runtime DCO. Use following \<xPath\> **Count**() parameters:<br/>

| Command | Description |
| --- | --- |
| git status | List all new or modified files |
| git diff | Show file differences that haven't been staged |



| Count Parameter  | Description |
| ---------------- | ---------------- |
| "*//P"  | Counts all pages in Batch (All levels)  |
| "//B/D/P"  | Counts all pages in Batch (within documents)  |
| "//B/D/P/V[@n='TYPE' and text()='Main_Page']"  | Counts all pages in Batch of type Main_Page  |
| "//B/D/P/V[@n='STATUS' and text()='1']"  | Counts all pages in Batch with Status 1  |
| "//B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]"  | Counts all pages in Batch of type Main_Page and status 1  |
### Sum
Format: __ProcessFormula("\<_some_expression_\> **Sum(**\<_xPath_\>**)**") <br/>
Parameters: String variable formatted in accordance with xPath specification.
Sample: ProcessFormula("@B.BatchStatus = **sum(//B/D/P/V[@n='STATUS']/text())**") <br/>
Use following \<xPath\> **Sum()** parameters: 
* "//B/D/P/V[@n='STATUS']/text()" - Quick Validation test that returns false if Sum of all statuses IS NOT equals 0 for all pages on the document level, ignoring batch level pages.
* "*//V[@n='STATUS']/text()" - Sum all statuses of all nodes in the batch
* 
## Algebra
## Trigonometry