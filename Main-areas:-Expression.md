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

### Preprocessing
Once the counts data matrix has been created, and before addressing any further analysis (as gene differential expression), a normalization process may be necessary. Depending on the biases present in our data, a normalization method or other should be applied. **Babelomics** allows us to correct three different kinds of biases:

* **Library depth bias**: The number of counts of the genes is proportional to the library length. Deeper libraries give rise to genes with more counts. For samples with the same library depth it is not necessary. 

* **Gene length bias**: The number of counts of the genes is proportional to the gene length. Habitually, longer genes accumulate a greater number of transcripts.

* **RNA composition**: This bias occurs when some of the genes are hugely expressed in some samples but not so much in others. Since the total number of counts is the same for every sample, the genes equally expressed in every sample will not have a similar number of counts. 

**Babelomics**' normalization methods are: 
* **Reads-Per-Kilobase-per-Million (RPKM)**: Gene counts are divided by the gene length and by the total number of mapped reads in millions. This normalization corrects the library depth bias and the gene length bias. However, it is not recommended for differential expression. 

* **Trimmed Means of M values (TMM)**: A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. Although this method does not usually correct the gene length bias, the implementation of package NOISeq with this option is used to correct also this kind of bias. 

**Babelomics** also allows us to run automatically the normalization method which is best fitted for our particular data. 


* **[Detailed information](Preprocessing for RNA-Seq)**


### Differential Expression


* **[Detailed information](Differential Expression for RNA-Seq)**



### Clustering
* **[Detailed information](Clustering)**


### Predictors
* **[Detailed information](Predictors)**