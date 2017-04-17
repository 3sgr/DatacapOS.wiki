### Count <b>ProcessFormula(\<xPath\>)
Counts elements of the runtime DCO. provide xPath parameter for:
* ".//P"- Counts all pages in Batch (All levels) 
* "//B/D/P" - Counts all pages in Batch (within documents)
* "//B/D/P/V[@n='TYPE' and text()='Main_Page']" - Counts all pages in Batch of type Main_Page
* "//B/D/P/V[@n='STATUS' and text()='1']" - Counts all pages in Batch with Status 1
* "//B/D/P[V[@n='STATUS' and text()='1'] and V[@n='TYPE' and text() ='Main_Page']]" - Counts all pages in Batch of type Main_Page and status 1
