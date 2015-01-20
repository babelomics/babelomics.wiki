  * **Number of significant terms per DB**
  
  A three-column table showing the number of significant terms encountered after the functional analysis.
   - **DB**: the name of the database analysed. Only the databases with at least one gene annotated in one of the lists are analysed by GO Enrichment.
   - **Total number of significant terms**: number of significant terms highlighted in red if the test had positive results.

  * **Table of significant terms per DB**

  In this section you will find, in case that a database has significant terms (depending on the p-value selected) a downloadable text file and a table both containing information about the significant terms, and a representation of the DAG in GO databases.
The table originally sorted by the adjusted p-value can be sorted up and down by clicking in the column headings. In the bottom of the table the user can move within the various pages which the table has been broken down.
    - **Term**: description and id of the term, you can follow the link to _general databases_ as Ensembl or novo|seek or to more specific data related to the term in its original database, for instance the pathway plot of a KEGG pathway.
    - **Term size**: number of identifiers in the input data annotated to this term.
    - **Term size (in genome)**: global size of the term in the whole genome.
    - **Term annotation % per list**: percentage of identifiers in each list annotated to the term respect to the total number of identifiers. The percentage is represented as a darker colour bar (red List1 and blue List2) meaning highlighting the list with higher percentage and lighter for the list with lower percentage.
    - **Annotated ids**: list identifiers annotated to this term. By clicking each of the the list of genes can be accessed through a pop-up window where each gene is connected to its accession in Ensembl.
    - **Odds ratio (log e)**: the odds ratio is a way of comparing whether the probability of a certain event is the same for two groups, the sign of it will give us the idea of which of the lists is enriched in this term. When the _log e (odds ratio)_ is positive the List1 is enriched in the term, when the _log e (odds ratio)_ is negative the enrichment is related to List2.
    - **p-value**: unadjusted p-value from the Fisher's exact test.
    - **Adjusted p-value**: adjusted p-value from the Fisher's exact test, after correcting for multiple testing, using the FDR procedure of Benjamini & Hochberg. Keep in mind to use this p-value instead of the unadjusted one as GO Enrichment is performing a great number of test simultaneously and the error rate must be corrected.
The representation of the DAG in GO databases analysis represents the GO terms coloured by the adjusted p-value of their enrichment in the lists, note that this feature will only create the DAG when up to 100 GO terms are significant.
