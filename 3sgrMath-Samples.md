## Supported Functions
### Count
Format: ProcessFormula("\<some_expressiong\> <b>Count(</b>\<xPath\><b>)</b>") <br/>
Sample: ProcessFormula("@B.TotalPages = Count("//B/D/P")") <br/>
Counts elements of the runtime DCO. Use following \<xPath\> parameter for:
* ".//P"- Counts all pages in Batch (All levels) 
* "//B/D/P" - Counts all pages in Batch (within documents)
* "//B/D/P/V[@n='TYPE' and text()='Main_Page']" - Counts all pages in Batch of type Main_Page
* "//B/D/P/V[@n='STATUS' and text()='1']" - Counts all pages in Batch with Status 1
* "//B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]" - Counts all pages in Batch of type Main_Page and status 1