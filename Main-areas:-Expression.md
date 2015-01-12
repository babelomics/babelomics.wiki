## Arrays

### Differential Expression
**Babelomics**' set of tools for differential gene expression analysis allows us to adress **three** different _experimental contexts_ :
 
1. **You can find genes differentially expressed in one, between two or more than two classes.** 

2. Another kind of data that you can handle with our tools are those concerned with differential **gene expression related to a continuous variable**. 

3. Other analysis that can be done is to explore **gene expression related to a survival time**.


* **[Detailed information](Differential Expression for arrays)**


### Clustering
There are two classes of problems extensively addressed in the genomic data field: **supervised** and **unsupervised** problems.  We talk about **unsupervised** problems when we do not know beforehand (or it is not part of our hypothesis) the structure of classes that our data set has. 

Typical examples of unsupervised problems would be the definition of the molecular variability of a population of bacteria, or finding the groups of co-expressing genes. In none of these cases we know beforehand if we are going to find one unique group of homogeneous individuals or many groups, and we do not have an idea of how many individuals per group we are going to find (in case of discovering groups). This type of problems are known as **unsupervised or class discovery** problems.


* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**



## RNA-Seq


### Differential Expression

Differential expression for RNA-Seq in **Babelomics** is only available for comparing gene expression between two different cases. The pipeline uses the `limma` package (*Ritchie et al., 2015*) and includes the application of the **voom** function (*Law et al., 2014*). This function prepares the raw count data to be treated with the limma differential expression functions by estimating the mean-variance relationship and computing appropriate weights for each observation.

**IMPORTANT:** In this pipeline the input data must be raw counts. Data should NOT be normalized.

However, **Babelomics**' pipeline allows us to include a normalization step to normalize the data when necessary. Available normalization methods are:

* **Trimmed Means of M values (TMM)** (*Robinson et al. 2010*): A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. The implementation uses the <edgeR> package (*Robinson et al., 2009*).

* **Quantiles** (*Bolstad 2001, Bolstad et al. 2003*): The method assumes that there is an underlying common distribution of intensities across all the samples, and forces the quantiles of each sample to have the same value. Therefore, all samples end up having a common distribution. 


 

* **[Detailed information](Differential Expression for RNA-Seq)**



### Clustering
* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**


### References

***

* Bolstad B, Probe Level Quantile Normalization of High Density Oligonucleotide Array Data. Unpublished manuscript. 2001. http://bmbolstad.com/stuff/qnorm.pdf

* Bolstad BM, Irizarry RA, Astrand M, Speed TP. A comparison of normalization
methods for high density oligonucleotide array data based on variance and bias.
Bioinformatics. 2003 Jan 22;19(2):185-93. PubMed PMID: 12538238.

* Law CW, Chen Y, Shi W, Smyth GK. voom: Precision weights unlock linear model
analysis tools for RNA-seq read counts. Genome Biol. 2014 Feb 3;15(2):R29. doi:
10.1186/gb-2014-15-2-r29. PubMed PMID: 24485249; PubMed Central PMCID:
PMC4053721.

* Mortazavi A, Williams BA, McCue K, Schaeffer L, Wold B. Mapping and
quantifying mammalian transcriptomes by RNA-Seq. Nat Methods. 2008
Jul;5(7):621-8. doi: 10.1038/nmeth.1226. Epub 2008 May 30. PubMed PMID: 18516045.

* Ritchie ME, Phipson B, Wu D, Hu Y, Law CW, Shi W, and Smyth GK. limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Research. 2015; 43 (accepted 6 January 2015).

* Robinson MD, McCarthy DJ, Smyth GK. edgeR: a Bioconductor package for
differential expression analysis of digital gene expression data. Bioinformatics.
2010 Jan 1;26(1):139-40. doi: 10.1093/bioinformatics/btp616. Epub 2009 Nov 11.
PubMed PMID: 19910308; PubMed Central PMCID: PMC2796818.