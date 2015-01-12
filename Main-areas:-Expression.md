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

* **TMM:** 
* **Quantiles:** 

* **[Detailed information](Differential Expression for RNA-Seq)**



### Clustering
* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**