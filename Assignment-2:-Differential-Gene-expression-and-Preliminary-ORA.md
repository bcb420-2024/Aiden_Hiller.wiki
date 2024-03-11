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


