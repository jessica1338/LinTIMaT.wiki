The input file for LinTIMaT has the following formatting requirements:  
* __Header Row__   
	First 3 columns are "Cells", "ClusterIdent", "HMID" and the remaining columns are gene names.  
* __Data Rows__   
	* __1st column__: Cell ID, <String>, represents the ID for the cell. (should be unique)  
	* __2nd column__: Cell label, <Integer>, represents  the label of the cell (e.g cell type if known). In most cases, we don't have any prior knowledge of the cell type. In this case, use 0 instead. Any other name can be used to label the cell. This information is not used in reconstructing the lineage tree. For the datasets used in the paper, the cells were labeled by cell type inferred from a global clustering. We used the cell type labels for marking the cells when visualizing the lineage tree.  
	* __3rd column__: Cell Mutated barcode, <String>, mutation events on different sites separated by "-" character.  
	* __All other columns__: Gene expression values, <Double>.    
    
Note that each entry of the data is separated by "\t" character.  
Example processed input file can be downloaded [here](https://drive.google.com/file/d/1DI4N7eG7Rn4hopVYGV6iILHilvz8LbQA/view?usp=sharing)
