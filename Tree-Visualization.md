The code for LinTIMaT tree visualization is modified from the visualization code from scGESTALT repository (https://github.com/aaronmck/SC_GESTALT)

### Visualizing Zebrafish Lineages
Individual lineage trees for zebrafishes ZF1 and ZF3 and the consensus lineage tree for these two fishes can be visualized [here](https://jessica1338.github.io/LinTIMaT/).

* The nodes on each of these trees also hold additional information such as proportion of different cell types or mutations associated with the node. The additional information on a node can be seen by clicking on the node in the tree.  
* The source code for visualizing the json files for each tree is in [docs](https://github.com/jessica1338/LinTIMaT/tree/master/docs) folder of this repository.
* The python2 scripts for reproducing the json files for these trees from LinTIMaT output are provided in the folder [visualization](https://github.com/jessica1338/LinTIMaT/tree/master/visualization). See [here](http://htmlpreview.github.io/?https://github.com/jessica1338/LinTIMaT/blob/master/visualization/reproducing_LinTIMaT_tree_json.html) for the codes in the html output of jupyter notebook.
* By executing the command `python reproducing_LinTIMaT_tree_json.py` from the folder LinTIMaT/visualization, the same json files that are present in the `LinTIMaT/docs/tree_data` folder can be generated.

### Visualizing Lineage Trees Inferred by LinTIMaT for a Dataset
The lineage tree reconstructed by LinTIMaT for any dataset can be visualized with the provided python script after necessary modifications. Followings steps are required for visualizing: 

* Modify the [ClusterColors.txt](https://github.com/jessica1338/LinTIMaT/blob/master/data/ClusterColors.txt) in the `LinTIMaT/data` directory to change the color annotations of the cell labels (cell types) in the dataset.
* Change the data path and output file names in the visualization script for the dataset.
* Put the output json file into the `docs/tree_data` folder.
* Modify the file [master_list.json](https://github.com/jessica1338/LinTIMaT/blob/master/docs/master_list.json) in the folder `LinTIMaT/docs` to add new tree json files and specify tree height/width/barheight/startRegion/endRegion.  
* startRegion and endRegion are used to specify the range of the barcode that might be edited (e.g. maybe only base pair location 100~500 could be modified)
* It might be required to modify the file [d3.phylogram.js](https://github.com/jessica1338/LinTIMaT/blob/master/docs/d3.phylogram.js) in the folder `LinTIMaT/docs` for visualizing the mutated barcodes in the dataset. 
* Use Firefox browser to open [index.html](https://github.com/jessica1338/LinTIMaT/blob/master/docs/index.html) in `LinTIMaT/docs` for visualizing the trees locally.
