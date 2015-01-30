Although whole-genome association studies using tagSNPs are a powerful approach for detecting common variants, they are underpowered for detecting associations with rare variants. 


Some methods used for analysis of common variants are applicable to sequence data but their performance might not be optimal. In this study, it is shown that the collapsing method, which involves collapsing genotypes across variants and applying a univariate test, is powerful for analyzing rare variants, whereas multivariate analysis is robust against inclusion of noncausal variants. Both methods are superior to analyzing each variant individually with univariate tests.

In order to unify the advantages of both collapsing and multiple-marker tests, we have implemented in Babelomics a Combined Multivariate and Collapsing. 