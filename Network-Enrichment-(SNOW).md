

* [Input form](network-enrichment-(snow)#input-form)
* [Steps](network-enrichment-(snow)#steps)
* [Interpreting the output results](network-enrichment-(snow)#interpreting-the-output-results)

***

## Input form

1. **Define your analysis** The first step is to decide the type of analysis you need. The most common case is to study a group of genes of interest (one list) that you have selected for a particular reason, for instance they are the result of a differential expression analysis of a microarray experiment, they are the spots identiyied as differentiate two samples in a two-dimensional gel electrophoresis or they have an interesting pattern of expression along several samples in a trancriptomic analysis.  
[[images/snow/input/inputdata.png]]

2. **Select your input list**
[[images/snow/input/inputfile.png]]

3. **Select your method parameters**

   * Nature of your list (Proteins/Transcripts). Tell SNOW whether you submit a list of proteins or genes
   * Select interactome. Choose the interactome you want to use in the analysis. There are two possibilities: a non-curated interactome (all ppis) and a curated interactome (ppis detected by at least two methods). See SNOW help for more information about their generation. If you have your own interactomic data you can submit your own interactions in the Paste your own interactions box in tabulated or .sif (cytoscape compatible) format.
Proteins in interatctions and list in same id (when your interactions is selected). Only if you submit your own interactions, please tell us whether you submit interactomic data and your list with same identifier type.
Max number of external proteins introduced. This option (Max number of external proteins introduced) is to tell SNOW how it should generate the Minimal Connected Network (MCN). This network is generated calculating the shortest paths among all the pairs of proteins/genes in your list. Only some of the shortest path will be added to the MCN, the ones that join two elements in the list directly and the ones that join two elements by a determined number of nodes. Select this external number of nodes from 0 to 3.
[[images/snow/input/inputparameters.png]]

4. **Job information**
[[images/snow/input/jobinfo.png]]

5. **Launch job**
[[images/snow/input/launch.png]]

## Steps

Network Enrichment performs two different and complementary types of analysis to the list of proteins/genes submitted:

* Evaluates the list’s cooperative behaviour as a functional module. Network Enrichment calculates the MCN, the minimum network that connects the proteins/genes in the list using or without using an external nodes (a non-listed protein) to connect nodes in the list. The topology of this network is evaluated by comparing distributions of node parameters of this MCN against a set of random MCNs with same size range. This approach is similar to other’s tools for functional enrichment analysis such as GO Enrichment with the difference of not having pre-annotated functional modules to evaluate, instead Network Enrichment has to build it, that is the MCN.

* Evaluates the role of the list within the interactome. Network Enrichment study of the topological role of your genes within the protein interactome. It evaluates the global degree of connections, centrality and clustering by comparing the distributions of nodes of the list versus the complete distribution of these parameters among the interactome. 


## Interpreting the output results

Network Enrichment performs two different and complementary types of analysis to the list of proteins/genes submitted:

* Evaluates the list’s cooperative behaviour as a functional module. Network Enrichment calculates the MCN, the minimum network that connects the proteins/genes in the list using or without using an external nodes (a non-listed protein) to connect nodes in the list. The topology of this network is evaluated by comparing distributions of node parameters of this MCN against a set of random MCNs with same size range. The number of components will tell you whether your MCN is within the 95% confidence interval. If it is below, then your MCN is highly relevant. 


* Evaluates the role of the list within the interactome. It evaluates the global degree of connections, centrality and clustering by comparing the distributions of nodes of the list versus the complete distribution of these parameters among the interactome. The topological parameters calculated here account for different biological properties. For example, essential genes tend to code for proteins with high betweenness centrality, connection degree but low clustering coefficient, however, genes coding for protein complexes show high clustering coefficient but lower betweenness centrality. 

The resulting subnetwork is presented in a network viewer box. Different layouts are possible that implement different algorithms for distributing the network components in different ways. Furthermore, it includes different backgrounds, like different cell views over which the network can be represented.

***

|Go back to the [Functional](functional) page|
| -----------:|
