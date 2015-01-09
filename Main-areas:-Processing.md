### RNA-Seq


### Preprocessing
Once the counts data matrix has been created, and before addressing any further analysis (as gene differential expression), a normalization process may be necessary. Depending on the biases present in our data, a normalization method or other should be applied. **Babelomics** allows us to correct three different kinds of biases:

* **Library depth bias**: The number of counts of the genes is proportional to the library length. Deeper libraries give rise to genes with more counts. For samples with the same library depth it is not necessary. 

* **Gene length bias**: The number of counts of the genes is proportional to the gene length. Habitually, longer genes accumulate a greater number of transcripts.

* **RNA composition**: This bias occurs when some of the genes are hugely expressed in some samples but not so much in others. Since the total number of counts is the same for every sample, the genes equally expressed in every sample will not have a similar number of counts. 

**Babelomics**' normalization methods are: 
* **Reads-Per-Kilobase-per-Million (RPKM)**: Gene counts are divided by the gene length and by the total number of mapped reads in millions. This normalization corrects the library depth bias and the gene length bias. However, it is not recommended for differential expression. 

* **Trimmed Means of M values (TMM)**[[1]](http://www.ncbi.nlm.nih.gov/pubmed/20196867?dopt=Abstract&holding=f1000,f1000m,isrctn): A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. Although this method does not usually correct the gene length bias, the implementation of package NOISeq with this option is used to correct also this kind of bias. 

**Babelomics** also allows us to run automatically the normalization method which is best fitted for our particular data. 


* **[Detailed information](Preprocessing for RNA-Seq)**
