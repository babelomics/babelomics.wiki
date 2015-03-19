Available Data for Examples

- [sample_data/apocrine_tumours/apocrine_tumours_rma.txt](sample_data/apocrine_tumours/apocrine_tumours_rma.txt)
- [sample_data/apocrine_tumours/apocrine_tumours_sampleinfo.txt](sample_data/apocrine_tumours/apocrine_tumours_sampleinfo.txt)
- [sample_data/apocrine_tumours/apocrine_tumours.zip](sample_data/apocrine_tumours/apocrine_tumours.zip)

------------------------------

- [sample_data/clustering/fibro.txt](sample_data/clustering/fibro.txt)
- [sample_data/clustering/random_array.txt](sample_data/clustering/random_array.txt)
- [sample_data/clustering/zebrafish_embryo.txt](sample_data/clustering/zebrafish_embryo.txt)

------------------------------

- [sample_data/enrichment_analysis/diauxic.txt](sample_data/enrichment_analysis/diauxic.txt)
- [sample_data/enrichment_analysis/fatigo_apoptosis.txt](sample_data/enrichment_analysis/fatigo_apoptosis.txt)
- [sample_data/enrichment_analysis/fatigo_chr19.txt](sample_data/enrichment_analysis/fatigo_chr19.txt)
- [sample_data/enrichment_analysis/fatigo_example.1.txt](sample_data/enrichment_analysis/fatigo_example.1.txt)
- [sample_data/enrichment_analysis/fatigo_example.2.txt](sample_data/enrichment_analysis/fatigo_example.2.txt)
- [sample_data/enrichment_analysis/init_genes_cluster1.txt](sample_data/enrichment_analysis/init_genes_cluster1.txt)
- [sample_data/enrichment_analysis/init_genes_cluster2.txt](sample_data/enrichment_analysis/init_genes_cluster2.txt)
- [sample_data/enrichment_analysis/sporulation_all_but_clu42.txt](sample_data/enrichment_analysis/sporulation_all_but_clu42.txt)
- [sample_data/enrichment_analysis/sporulation_clu42.txt](sample_data/enrichment_analysis/sporulation_clu42.txt)

------------------------------

- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_rma.txt](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_rma.txt)
- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_sampleinfo.txt](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer_sampleinfo.txt)
- [sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer.zip](sample_data/hypopharyngeal_cancer/hypopharyngeal_cancer.zip)

------------------------------

- [sample_data/hypoxia/development_agilent_quantiles.txt](sample_data/hypoxia/development_agilent_quantiles.txt)
- [sample_data/hypoxia/development_design.xls](sample_data/hypoxia/development_design.xls)
- [sample_data/hypoxia/hypoxia_sampleinfo.txt](sample_data/hypoxia/hypoxia_sampleinfo.txt)
- [sample_data/hypoxia/hypoxia.zip](sample_data/hypoxia/hypoxia.zip)

------------------------------

- [sample_data/mononuclear_cells/mononuc_cells_sampleinfo.txt](sample_data/mononuclear_cells/mononuc_cells_sampleinfo.txt)
- [sample_data/mononuclear_cells/mononuc_cells.zip](sample_data/mononuclear_cells/mononuc_cells.zip)
- [sample_data/mononuclear_cells/mononuclear_cells_normexp_printtiploess_quantiles.txt](sample_data/mononuclear_cells/mononuclear_cells_normexp_printtiploess_quantiles.txt)
- [sample_data/mononuclear_cells/mononuclear_cells_sampleinfo.txt](sample_data/mononuclear_cells/mononuclear_cells_sampleinfo.txt)
- [sample_data/mononuclear_cells/mononuclearcells_sampleinfo.txt](sample_data/mononuclear_cells/mononuclearcells_sampleinfo.txt)
- [sample_data/mononuclear_cells/mononuclear_cells.zip](sample_data/mononuclear_cells/mononuclear_cells.zip)

------------------------------

- [sample_data/pulmonary_sarcoidosis/rma_sarcoidosis.txt](sample_data/pulmonary_sarcoidosis/rma_sarcoidosis.txt)
- [sample_data/pulmonary_sarcoidosis/sarcoidosis_gse16538_sampleinfo.txt](sample_data/pulmonary_sarcoidosis/sarcoidosis_gse16538_sampleinfo.txt)
- [sample_data/pulmonary_sarcoidosis/sarcoidosis_rma.summary.txt](sample_data/pulmonary_sarcoidosis/sarcoidosis_rma.summary.txt)

------------------------------

- [sample_data/rheumatoid_arthritis/arthritis_rma.txt](sample_data/rheumatoid_arthritis/arthritis_rma.txt)
- [sample_data/rheumatoid_arthritis/rheumatoid_arthritis_rma.txt](sample_data/rheumatoid_arthritis/rheumatoid_arthritis_rma.txt)
- [sample_data/rheumatoid_arthritis/rheumatoid_arthritis_sampleinfo.txt](sample_data/rheumatoid_arthritis/rheumatoid_arthritis_sampleinfo.txt)
- [sample_data/rheumatoid_arthritis/rheumatoid_arthritis.zip](sample_data/rheumatoid_arthritis/rheumatoid_arthritis.zip)

------------------------------

- [sample_data/trained_sedentary/trained_sedentary_rma.txt](sample_data/trained_sedentary/trained_sedentary_rma.txt)
- [sample_data/trained_sedentary/trained_sedentary_sampleinfo.txt](sample_data/trained_sedentary/trained_sedentary_sampleinfo.txt)
- [sample_data/trained_sedentary/trained_sedentary.zip](sample_data/trained_sedentary/trained_sedentary.zip)


  - Here you can find the corresponding **[file](https://raw.githubusercontent.com/wiki/babelomics/babelomics/sample_data/enrichment_analysis/fatigo_example.1.txt)**, for this worked example, containing a list of genes of Saccharomyces cerevisiae. Save this file to your desktop or local directory and upload it to Babelomics as an idlist type of data.
  - Create a new project (e.g. workedExample1) and start a new Enrichment Analysis job in the Functional analysis >> Single enrichment analysis section of the tools.
  - Choose the Id List vs. Rest of genome option.
  - Choose as List1 the data you already upload.
  - In the Options section choose Over-represented terms in List1 as we want to compare the functions of our list of genes against de rest of the genome. As we already know our list of genes we are sure that contains no duplicates but is better to make it sure or apply a duplicate management option.
  - Choose the organism database Saccharomyces cerevisiae 
  - Database section check the GO - biological process
  - Give a name to the new job (e.g. example1_Enrichment_Analysis)
  - Maintain the rest of the parameters as default
  - Submit the job (press the _launch_ button)  