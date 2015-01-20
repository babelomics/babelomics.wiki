A downloadable individual text file for each database provides results for all terms, the file has the same structure than the significant results one.

  * **Term**: identifier of the term.
  * **Term size**: number of identifiers in the input data annotated to this term.
  * **Term size (in genome)**: global size of the term in the whole genome.
  * **List1 positives**: number of identifiers of List1 annotated to the functional term.
  * **List1 negatives**: number of identifiers of List1 not annotated to the functional term.
  * **List1 percentage**: percentage of identifiers of List1 annotated to the functional term.
  * **List2 positives**: number of identifiers of List2 annotated to the functional term.
  * **List2 negatives**: number of identifiers of List2 not annotated to the functional term.
  * **List2 percentage**: percentage of identifiers of List2 annotated to the functional term.
  * **List1 positive ids**: list of identifiers in List1 annotated to this term.
  * **List2 positive ids**: list of identifiers in List2 annotated to this term.
  * **Odds ratio (log e)**: the odds ratio is a way of comparing whether the probability of a certain event is the same for two groups, the sign of it will give us the idea of which of the lists is enriched in this term. When the _log e (odds ratio)_ is positive the List1 is enriched in the term, when the _log e (odds ratio)_ is negative the enrichment is related to List2.
  * **p-value**: unadjusted p-value from the Fisher's exact test.
  * **Adjusted p-value**: adjusted p-value from the Fisher's exact test, after correcting for multiple testing, using the FDR procedure of Benjamini & Hochberg. Keep in mind to use this p-value instead of the unadjusted one as GO Enrichment is performing a great number of test simultaneously and the error rate must be corrected.
