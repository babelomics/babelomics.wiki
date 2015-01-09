
## Automatic optimal method

**Babelomics** allows us to compute automatically the normalization method which best fits our particular data. To determine the optimal method the following procedure is applied.

* If the gene length information of each of the genes is not available, TMM method is recommended.

* If the gene length information is available, the diagnostic test for differences in RNA composition from the NOISeq package (*Tarazona et al., 2011*) is applied. For data passing the test, RPKM method is recommended. For data failing the test, TMM method with gene length correction is recommended.


### References

***

* Tarazona S, Garcia-Alcalde F, Dopazo J, Ferrer A and Conesa A (2011). “Differential expression in RNA-seq: a matter of depth.” Genome research, 21(12), pp. 4436.