## Arrays

### Differential Expression
**Babelomics**' set of tools for differential gene expression analysis can be found in the **Differential expression** button of the **Tools** drop down menu. There are **three** different _experimental contexts_ that you can explore using **Babelomics**:
 
1. **You can find genes differentially expressed in a class, between two or more classes.** 
   *Detecting expression patterns more differentiated between several two-colors arrays of the same class (**one-class**). 
   *It is possible with to study differential gene expression between **two conditions**. For example, when comparing _tumor_ and _healthy_ cells you can find which genes are over-expressed or under-expressed in the tumor compared to the healthy cells. 
   *Also, it is possible indeed, to analyze differential expression among **more than two conditions**. For instance, if you are _studding three different types of tumor cells_, you can find the genes that have expression patterns more differentiated among them.

2. Another kind of data that you can handle with our tools are those concerned with differential **gene expression related to a continuous variable**. For example, if you treat some cells with different doses of a drug and you also measure their gene expression levels, you can find genes which expression increases or decreases with the level of treatment.

3. Other analysis that can be done is to explore **gene expression related to a survival time**. You can study for example which genes are more directly related to the death of your cells by analyzing the relationships between the expression of the genes and the survival time of the cells.

4. Finally, you can also analyze **time or dosage series**. The module finds genes with a changing pattern along time or increasing dose concentrations, and with different profile evolutions between different series (i.e. treatments, strains, tissues, etc).

There are many different statistical approaches to the aforementioned scenarios. [[Babelomics]] implements some classical methodologies as well as some of the newer algorithms that are known to have enhanced performance in dealing with gene expression data.

Estimates for statistics and p-values  are used to order genes in terms of their pattern of differential expression. When it is desirable, [[adjustedpvalues|p-values adjusted for multiple testing]] are provided. 

All your data are supposed to have been **pre-processed and normalized** before analyzing them with the [[differential_expression|differential gene expression]] module in [[Babelomics]]. For some microarray platforms you can do this using [[Babelomics]]' [[microarray_normalization|normalizing]] and [[Preprocessing|pre-processing]] tools, but for some other you will need to use external software and then introduce the preprocessed data in [[Babelomics]].

In general, missing_data are not allowed in your data. See the [[Babelomics]]' [[Preprocessing]] tool to deal with missing data and other data handling options.

* **[Detailed information](Differential Expression for arrays)**


### Clustering
There are two classes of problems extensively addressed in the genomic data field: **supervised** and **unsupervised** problems.  We talk about **unsupervised** problems when we do not know beforehand (or it is not part of our hypothesis) the structure of classes that our data set has. 

Typical examples of unsupervised problems would be the definition of the molecular variability of a population of bacteria, or finding the groups of co-expressing genes. In none of these cases we know beforehand if we are going to find one unique group of homogeneous individuals or many groups, and we do not have an idea of how many individuals per group we are going to find (in case of discovering groups). This type of problems are known as **unsupervised or class discovery** problems.


* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**



## RNA-Seq

### Preprocessing
* **[Detailed information](Preprocessing for RNA-Seq)**


### Differential Expression
* **[Detailed information](Differential Expression for RNA-Seq)**



### Clustering
* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**