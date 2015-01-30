Although whole-genome association studies using tagSNPs are a powerful approach for detecting common variants, they are underpowered for detecting associations with rare variants. 


Some methods used for analysis of common variants are applicable to sequence data but their performance might not be optimal. In this study, it is shown that the collapsing method, which involves collapsing genotypes across variants and applying a univariate test, is powerful for analyzing rare variants, whereas multivariate analysis is robust against inclusion of noncausal variants. Both methods are superior to analyzing each variant individually with univariate tests.

In order to unify the advantages of both collapsing and multiple-marker tests, we have implemented in Babelomics a **Combined Multivariate and Collapsing (CMC)** method using [AssotesteR R packagehttp](//cran.r-project.org/web/packages/AssotesteR/AssotesteR.pdf). 

The **CMC** method is a pooling approach proposed by Li and Leal (2008) that uses allele frequencies
to determine the partition of the variants into groups. After the rare variants are selected, they are
collapsed into an indicator variable, and then a multivariate test such as Hotelling’s T2 test is applied
to the collection formed by the common variants and the collapsed super-variant.


### References

* Li B, Leal SM. Methods for Detecting Associations with Rare Variants for Common Diseases: Application to Analysis of Sequence Data. American Journal of Human Genetics 2008;83(3):311-321. doi:10.1016/j.ajhg.2008.06.024.

* http://cran.r-project.org/web/packages/AssotesteR/AssotesteR.pdf


