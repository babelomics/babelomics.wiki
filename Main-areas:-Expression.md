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

Differential expression for RNA-Seq in **Babelomics** is only available for comparing gene expression between two different cases. The pipeline uses the **limma** package and includes the application of the **voom** function. 

**Important:** In this pipeline the input data must be raw counts. Data should NOT be normalized.

However, the pipeline allows us to include a normalization step to normalize the data when necessary. Available normalization methods are:

* **Trimmed Means of M values (TMM)** (*Robinson et al. 2010*): A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. 

* **Quantiles** (*Bolstad 2001, Bolstad et al. 2003*): The method assumes that there is an underlying common distribution of intensities across all the samples, and forces the quantiles of each sample to have the same value. Therefore, all samples end up having a common distribution. 


 

* **[Detailed information](Differential Expression for RNA-Seq)**



### Clustering
* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**


### References

***

* Mortazavi A, Williams BA, McCue K, Schaeffer L, Wold B. Mapping and
quantifying mammalian transcriptomes by RNA-Seq. Nat Methods. 2008
Jul;5(7):621-8. doi: 10.1038/nmeth.1226. Epub 2008 May 30. PubMed PMID: 18516045.

* Bolstad B, Probe Level Quantile Normalization of High Density Oligonucleotide Array Data. Unpublished manuscript. 2001. http://bmbolstad.com/stuff/qnorm.pdf

* Bolstad BM, Irizarry RA, Astrand M, Speed TP. A comparison of normalization
methods for high density oligonucleotide array data based on variance and bias.
Bioinformatics. 2003 Jan 22;19(2):185-93. PubMed PMID: 12538238.

