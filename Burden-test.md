Although whole-genome association studies using SNPs are a powerful approach for detecting common variants, they are underpowered for detecting associations with rare variants. 


Some methods used for analysis of common variants are applicable to sequence data but their performance might not be optimal. Collapsing methods, which involves collapsing genotypes across variants and applying a univariate test, are powerful for analyzing rare variants, whereas multivariate analyses are robust against inclusion of noncausal variants. Both methods are superior to analyzing each variant individually with univariate tests.

For association testing with rare variants, it is customary to aggregate information across several variant sites within a gene to enrich association signals and to reduce the penalty of multiple testing. The simplest approach is the **burden test**, which creates a burden score for each subject (by taking a weighted linear combination of the mutation counts within a gene or indicating whether there is any mutation within a gene)



In order to unify the advantages of both collapsing and multiple-marker tests, we have implemented in Babelomics a **Combined Multivariate and Collapsing (CMC)** method using [AssotesteR  package](//cran.r-project.org/web/packages/AssotesteR/AssotesteR.pdf). 

The **CMC** method is a pooling approach proposed by Li and Leal (2008) that uses allele frequencies
to determine the partition of the variants into groups. After the rare variants are selected, they are
collapsed into an indicator variable, and then a multivariate test such as Hotelling’s T2 test is applied
to the collection formed by the common variants and the collapsed super-variant.


### References

* [Li B, Leal SM. Methods for Detecting Associations with Rare Variants for Common Diseases: Application to Analysis of Sequence Data. American Journal of Human Genetics 2008;83(3):311-321. doi:10.1016/j.ajhg.2008.06.024] (http://www.ncbi.nlm.nih.gov/pmc/articles/PMC2842185/pdf/main.pdf).

* [Tang Z-Z, Lin D-Y. MASS: meta-analysis of score statistics for sequencing studies. Bioinformatics 2013;29(14):1803-1805. doi:10.1093/bioinformatics/btt280](http://www.ncbi.nlm.nih.gov/pmc/articles/PMC3702254/pdf/btt280.pdf).

* http://cran.r-project.org/web/packages/AssotesteR/AssotesteR.pdf


