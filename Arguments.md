### Compulsory Arguments
* `-i <filename>` Replace `<filename>` with the path to the input file prepared following the instructions [here](https://github.com/jessica1338/LinTIMaT/wiki/Input-File).
* `-gf <filename>` Replace `<filename>` with the path to the file that contains the list of genes sorted in descending order of their variability. Each row of this file represents a gene name. 
* `-gc <Integer>` Replace `<Integer>` with the number of top variable genes to be used for likelihood computation. We used top 2000 genes in our study.
* `-ob <filename>` Replace `<filename>` with the path to the output file for writing the reconstructed binary lineage tree in Newick format.
* `-on <filename>` Replace `<filename>` with the path to the output file for writing the reconstructed non-binary lineage tree and information for visualizing the lineage tree. This file is used for generating the JSON file required for visualizing the lineage tree.

### Optional Arguments
* `-mi <Integer>` Replace `<Integer>` with the number of iterations to use for the first stage of search. In this stage, top scoring mutation-only lineages are inferred.
* `-ci <Integer>` Replace `<Integer>` with the number of iterations to use for the final stage of search. This stage explores the tree space based on combined likelihood and infers a cell lineage tree. 
* `-pi <Integer>` Replace `<Integer>` with the number of iterations after which the best achieved likelihood is to be printed to the standard output. This should be smaller than the total number of iterations used for each stage of the search.
* `-exp <Integer>` Replace `<Integer>` with the number of iterations to use for inferring the cellular subtree for each barcode that harbors more than 2 cells. 
* `-thr <Double>` Replace `<Double>` with the value of threshold to use for mutation log-likelihood. We used 0.01 in our study.
* `-s <Integer>` Replace `<Integer>` with the value of seed for random number generation.