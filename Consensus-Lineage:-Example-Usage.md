Here we show an example of how to run LinTIMaT for reconstructing a consensus lineage. In this example, we reconstruct the consensus lineage for two zebrafishes (ZF1 and ZF3) as shown in the manuscript. Assuming all the required input files to be present in the `data/` folder, LinTIMaT can be executed as follows for reconstructing a consensus lineage. 

```
java -cp LinTIMaT.jar scLineageTracing.consensus.SearchConsensus \
-i data/ZF1_F3_DrImpute.txt \
-i data/ZF3_F6_DrImpute.txt \
-gi data/ZF1_F3_topGeneRankList.txt \
-gi data/ZF3_F6_topGeneRankList.txt \
-gf data/topGeneRankList.txt \
-t data/ZF1_F3_bin_tree.newick \
-t data/ZF3_F6_bin_tree.newick \
-o ZF1_ZF3_cons_lineage.txt \
-iterT 100 -iter 200 -iterCut 80000 \
-r 0 -outDir data/ \
```

The input data files, lineage files and gene list files for the individuals should be in the same order. `ZF1_F3_bin_tree.newick` and `ZF3_F6_bin_tree.newick` are the binary lineages for ZF1 and ZF3 respectively.