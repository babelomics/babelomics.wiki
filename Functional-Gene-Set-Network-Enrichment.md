

* [Input form](functional-gene-set-network-enrichment#input-form)
* [Steps](functional-gene-set-network-enrichment#steps)
* [Interpreting the output results](functional-gene-set-network-enrichment#interpreting-the-output-results)
* [How to cite the tool](functional-gene-set-network-enrichment#how-to-cite)


***

## Input data

The input for the Gene Set Network Enrichment Analysis (also known as NetworkMiner) is a list of genes, transcripts or proteins ordered according to a phenotypic parameter (as well as for Gene Set Enrichment Analysis or FatiScan). The file must contain one column with the id of your gene and a second column (which is optional) with a numeric value that the tool will use to order the genes. 

    Example:

    Gene1    0.01
    Gene2    0.04
    Gene3    0.09
    Gene4    0.2

Optionally, a list of seed molecules may be incorporated. This list of seed genes may represent genes that are of interest because they have already been associated to the disease you are studying. Then, you want to know how well the genes at the top of your ranked genes can be connected to the genes (seed list) that are already implicated in the disease. 

If you have a non-ranked list of genes or proteins, because you have already preselected those that are of interest (for example, because they are differentially expressed in case/control studies, mutated in a disease, etc), we recommend you to use [Network Enrichment Analysis](functional#network-enrichment) 


## Steps


1. **Select your input list**. Browse your own ranked list. The ranked list must be a plain text file and should contain with two columns. The first column must contain your genes, transcripts or proteins. The second column (which is optional), can contain a numeric value. If a second column file is provided, then you can tell Network Miner how to rank your list. If not, the default order will be considered. **Optional**: If you have decided to include a seed list of genes in your analysis, then browse it. The seed list must be a plain text file with one column. This column must contain your genes, transcripts or proteins.
[[images/networkminer/input/inputfile.png]]

2. **Select your method parameters**
[[images/networkminer/input/inputparameters.png]]
   * _Nature of your list_. Tell the program whether you submit a list of proteins, transcripts or genes. This is important since a gene can code more than one proteins, and the topology of the interactome can be slightly different. 
   * _Select your specie_. Choose the organism that you are studying.
   * _Select interactome_. Choose the interactome you want to use. There are two possibilities: a non-curated interactome (all ppis) or only ppis detected by at least two methods (curated). See SNOW paper for more information about their generation. 
   * _Sort ranked list_ (ascending or descending): If you have provided a ranked list with a second column (numerical), tell the tool how you want to order your ids according the values in the second column.
   * _Allow one external intermediate in the subnetwork_ (yes or not). This option is to indicate how the Minimal Connected Network (MCN) should be generated in the test 2. The MCN is generated calculating the shortest paths among all the pairs of proteins/genes in your list. Only some of the shortest path will be added to the MCN, the ones that join two elements in the list directly (select ´no´) or the ones that join two elements by an external node (select ´yes´). External nodes are genes that are not in your list, but are direct intermediates between them.

3. **Job information** Give a name to the job and tell the folder where the resulting files should be saved.
[[images/snow/input/jobinfo.png]]

4. **Launch job** Press launch button and wait until the analysis is finished. See the state of your job by clicking the jobs button on the top right at the panel menu. A box will appear at the right side listing all your jobs. When the analysis is finished, it will be labelled as "Ready". Then, click on it and you will be redirected to the results page. A normal job may last approximately less than two minutes but the time may vary depending on the size of the list.
[[images/snow/input/launch.png]]


## Interpreting the output results

The selection procedure is the same than describe above, but keeping always the seed molecules within the list i.e. the ranked list of n molecules is subdivided into a sequence of additives partitions that always contains the seed list.

Remember that **Network Enrichment tool** performs two different and complementary types of analysis to the list of proteins/genes submitted. This is an important point to interpret the results page. Each analysis is aimed to answer different questions about the role of the proteins form your list in the interactome. See the scheme below.

[[images/snow/snow_scheme.jpg]]


* *Test 1*: Evaluates the **role of the list within the interactome**. Network Enrichment study of the topological role of your genes within the protein interactome. It evaluates the global degree of connections, centrality and clustering by comparing the distributions of nodes of the list versus the complete distribution of these parameters among the interactome. 

* *Test 2*: Evaluates the **list’s cooperative behaviour as a functional module**. Network Enrichment calculates the the minimum network that connects the proteins/genes (MCN, Minimum connected network) in the list. You can allow to introduce or not an external intermediate node (not present in your list) that connects the nodes in your list. The topology of this MCN is evaluated by comparing distributions of node topological parameters of this MCN against a set of MCNs build with lists of random proteins (as large as your list). This approach is similar to other’s tools for functional enrichment analysis such as GO Enrichment with the difference of not having pre-annotated functional modules to evaluate, instead Network Enrichment has to build it, that is the MCN.

The results page contains the following sections:

* **Job information and input parameters** used. A short description of your analysis. 
[[images/snow/output/info.png]]

* **Results from test 1:** *Role of list within interactome of reference*. Evaluates the role of the list within the interactome. It evaluates the global degree of connections, centrality and clustering by comparing the distributions of nodes of the list versus the complete distribution of these parameters among the interactome. The topological parameters calculated here account for different biological properties. For example, essential genes tend to code for proteins with high betweenness centrality, connection degree but low clustering coefficient, however, genes coding for protein complexes show high clustering coefficient but lower betweenness centrality.
`In the example seen in the image, all the parameters (betweenness centrality, connection degree but low clustering coefficient) are significantly greater when comparing your proteins to the rest of the interactomne, which tells you that your proteins display a greater centrality, connectivity and clustering than the rest of proteins. This gives you a clue that the proteins in your list can be part of protein complexes that are centrally located in the whole network of protein-protein interactions, and are likely to carry essential functions.`
[[images/snow/output/test1.png]]


* **Results from test 2:**  *Minimal Connected Network topological evaluation*. Evaluates the list’s cooperative behaviour as a functional module. Network Enrichment calculates the MCN, the minimum network that connects the proteins/genes in the list using or without using an external nodes (a non-listed protein) to connect nodes in the list. The topology of this network is evaluated by comparing distributions of node parameters of this MCN against a set of random MCNs with same size range. The number of components will tell you whether your MCN is within the 95% confidence interval. If it is below, then your MCN is highly relevant. NOTE that for the same input list, the results may differ slightly (but not significantly) due to that the random MCNs that are used in the comparison are computed on-the-fly and will change from one analysis to another.
`In the example seen in the image, the number of components is 11, whereas the minimum number of components expected by chance (generating MCN with list of random genes, with the same size as your input list) would be 18. 11 is significantly smaller that 18, indicating that your genes tend to interact between them generating connected subnetworks and, therefore, are indicative of being involved in a common biological process.`
[[images/snow/output/test2.png]]


* **Network viewer:** The resulting MCN (from test 2) is presented in a network viewer box. Note that the nodes from your list are rounded and coloured in grey, whereas the external nodes added as intermediate are squares with white color.
[[images/snow/output/viewer.png]]
By using the network toolbar, you can select nodes or edges and change its visual properties such as the color, size, shape, etc. For a detailed information on how to use the network viewer, you can have a look at the [network viewer toolbar](https://github.com/opencb/cell-maps/wiki/User-Manual#tool-bar) documentation. The network viewer is a module of [CellMaps](http://cellmaps.babelomics.org/), a web platform for visualising biological networks developed in our lab. Then, if you aim to integrate the subnetwork obtained in this analysis with additional data from a more sophisticated and complex study, you can download the subnetwork (result_subnetwork1.sif file), the protein attributes (result_mcn_interactors_list1.txt) and move to [CellMaps](http://cellmaps.babelomics.org/) to continue your analysis. 

* **Interactors information** Finally you will see a table with information regarding your genes/transcripts/proteins in the MCN (test 2). The topological values account for the subnetwork represented in the network viewer (that is, the MCN). In the 'list' column you have the information telling you which protein is from your list or is an external intermediate.
[[images/snow/output/inter_box.png]]

## How to cite

* Discovering the hidden sub-network component in a ranked list of genes or proteins derived from genomic experiments. García-Alonso L, Alonso R, Vidal E, Amadoz A, de María A, Minguez P, Medina I, Dopazo J. Nucleic Acids Res. 2012 Nov 1;40(20):e158 [Pubmed](http://www.ncbi.nlm.nih.gov/pubmed/22844098) [Cite](http://nar.oxfordjournals.org/content/40/20/e158.long)


***

|Go back to the [Functional](functional) page|
| -----------:|

|Go back to the [Home](https://github.com/babelomics/babelomics/wiki) page|
| -----------:|