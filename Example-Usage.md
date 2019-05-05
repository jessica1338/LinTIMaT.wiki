### Example of running LinTIMaT on zebrafish data
The raw datasets produced by scGESTALT for Zebrafish brain can be obtained from the GEO database [GSE105010](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE105010). The processed input files for two zebrafishes (ZF1 and ZF3) can be downloaded [here](https://drive.google.com/file/d/1DI4N7eG7Rn4hopVYGV6iILHilvz8LbQA/view?usp=sharing).

Here we show an example of how to run LinTIMaT for reconstructing lineage tree for an individual zebrafish (ZF3). After downloading and unzipping the processed input files, the data file for ZF3, `ZF3_F6_DrImpute.txt` needs to be copied to the folder `data/`. The file that contains the sorted order of the variable genes, `ZF3_F6_topGeneRankList.txt` is also provided in the `data/` folder. To reconstruct the lineage for ZF3, LinTIMaT can be executed as follows

```
java -jar LinTIMaT.jar \
-i data/ZF3_F6_DrImpute.txt \
-gf data/ZF3_F6_topGeneRankList.txt \
-gc 2000 \
-ob ZF3_bin_tree.newick \
-on ZF3_nonbinary_tree_viz.txt \
-mi 140000 -ci 120000 \
-thr 0.002 -s 99885
```  