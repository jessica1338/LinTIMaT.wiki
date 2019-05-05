### Compulsory Arguments
* `-i <filename>` Replace `<filename>` with the path to the input data file for an individual prepared following the instructions [here](https://github.com/jessica1338/LinTIMaT/wiki/Input-File).
* `-gi <filename>` Replace `<filename>` with the path to the file that contains the list of genes for the corresponding individual sorted in descending order of their variability. Each row of this file represents a gene name. 
* `-gf <filename>` Replace `<filename>` with the path to the file that contains the final list of genes sorted in descending order of their variability to be used for reconstructing the consensus lineage. Each row of this file represents a gene name. 
* `-t <filename>` Replace `<filename>` with the path to the file that contains the individual binary lineage in newick format.
* `-o <filename>` Replace `<filename>` with the path to the output file. 
* `-outDir <dir>` Replace `<dir>` with the path to the directory where the output files will be written.

### Optional Arguments
* `-iter <Integer>` Replace `<Integer>` with the number of iterations to use for the first stage of search. This is the iterative stage where, the cluster matching is first improved and then the tree is improved.
* `-iterT <Integer>` Replace `<Integer>` with the number of iterations to use for improving the consensus tree topology for a fixed cluster matching.
* `-iterCut <Integer>` Replace `<Integer>` with the number of iterations to use for the second stage of search. This is the stochastic stage, where a random matchings are proposed and accepted if the objective function is minimized.
* `-thr <Double>` Replace `<Double>` with the value of threshold to use for mutation log-likelihood. We used 0.01 in our study.
* `-s <Integer>` Replace `<Integer>` with the value of seed for random number generation.
* `-r <Integer>` Replace `<Integer>` with the number of restarts to use.