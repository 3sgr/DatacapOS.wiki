## Datacap
Please review the following xPath articles before using proceeding with this section:
See [this](https://www.w3schools.com/xml/xpath_intro.asp) link for xPath intro and [this](http://stackoverflow.com/questions/7979705/how-to-use-sum-function-in-xpath) example for more details on how to use it. [Here](https://en.wikipedia.org/wiki/XPath) you can find overall xPath specification.<br/>
_**Note:**_ Operations below are only performed with page (aka batch) xml and exclude pages.
### Count
```
ProcessFormula("<some_expression> Count(<xPath)")
Sample:
ProcessFormula("@B.TotalPages = Count("//B/D/P")") // <- returns always True
```
Parameters: String variable formatted in accordance with xPath specification.
Counts elements of the runtime DCO. Use following \<xPath\> **Count**() parameters:<br/>

| Count Parameter  | Description |
| ---------------- | ---------------- |
| .//P  | Counts all pages in Batch (All levels)  |
| //B/D/P  | Counts all pages in Batch (within documents)  |
| //B/D/P/V[@n='TYPE' and text()='Main_Page']  | Counts all pages in Batch of type Main_Page  |
| //B/D/P/V[@n='STATUS' and text()='1']  | Counts all pages in Batch with Status 1  |
| //B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]  | Counts all pages in Batch of type Main_Page and status 1  |
### Sum
```
ProcessFormula("<some_expression> Sum(<xPath>)") <br/>
Sample:
ProcessFormula("0 == sum(//B/D/P/V[@n='STATUS']/text())") // <- returns True or False
```
Parameters: String variable formatted in accordance with xPath specification. <br/>

| Sum Parameter  | Description |
| ---------------- | ---------------- |
| //B/D/P/V[@n='STATUS']/text()  | Can be used as quick validation test that returns false if Sum of all statuses IS NOT equals 0 for all pages on the document level(ignoring batch level pages).  |
| .//V[@n='STATUS']/text()  | Sum all statuses of all nodes in a batch  | 

### SumASCII
Function specifically designed to summarize values of all nodes of the same type. A good example could be sum of all line item totals in the invoice processing or sum of all different taxes on a bill, invoice or receipt.
```
ProcessFormula("<some_expression> SumASCII(<xPath>)") <br/>
Sample:
ProcessFormula("@B.TotalInvoices = SumASCII("//B/D/P/F[@id='Invoice_Total']")) // <- returns sum of all InvoiceTotal Fields
```
Parameters: String variable formatted in accordance with xPath specification. <br/>

| Sum Parameter  | Description |
| ---------------- | ---------------- |
| //B/D/P/F[@id='Invoice_Total']  | This Can be used to calculate total amount from all invoices in the current batch .  |
| \<some_more_samples\>  | \<description\>  | 


## Algebra
## Trigonometry
## GUI XPath Tester
You can find a good sample [here](https://code.msdn.microsoft.com/windowsdesktop/Testing-XPath-queries-in-af0cc1c8) that also can be used to test all xPath expressions (including [Sum](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-Samples#sum) and [Count](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-Samples#count), but excluding [SumASCII](https://github.com/3sgr/DatacapOS/wiki/3sgrMath-Samples#sumascii), as it is Datacap-specific)