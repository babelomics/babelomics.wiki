Tools for the functional interpretation of the genomic data: 

* [Single Enrichment](functional#single-enrichment)
* [Gene Set Enrichment](functional#gene-set-enrichment)
* [Network Enrichment](functional#network-enrichment)
* [Gene Set Network Enrichment](functional#gene-set-network-enrichment) 

***

Tools for the functional interpretation of the genomic data: 

* **[Single Enrichment](Single Enrichment)**. This is the conventional enrichment test where we compare two lists of genes, usually a group of genes which are significant in a given test that are compared to the rest of the genes in the experiment, although any two groups formed in any way can be tested against each other. These gene lists are transformed to two lists of annotations using the corresponding gene-annotation association table. Annotations are functional terms, such as GO terms, Interpro, etc. Then, a Fisher's exact test for 2×2 contingency tables is used to check for significant over-representation of annotations in one of the sets with respect to the other one. Multiple test correction to account for the multiple hypothesis tested (one for each annotation) is applied.

* **[Gene Set Enrichment](Gene Set Enrichment)**.

* **[Network Enrichment](https://github.com/babelomics/babelomics/wiki/network-enrichment-(snow))**

* **[Gene Set Network Enrichment](Functional Gene Set Network Enrichment)**




***


## Single Enrichment

This is the conventional enrichment test. Single Enrichment compares two lists of genes, usually a group of genes which are significant in a given test that are compared to the rest of the genes in the experiment, although any two groups formed in any way can be tested against each other. These gene lists are transformed to two lists of annotations using the corresponding gene-annotation association table. Annotations are functional terms, such as GO terms, Interpro, etc. Then, a Fisher's exact test for 2×2 contingency tables is used to check for significant over-representation of annotations in one of the sets with respect to the other one. Multiple test correction to account for the multiple hypothesis tested (one for each annotation) is applied.

* **[Input form - Steps - Output results](Single Enrichment)** 


## Gene Set Enrichment

Gene set methods are much more sensitive than single enrichment methods in detecting gene sets (defined as sets of genes with a common annotation) with a collective behaviour in a genomic experiment. This method very efficiently detects gene sets (functional annotations) that are consistently associated to high or low values in a ranked list of genes. 

Here the logistic regression, which detects asymmetrical distributions of annotations within ranked lists of genes, is used.


* **[Input form - Steps - Output results](Gene Set Enrichment)**

## Network Enrichment

The Network Enrichment tool introduces protein-protein interaction data into the functional profiling of genomic data. This tool (called SNOW) complements other Babelomics tools as Gene Enrichment Analysis (FatiGO). Its particularity is that it uses protein-protein interaction data and evaluates protein/gene modules with a structural component. Protein-Protein Interactions are a central point at almost every level of cell function. A great effort is being made to provide a high quality map of the complete set of protein-protein interactions in the cell: The Interactome. The introduction of this kind of data into functional genomics may give us important clues in the understanding of cell activity. 

Network Enrichment performs two different and complementary types of analysis to the list of proteins/genes submitted:

1. Evaluates the role of the list within the interactome. Network Enrichment study of the topological role of your genes within the protein interactome. It evaluates the global degree of connections, centrality and clustering by comparing the distributions of nodes of the list versus the complete distribution of these parameters among the interactome. The topological parameters calculated here account for different biological properties. For example, essential genes tend to code for proteins with high betweenness centrality, connection degree but low clustering coefficient, however, genes coding for protein complexes show high clustering coefficient but lower betweenness centrality. 

2. Evaluates the list’s cooperative behaviour as a functional module. Network Enrichment calculates the MCN, the minimum network that connects the proteins/genes in the list using or without using an external nodes (a non-listed protein) to connect nodes in the list. The topology of this network is evaluated by comparing distributions of node parameters of this MCN against a set of random MCNs with same size range. This approach is similar to other’s tools for functional enrichment analysis such as GO Enrichment with the difference of not having pre-annotated functional modules to evaluate, instead Network Enrichment has to build it, that is the MCN.

* **[Input form - Steps - Output results](https://github.com/babelomics/babelomics/wiki/network-enrichment-(snow))**

## Gene Set Network Enrichment

As the previous tool, this one introduces protein-protein interaction data in the functional profiling of high-throughput experiments results. The method detects gene sets (forming a protein-protein interaction subnetwork) that are consistently associated to high or low values in a ranked list of genes. 

The tool is useful in scenarios in which you have obtained a ranked list of proteins or genes ordered from some particular experiment (e.g. they are the result of a differential expression analysis, from a GWAS, etc). From this list of proteins/genes, you want to use protein-protein interaction data to find out their possible role as a protein complex, as a signalling pathway, etc. Gene Set Network Enrichment tool looks for **significant subnetworks of protein-protein interactions within a list of ranked genes/proteins** to find out their possible role as a protein complex, as a signalling pathway, etc.

The program also offers the option of defining seed genes. These seed genes are genes known to be associated with the phenotype of interest and therefore you can be interested on analysing the network relationship between you ranked list and them.


* **[Input form - Steps - Output results](Functional Gene Set Network Enrichment)**