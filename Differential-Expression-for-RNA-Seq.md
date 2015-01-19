
**IMPORTANT:** In this pipeline the input data must be raw counts. Data should NOT be normalized.

However, **Babelomics**' pipeline allows us to include a normalization step to normalize the data when necessary. 

Available normalization methods are:

* **Trimmed Means of M values (TMM)** (*Robinson et al. 2010*): A correction factor of the depth library is computed for each gene, in order to correct the RNA composition bias. The implementation uses the `edgeR` package (*Robinson et al., 2009*).

* **Quantiles** (*Bolstad 2001, Bolstad et al. 2003*): The method assumes that there is an underlying common distribution of intensities across all the samples, and forces the quantiles of each sample to have the same value. Therefore, all samples end up having a common distribution. 
