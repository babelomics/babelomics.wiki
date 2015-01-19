Welcome to the **Babelomics** wiki!

**Babelomics** is an integrative platform for the analysis of Transcriptomics, Proteomics and Genomics data with advanced functional profiling. This new version of Babelomics integrates primary (normalization, calls, etc.) and secondary (signatures, predictors, associations, TDTs, clustering, etc.) analysis tools within an environment that allows relating genomic data and/or interpreting them by means of different functional enrichment or gene set methods. Such interpretation is made  using functional definitions (GO, KEGG, etc.), protein-protein interactions...

**Babelomics** has been extensively re-engineered and now it includes the use of web services and HMTL5 technology features, a new user interface with persistent sessions and a new extended database of gene identifiers. Babelomics is available at http://www.babelomics.org 

In this release  **Babelomics** has integrated into a unique web application  many new features and improvements:
* **Data input**: import and quality control for the most common RNA-Seq and microarray formats.
* **Normalization and base calling**: for RNA-Seq data and the most common expression, tiling and SNP microarrays (Affymetrix and Agilent).
* **Transcriptomics**: diverse analysis options that include well established as well as novel algorithms for normalization, gene selection, class prediction and clustering.
* **Genomics**:  several approaches for association, TDT.
* **Functional profiling**: functional enrichment and gene set enrichment analysis with functional terms (Gene Ontology, KEGG pathways, RECON pathways, etc.) and  protein-protein interaction analysis.
* **Integrative analysis**: Different variables can be related to each other (e.g. gene expression to genomic copy number) and the results subjected to functional analysis.
Homepage: http://babelomics.bioinfo.cipf.es

####**Some rationale about the name...**

This resource is named after the tale The Babel library, by the famous Argentinean writer [Jorge Luis Borges] (http://en.wikipedia.org/wiki/Jorge_Luis_Borges). In the tale an infinite library is described:

_"The universe (which others call the Library) is composed of an indefinite and perhaps infinite number of hexagonal galleries... There are five shelves for each of the hexagon's walls; each shelf contains thirty-five books of uniform format; each book is of four hundred and ten pages; each page, of forty lines, each line, of some eighty letters which are black in color."_ 


Such infinite library would contain any possible book, but also infinite non-sense combinations of letters. Finding the real books among the pile of meaningless texts is an excellent metaphor of the challenge that constitutes the extraction information out of the flood of data in the post-genomic era. **Babelomics** offers different procedures to manage, analyze and interpret genomic data within the proper statistical frame.


## Web usage


* **[[Upload]]**. This is the   *data entry point* to Babelomics. Also it is possible to upload data in any analysis from *Select your data* button. 

* **[[Getting started]]**. Learn in 5 minutes how to upload and analyze your data.

* **[[How to edit your dataset]]**. This form will allow you to modify uploaded data. You can, for instance, add new rows or columns to your numerical matrices.

* **[[Data types]]**. See all data types that Babelomics deals with; either as input data or as a result output.




## Main working areas

* **[Processing](wiki/Main areas: Processing)**. You can find in this menu all tools for data preprocessing (transformations, missing value imputation, merging replicates...), microarray and RNA-seq *normalization*. From here you can edit variables for your uploaded data.

* **[Expression](wiki/Main areas: Expression)**. Under this section you will find the tools for *gene expression* analysis including *differential gene expression* (RNA-Seq and microarrays data), *predictors* and *class discovery*.  

* **[Genomics](wiki/Genomics doc)**. Tools to analyze SNP data from GWAS (Genome-Wide Association Studies) and TDTs.  Also there is an approach to evaluate rare variants in Association Studies.

* **[Cancer](wiki/Main areas: Cancer)**.  Two different approaches to exploit the feature that mutations in cancer genes.  

* **[Functional](wiki/Main areas: Functional)**.  Different options for the functional interpretation of the genomic data previously analyzed in the above sections. 


## Tutorial
In the **[tutorial](wiki/Tutorial)** you will learn how to use Babelomics. Tutorial covers main functionalities such as:
* User interface functionality.
* Creating an account.
* WEB forms: methods, inputs, outputs.
* Worked examples and exercises.

The general pipeline of **Babelomics** can be easily visualized in this graphic:

[[images/babelomics_pipeline.png|height=500px]]



## Frequently asked questions

You can browse the most typical questions **[FAQ](wiki/FAQ)**. 



## Technical information

* **[Requirements](wiki/Requirements)**.  What do you need for using Babelomics 5.0? 

* **[Software and databases used](wiki/Software and databases used)**. Here you will find information about the software and databases that have been used for building Babelomics.

* Web services: _Work in progress_

* Command Line Interface (CLI): _Work in progress_

* Developers: History of the Babelomics 5   **[Software Development Kit](wiki/SDK)**.

 



## Contact
To report an error or suggestion, please contact us at: babelomics@cipf.es

## Citation

[**Babelomics: an integrative platform for the analysis of transcriptomics, proteomics and genomic data with advanced functional profiling.** 
_Medina I, Carbonell J, Pulido L, Madeira S, Goetz S, Conesa A, Tárraga J, Pascual-Montano A, Nogales-Cadenas R, Santoyo J, García-García F, Marbà M, Montaner D and Dopazo J._ Nucl. Acids Res. (2010) 38 (suppl 2): W210-W213. doi: 10.1093/nar/gkq388](http://nar.oxfordjournals.org/content/38/suppl_2/W210.abstract?keytype=ref&ijkey=olqAJ07CghJfUdA)