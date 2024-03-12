## Introduction 
 - Reviewed my assignment 1 submission to refresh myself on what I was working on.
 - Wrote a short paragraph introducing the data and recapping work from the previous assignment.

## Significance Testing

 - In the previous assignment, I already plotted some volcano plots since DESeq automatically does significance testing and read normalization in one step
 - To test my knowledge and see how results might differ between manually computing significance and DESeq's computation, I decided to additionally do a simple t-test on the median-of-ratios normalized counts. 
 - I'm not confident enough in my stats knowledge or the innerworkings of DESeq to know if there's some fundamental incompatibility between this normalization method and t-tests (though I don't see why there would be), but when I did this there were no significant genes after FDR correction. 
 - Since I previously found that 6 of their replicates (3 control and 3 experimental) clustered together on a PCA, I also decided to test whether this cluster had significantly different expression values. I also just used a t-test with a 0.05 threshold and Benjamini-Hochberg correction, but this time identified 1249 significant genes. 
 - Plotted volcano plots and z-score heatmaps for both the given experimental groupings and the 'batch' groupings. 
 - Looked at the differentially expressed genes for the batch grouping using g:profiler, which returned significant functional annotations relating to cell cycle, mitosis, DNA synthesis, S phase, etc... (though, I think I should redo this and split on upregulated vs depleted genes 10-3-24) 

## Overrepresentation Analysis

 - I decided to use g:profiler for performing ORA since I'm already familiar with how to use it. 
 - The authors of the original paper tested their results against KEGG pathways, so I'll see if I can replicate that. I'm also going to look at reactome since it seems like they have fairly robust immune response pathways. 
 - Running both the 'batch' groupings and experimental groupings using g:profiler, and plotting how results change if the up and downregulated genes are included together vs. separately. 
 - NK cells in the 'batch' condition are upregulated for genes involved in cellular proliferation. Could be the case that the other replicates had NK cells that didn't actually respond to the virus. 

## Miscellaneous Notes
 - C1ORF173 or ERICH3 is the most significant gene for the experimental grouping differential expression, but it has no known function in lymphocytes, although it is expressed there according to GTEx. Unclear if the authors found this as well, they only highlighted a few known genes. The only data they provide are the raw counts, nothing else in supplementary.
 - Would be worth it to test whether the results change much if I only include the replicates that I think responded to virus. 



