
**IMPORTANT:** In this pipeline the input data must be raw counts. Data should NOT be normalized.

However, **Babelomics**' pipeline allows us to include a normalization step to normalize the data when necessary. 

Available normalization methods are:

* **Trimmed Means of M values (TMM)** (*Robinson et al. 2010*): A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. The implementation uses the `edgeR` package (*Robinson et al., 2009*).

* **Quantiles** (*Bolstad 2001, Bolstad et al. 2003*): The method assumes that there is an underlying common distribution of intensities across all the samples, and forces the quantiles of each sample to have the same value. Therefore, all samples end up having a common distribution. 


## References


* Bolstad B, Probe Level Quantile Normalization of High Density Oligonucleotide Array Data. Unpublished manuscript. 2001. http://bmbolstad.com/stuff/qnorm.pdf

* Bolstad BM, Irizarry RA, Astrand M, Speed TP. A comparison of normalization
methods for high density oligonucleotide array data based on variance and bias.
Bioinformatics. 2003 Jan 22;19(2):185-93. PubMed PMID: 12538238.

* Robinson MD, McCarthy DJ, Smyth GK. edgeR: a Bioconductor package for
differential expression analysis of digital gene expression data. Bioinformatics.
2010 Jan 1;26(1):139-40. doi: 10.1093/bioinformatics/btp616. Epub 2009 Nov 11.
PubMed PMID: 19910308; PubMed Central PMCID: PMC2796818.