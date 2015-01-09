
## Automatic optimal method

**Babelomics** allows us to compute automatically the normalization method which best fits our particular data. To determine the optimal method the following procedure is applied.

* If the gene length information of each of the genes is not available, TMM method is recommended.

* If the gene length information is available, the diagnostic test for differences in RNA composition from the NOISeq package is applied. For data passing the test, RPKM method is recommended. For data failing the test, TMM method with gene length correction is recommended.