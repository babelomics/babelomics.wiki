## Methods

### Single enrichment analysis

The functional interpretation of genomic data is usually performed by studying the enrichment of any type of biologically relevant annotation in the genes or proteins selected by the experiment with respect to the corresponding distribution of the annotation in the background, typically the rest of genes or proteins in the genome. 

Single enrichment analysis is less sensitive than gene set analysis and it is reccommended only in situations in which the genes are selected in the experiment in a categorical way (for example, because they are present in amplified or deleted regions or they are targets of regulatory factors, etc.)
In many cases this selection of genes is performed by multiple individual, gene-wise tests. This testing strategy is quite conservative and produces, at the end, a loss of testing power in the whole procedure because a large number of false negatives are sacrificed in order to preserve a low ratio of false positives.

### GO Enrichment method

The GO Enrichment method (Al-Shahrour et al., 2004) was the first proposal for functional enrichment that took into account the multiple testing problem. GO Enrichment works as follows:

1. GO Enrichment takes two lists of genes. Ideally a group of interest and the rest of the genes in the experiment, although any two groups formed in any way, can be tested against each other.
2. These two lists are converted into two lists of functional terms using the corresponding gene or protein - term annotation table.
3. Then a Fisher's exact test for 2×2 contingency tables is used to check for significant over-representation of functional terms in one of the lists with respect to the other one.
4. Multiple testing correction to account for the multiple hypothesis tested (one for each functional term) is applied. GO Enrichment uses the FDR B&H method.

### Publications

* Al-Shahrour, F., Minguez, P., Tárraga, J., Medina, I., Alloza, E., Montaner, D., & Dopazo, J. (2007). FatiGO+: a functional profiling tool for genomic data. Integration of functional annotation, regulatory motifs and interaction data with microarray experiments. Nucleic Acids Research 35 (Web Server issue): W91-96
* Al-Shahrour, F., Minguez, P., Tárraga, J., Montaner, D., Alloza, E., Vaquerizas, J.MM., Conde, L., Blaschke, C., Vera, J. & Dopazo, J. (2006). BABELOMICS: a systems biology perspective in the functional annotation of genome-scale experiments. Nucleic Acids Research (Web Server issue) 34: W472-W476
* Al-Shahrour, F., Minguez, P., Vaquerizas, J.M., Conde, L. & Dopazo, J. (2005). BABELOMICS: a suite of web-tools for functional annotation and analysis of group of genes in high-throughput experiments. Nucleic Acids Research, 33 (Web Server issue): W460-W464
* Al-Shahrour, F., Díaz-Uriarte, R. & Dopazo, J. (2004). FatiGO: a web tool for finding significant associations of Gene Ontology terms with groups of genes. Bioinformatics 20: 578-580

## Input form

### Online examples

Here you can load small datasets from our server. You can use them to run examples and see how the tool works. Click on the links to load the data.

* Example1: **motor _vs_ apoptosis** The two lists contain genes associated to motor and apoptosis processes. With this analysis we can compare the terms enriched in each list and see that the significant terms are clearly associated to their appropiate list.

### Define your comparison

GO Enrichment offers three modes to define your comparison:

- **Id List _vs_ Id List**: computing functional enrichment analysis between two list of identifiers of interest.
- **Id List _vs_ Rest of genome**: computing functional enrichment analysis of a list of identifiers respect against the rest of the genome.
- **Id List _vs_ Rest of ids** contained in your annotations (complementary list): computing functional enrichment analysis of a list of identifiers against the complementary list of identifiers obtained from the annotation uploaded by the user in the databases section.

### Select your data

Here you can select the dataset you want to analyse by single enrichment. You should have uploaded it previously using the Upload Menu in Babelomics and tagged it with the **idlist** data type.

In case the Id List _vs_ Id List has been chosen, the two lists must be selected. When the second list is the rest of the genome or the complementary list of your annotations, GO Enrichment will calculate the second list and the user must supply only the first one.

### Options

#### Fisher exact test

The user can choose between the three options for the Fisher exact test:

- **Two-tailed**: detects over and under-represented terms comparing both lists
- **Over-represented terms in list 1** (recommended in genome comparison): detects over-represented terms in list 1 of genes. The best choice when list 2 of genes is the rest of the genome.
- **Over-represented terms in list 2**: detects over-represented terms in list 2 of genes compared to list 1 of genes.

See Methods section for details on the test.

#### Remove duplicates?

GO Enrichment gives the possibility of checking and removing duplicates existence in the lists of gene or protein identifiers. Four options are given:

- **Never**: list 1 and 2 are not checked for duplicate occurrences. Use this option only if you are sure that none of the references are duplicated.
- **Remove on each list separately**: each list is preprocessed for duplicates separately. One member of the duplicate pair is kept.
- **Remove on each list and common ids**: firstly each list is preprocessed for duplicates separately and one member of the duplicate pair is kept. Then both list are preprocessed for duplicates together and none of the pair is kept.
- **Remove from list 2 those appearing in list 1** (complementary list).

#### Databases
- **Organism**: select in a wide range of species your organism of interest.

- **Databases**: databases available for the organism selected can be tested simultaneously and a specific filter option is provided for each one:

  * **GO - biological process**:

    **GO parameters**

      _Select annotation through ontology levels_:

       - _Propagate Annotation to upper levels_: GO terms are made up with the genes directly annotated to them and also the ones annotated in children GO terms.
       - _Direct Annotation_: GO terms are made up with the genes that are directly annotated to them, without any inheritance rule applied.

     _Select GO levels analysis_: range of selected levels of the ontology.

     **Filter terms by number of annotated ids in DB**.

     Introduce a minimum and maximum number of annotated ids in the gene set to filter out smaller and bigger terms. The filter can be applied in all the genome or in the user input ids.

     **Filter terms by keywords**

     Filter the database by one or more keywords, with the possibility of and and or boolean parameters. Only GO terms with a matching description to your criteria will be tested. Add children of selected terms: the GO terms selected and its children are tested.

  * **GO - molecular function**: you can define a filter with the same parameters as described above in GO -biological process section.

  * **GO - cellular component**: you can define a filter with the same parameters as described above in GO -biological process section.

  * **GOSlim GOA**

    **Filter terms by number of annotated ids in DB**.

    Introduce a minimum and maximum number of annotated ids in the gene set to filter out smaller and bigger terms. The filter can be applied in all the genome or in the user input ids.

  * **Interpro** motifs: you can define a filter with the same parameters as described above in GOSlim GOA section.

  * **KEGG pathways**:

     **Filter terms by number of annotated ids in DB.**

       Introduce a minimum and maximum number of annotated ids in the gene set to filter out smaller and bigger terms. The filter can be applied in all the genome or in the user input ids.

     **Filter terms by keywords**

       Filter the database by one or more keywords, with the possibility of and and or boolean parameters. Only GO terms with a matching description to your criteria will be tested. Add children of selected terms: the GO terms selected and its children are tested.

  * **Reactome**: you can define a filter with the same parameters as described above in GOSlim GOA section.
  * **BioCarta** you can define a filter with the same parameters as described above in GOSlim GOA section.
  * **MicroRNA**: you can define a filter with the same parameters as described above in GOSlim GOA section.
  * **Jaspar TFBS**: you can define a filter with the same parameters as described above in GOSlim GOA section.
  * **ORegAnno**: you can define a filter with the same parameters as described above in GOSlim GOA section.
  * **Your annotations**: this is an useful option for users working on species that our database does not support or that want to use their own annotation.

#### Job

* **Job name**. Give a short name to your analysis job
* **Job description**. You can use this section to document further the characteristics of this analysis

Its aim is to help you identifying the analysis you are running and distinguishing between several analysis.
To set the name is mandatory but you can leave the description empty if you do not want to use it.

#### Run

Once all options are set you can run the job. You may get some error message if some parameters are not properly set. If you do, just check the options you have chosen.

See Output results section for details on the result data format and plots.

## Output results