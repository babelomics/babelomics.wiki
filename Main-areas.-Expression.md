## Clustering
There are two classes of problems extensively addressed in the genomic data field: **supervised** and **unsupervised** problems.  We talk about **unsupervised** problems when we do not know beforehand (or it is not part of our hypothesis) the structure of classes that our data set has. 

Typical examples of unsupervised problems would be the definition of the molecular variability of a population of bacteria, or finding the groups of co-expressing genes. In none of these cases we know beforehand if we are going to find one unique group of homogeneous individuals or many groups, and we do not have an idea of how many individuals per group we are going to find (in case of discovering groups). This type of problems are known as **unsupervised or class discovery** problems.


* **[More information](Clustering)**

#### References
  * Dopazo, J. (2007) Clustering - Class discovery in the post-genomic era in Fundamentals of data mining in genomics and proteomics. Springer-Verlag, New York Eds. W. Dubitzky, M. Granzow and D.P. Berrar, (http://bioinfo.cipf.es/node/477).
  * Herrero, J., Valencia, A. and Dopazo, J. (2001) A hierarchical unsupervised growing neural network for clustering gene expression patterns. Bioinformatics, 17, 126-136.   
  * Dopazo, J. and Carazo, J.M. (1997) Phylogenetic reconstruction using an unsupervised growing neural network that adopts the topology of a phylogenetic tree. J Mol Evol, 44, 226-233 




<br>
## Class prediction
Supervised learning is the machine learning task of inferring a function from labeled training data. 
This tool builds prediction rules and allows using them for further sample classification. An example:  we have two groups of samples relates to control and lung cancer people. We want to build a predictor based on the expression (or other response variable) and  classify new samples as control or lung cancer. 

* **[More information](Class prediction)**

#### References
  * Tibshirani, R., Hastie, T., Narasimhan, B., and Chu, G., (2002). Diagnosis of multiple cancer types by shrunken centroids of gene expression. Proc Natl Acad Sci USA, 99:6567-6572.
  * Vapnik, V (1999) Statistical learning theory. John Wiley and Sons. New York.
  * Wessels LF, Reinders MJ, Hart AA, Veenman CJ, Dai H, He YD, van't Veer LJ(2005)  A protocol for building and evaluating predictors of disease state based on microarray data. Bioinformatics.21(19):3755-62.


<br>
## Differential Expression

When performing an experiment with different conditions, scientists are expecting to determine the changes occurring in the cells at the expression level of genes or transcripts. This is achieved by searching for differentially expressed genetic features, that is, features with levels of expression significantly different.

**Babelomics** allows us to perform differential expression analyses for Microarray and RNA-Seq data. 

### Arrays
**Babelomics**' set of tools for differential gene expression analysis for microarrays allows us to adress **three** different _experimental contexts_ :
 
1. **You can find genes differentially expressed in one, between two or more than two classes.** 

2. Another kind of data that you can handle with our tools are those concerned with differential **gene expression related to a continuous variable**. 

3. Other analysis that can be done is to explore **gene expression related to a survival time**.


* **[More information](Differential Expression for arrays)**

#### References
* Bolstad, B, Irizarry, R, Astrand, M, & Speed, T. (2003). A comparison of normalization methods for high density oligonucleotide array data based on variance and bias. Bioinformatics, 19(2), 185-193. doi: 10.1093/bioinformatics/19.2.185.

* Benjamini, Y, & Hochberg, Y. (1995). Controlling the False Discovery Rate: A Practical and Powerful Approach to Multiple Testing. Journal of the Royal Statistical Society. Series B (Methodological), 57(1), 289-300. doi: 10.2307/2346101.

* Benjamini, Y, & Yekutieli, D. (2001). The control of the false  discovery rate in multiple testing under dependency. The Annals of Statistics. Volume 29, Number 4, 1165-1188.

* Smyth GK. (2004). Linear Models and Empirical Bayes Methods for Assessing Differential Expression in Microarray Experiments. Statistical Applications in Genetics and Molecular Biology, 3(1). doi: 10.2202/1544-6115.1027.

* http://www.bioconductor.org/



<br>
###  RNA-Seq

The differential expression tool for RNA-Seq in **Babelomics** allows us to compare the expression of a genetic feature (gene, transcript, etc.) between two different cases. 

The pipeline uses the `limma` package (*Ritchie et al., 2015*) and includes the application of the `voom` function (*Law et al., 2014*). This function prepares the raw count data to be treated with the `limma` differential expression functions by estimating the mean-variance relationship and computing appropriate weights for each observation.


* **[More information](Differential Expression for RNA-Seq)**

#### References
* Law CW, Chen Y, Shi W, Smyth GK. voom: Precision weights unlock linear model
analysis tools for RNA-seq read counts. Genome Biol. 2014 Feb 3;15(2):R29. 

* Ritchie ME, Phipson B, Wu D, Hu Y, Law CW, Shi W, and Smyth GK. limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Research. 2015; 43 (accepted 6 January 2015).
