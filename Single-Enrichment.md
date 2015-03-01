* [Input data](Single-enrichment#input-data)
* [Steps](Single-enrichment#steps)
* [Interpreting the output results](Single-enrichment#interpreting-the-output-results)
* [Citing](Single-enrichment#citing)

***

## Input data

The input for the **Single Enrichment Analysis** is a list of genes, transcripts or proteins. If you have a ranked list of the whole genome or proteome, we recommend you to use [Gene Set Enrichment](functional#gene-set-enrichment).

## Steps

1. Online **examples**.  Here you can load small datasets from our server. You can use them to run examples and see how the tool works. Click on the links to load the data. **Example1**: *motor _vs_ apoptosis*. The two lists contain genes associated to motor and apoptosis processes. With this analysis we can compare the terms enriched in each list and see that the significant terms are clearly associated to their appropriate list.

2. **Define your comparison**. Input data should be a raw counts matrix upload as the data type *ID list*. See data types [here](Data Types).

  Single Enrichment offers two modes to define your comparison:
  - *Id List _vs_ Id List*: computing functional enrichment analysis between two list of identifiers of interest.
  - *Id List _vs_ Rest of genome*: computing functional enrichment analysis of a list of identifiers respect against the rest of the genome.

3. **Select your data**. Here you can select the dataset you want to analyse by single enrichment. You should have uploaded it previously using the _Upload_ or directly from _Select your data_. Your data should be tagged as  _idlist_ data type.

  In case the _Id List vs Id List_ has been chosen, the two lists must be selected using _Select your data_ and _List 2_ boxes. When the second list is the rest of the genome or the complementary list of your annotations, _Single Enrichment_ will calculate the second list and the user must supply only the first one.

4. **Options**. Choose options about Fisher test and removing duplicates. 

  - **Fisher exact test**

    The user can choose between the three options for the Fisher exact test:

    - **Two-tailed**: detects over and under-represented terms comparing both lists
    - **Over-represented terms in list 1** (recommended in genome comparison): detects over-represented terms in list 1 of genes. The best choice when list 2 of genes is the rest of the genome.
    - **Over-represented terms in list 2**: detects over-represented terms in list 2 of genes compared to list 1 of genes.

  - **Remove duplicates**

    GO Enrichment gives the possibility of checking and removing duplicates existence in the lists of gene or protein identifiers. Four options are given:

    - **Never**: list 1 and 2 are not checked for duplicate occurrences. Use this option only if you are sure that none of the references are duplicated.
    - **Remove on each list separately**: each list is preprocessed for duplicates separately. One member of the duplicate pair is kept.
    - **Remove on each list and common ids**: firstly each list is preprocessed for duplicates separately and one member of the duplicate pair is kept. Then both list are preprocessed for duplicates together and none of the pair is kept.
    - **Remove from list 2 those appearing in list 1** (complementary list).

5. **Databases**. Select the databases which include the annotations that you are interested in.

  - **Organism**: select in a wide range of species your organism of interest.

  - **Databases** included in Babelomics: databases (**DB**) available for the organism selected can be tested simultaneously and a specific filter option is provided for each one:

    * **GO - biological process**:

      **Filter terms by number of annotated ids in DB**.

      Introduce a minimum and maximum number of annotated ids in the gene set to filter out smaller and bigger terms. 

    * **GO - molecular function**. You can define a filter with the same parameters as described above in _GO -biological process_ section.

    * **GO - cellular component**. You can define a filter with the same parameters as described above in _GO -biological process_ section.

    * **GOSlim GOA**. You can define a filter with the same parameters as described above in _GO -biological process_ section.

    * **Interpro** motifs. You can define a filter with the same parameters as described above in _GOSlim GOA_ section.

    * **Recon**: you can define a filter with the same parameters as described above in _GOSlim GOA_ section.

  * **Your annotations**. This is an useful option for users working on species that our database does not support or that want to use their own annotation.

6. **Job information**. Fill the information of this job. Give a name to the job and tell the folder where the resulting files should be saved. 

  * Select the output folder
  * Choose a job name
  * Specify a description for the job if desired.

7. **Launch job**. Press _Launch job_ button and wait until the analysis is finished. See the state of your job by clicking the _jobs_ button on the top right at the panel menu. A box will appear at the right side listing all your jobs. When the analysis is finished, it will be labelled as "Ready". Then, click on it and you will be redirected to the results page. A normal job may last approximately less than two minutes but the time may vary depending on the size of the list (number of genes/transcripts/proteins).


## Interpreting the output results

The FatiGO method (Al-Shahrour et al., 2004) was the first proposal for functional enrichment that took into account the multiple testing problem. Single Enrichment works as follows:

* Single Enrichment compares two lists of genes, usually a group of genes which are significant in a given test that are compared to the rest of the genes in the experiment, although any two groups formed in any way can be tested against each other. 
* These gene lists are transformed to two lists of annotations using the corresponding gene-annotation association table. 
* Then a Fisher's exact test for 2×2 contingency tables is used to check for significant over-representation of functional terms in one of the lists with respect to the other one.
* Multiple testing correction to account for the multiple hypothesis tested (one for each functional term) is applied. Single Enrichment uses the FDR B&H method.

The **results** page contains the following sections:

1. **Job information**. A short description of your analysis.

2. **Input data**. In this section you will find a reminder of the parameters or settings you have used to run the analysis. Also the two lists analysed can be downloaded as a text file, even when the genome or your annotations comparison have been chosen.

  **Duplicates management**
  - **Number of duplicates**: number of duplicates and percentage.
  - **Number of finally used ids**: number of finally used ids after removing duplicate identifiers.

3. **Summary**. A three-column table showing the number of genes annotated to each database in each list. This table can be downloaded as a text file.

  **Id annotations per DB**:
  - **DB**: the name of the database chosen. Only the databases with at least one gene annotated in one of the lists will be analysed by GO Enrichment.
  - **List1**: showing three elements. The number of genes in List1 annotated in the database over total number of genes remaining in List1 after the duplicates management. A percentage of genes in List1 annotated in the database. The ratio of annotations per identifier.
   - **List2/Genome/Your annotations**: the same structure than the List1 explained above but applied to the List2, Genome or Your Annotations after the duplicates management.

4. **Significant results**

  * **Number of significant terms per DB**
  
    A three-column table showing the number of significant terms encountered after the functional analysis.
    - **DB**: the name of the database analysed. Only the databases with at least one gene annotated in one of the lists are analysed by Single Enrichment.
    - **Total number of significant terms**: number of significant terms highlighted in red if the test had positive results.
    - **Network viewer**. 
        ***Cell Maps*** visualization of the network of significant GO terms.  Colored nodes represent the significant results (read and blue for each list of genes), whereas not colored ones represent nodes connected to them directly. The color intensity is associated with the p-value.
        *You can choose different options to visualize in the tool bar of the embedded application. For further information about how to use Cell Maps, visit the [Cell Maps User Manual](https://github.com/opencb/cell-maps/wiki/User-Manual).


  * **Table of significant terms per DB**

    In this section you will find, in case that a database has significant terms (depending on the p-value selected) a downloadable text file and a table both containing information about the significant terms, and a representation of the DAG in GO databases (_GO network_ section).
The table originally sorted by the adjusted p-value can be sorted up and down by clicking in the column headings. In the bottom of the table the user can move within the various pages which the table has been broken down.
      - **Term**: description and id of the term.
      - **Term size**: number of identifiers in the input data annotated to this term.
      - **Term size (in genome)**: global size of the term in the whole genome.
      - **Term annotation % per list**: percentage of identifiers in each list annotated to the term respect to the total number of identifiers. The percentage is represented as a darker color bar (red List1 and blue List2) meaning highlighting the list with higher percentage and lighter for the list with lower percentage.
      - **Annotated ids**: list identifiers annotated to this term. By clicking each of the the list of genes can be accessed through a pop-up window where each gene is connected to its accession in Ensembl.
      - **Odds ratio (log e)**: the odds ratio is a way of comparing whether the probability of a certain event is the same for two groups, the sign of it will give us the idea of which of the lists is enriched in this term. When the _log e (odds ratio)_ is positive the List1 is enriched in the term, when the _log e (odds ratio)_ is negative the enrichment is related to List2.
      - **p-value**: unadjusted p-value from the Fisher's exact test.
      - **Adjusted p-value**: adjusted p-value from the Fisher's exact test, after correcting for multiple testing, using the FDR procedure of Benjamini & Hochberg. Keep in mind to use this p-value instead of the unadjusted one as GO Enrichment is performing a great number of test simultaneously and the error rate must be corrected.
The representation of the DAG in GO databases analysis represents the GO terms coloured by the adjusted p-value of their enrichment in the lists, note that this feature will only create the DAG when up to 100 GO terms are significant.



5. **All results**. A downloadable individual text file for each database provides results for all terms, the file has the same structure than the significant results one.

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

6. **Annotation files**. A list of downloadable files containing the _identifier - functional term_ correspondence. If a gene is annotated to several labels, each of the annotations is listed in a separate line. These lists can be used as an input annotation file in the _Single Enrichment Your Annotations_ mode.

7. **Other actions** 

* **Change p-value**: the p-value used to determine when a functional term is significant or not is highlighted and can be modified to make it more astringent or liberal. The default p-value is 0.05 but the user can change it and Single Enrichment will show the significant results according to the new p-value.

## Citing

* Al-Shahrour, F., Minguez, P., Tárraga, J., Medina, I., Alloza, E., Montaner, D., & Dopazo, J. (2007). FatiGO+: a functional profiling tool for genomic data. Integration of functional annotation, regulatory motifs and interaction data with microarray experiments. Nucleic Acids Research 35 (Web Server issue): W91-96
* Al-Shahrour, F., Díaz-Uriarte, R. & Dopazo, J. (2004). FatiGO: a web tool for finding significant associations of Gene Ontology terms with groups of genes. Bioinformatics 20: 578-580

***

|Go back to the [Functional](functional) page|
| -----------:|

|Go back to the [Home](https://github.com/babelomics/babelomics/wiki) page|
| -----------:|