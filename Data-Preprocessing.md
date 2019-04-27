**LinTIMaT** runs on single-cell RNA-seq data where each cell has lineage recordings in terms of CRISPR-Cas9 induced mutated barcodes. The following data preprocessing steps need to be performed for running LinTIMaT. 
* If the RNA-seq data consists of raw reads, the instruction regarding how to calculate continuous expression based on RNA-seq raw reads can be found in many other studies, such as [here](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC4728800/). 
* The drop-outs in scRNA-seq data needs to be imputed in order for LinTIMaT to better handle gene expression data. LinTIMaT utilizes [DrImpute](https://github.com/ikwak2/DrImpute) for imputation of gene expression data. However, other imputation methods can be used as well.
* After imputation, continuous gene expression data should be transformed to log-space for example by log2(x+1) where x could represent the gene expression in terms of RPKM, FPKM or TPM. 
* The mutated barcode for each cell should be represented as a single string with mutation events on different sites separated by "-" character. Following mutation events are possible
     1. NONE - when no mutation is observed on this site
     2. Deletion length and position
     3. Insertion length and position  