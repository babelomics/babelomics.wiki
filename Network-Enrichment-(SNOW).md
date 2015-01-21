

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
