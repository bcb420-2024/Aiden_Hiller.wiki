## Setup
 - Read through the GSEA tutorial [here](https://risserlin.github.io/CBW_pathways_workshop_R_notebooks/run-gsea-from-within-r.html)
 - Installed GSEA 4.3.3. linux [jar](https://www.gsea-msigdb.org/gsea/downloads.jsp) to my docker container. 
 - Downloaded the Bader Lab HGNC symbols geneset with GO biological processes, no IEA
 - Tried to run GSEA using the following command:
```{r}
command <- paste("",gseaJar,  
                   "GSEAPreRanked -gmx", destfile, 
                   "-rnk" ,file.path(workDir, rnkFile), 
                   "-collapse false -nperm 1000 -scoring_scheme weighted", 
                   "-rpt_label ", analysis,
                   "  -plot_top_x 20 -rnd_seed 12345  -set_max 200",  
                   " -set_min 15 -zip_report false ",
                   " -out" ,outputDir, 
                   " > gsea_output.txt",sep=" ")


system(command)
```
 - got a bunch of java errors: `java.lang.RuntimeException: There were errors: ERROR(S) #:25`
 - tried to use the em_base_image [here](https://hub.docker.com/r/risserlin/em_base_image) that comes with GSEA 4.3.2 pre-installed. Gave me the same errors
 - Figuring there's something wrong with the container java installation and didn't want to bother with that. 
 - Tried running the non-command line version of GSEA locally, gave me the same errors when I loaded the gmt file.
 - Realized I was misreading the assignment instructions and needed the march **2021** gmt not the march 2024 one. Everything worked once I fixed that.

## Results

Parameters: maximum geneset size of 200, minimum geneset size of 15, gene set permutation

1. Explain the reasons for using each of the above parameters.

Exclusion of large genesets: With GSEA, we compute an enrichment score for each gene set that is obtained by walking down the list of ranked genes and increment the score if the gene belongs to that set, decreasing it otherwise. Therefore, the enrichment score is a sum determined by gene's membership in a given group that's then used to calculate significance. In the case we have a very large gene set, that set could be highly significant purely by virtue of having many member genes. If we're studying a particular case of two cancer subtypes (but originating from the same cell type) we wouldn't necessarily expect there to be a huge number of genes differentially expressed. These genesets are not particularly useful for formulating specific hypotheses either since they tend to be very general/vague. 

Exclusion of small genesets (<15 genes): Likewise, if gene sets are too small, they are liable to having inflated negative enrichment scores with GSEA. This is for the same reason as above: if we evaluate the significance based on a walk down the ranked list for a very small gene set there will be very few genes matching that set and thus the enrichment score will become highly negative. 

Using permutations provides us with a way to estimate a false discovery rate. Re-running the analysis will give us similar, but not exactly the same, results by shuffling the phenotype labels. This ensures we don't select any genes that appear significant in only one, or a few, runs. 

2. \
a) What is the top gene set returned for the Mesenchymal sub type? \
Given that mesenchymal genes have positive scores the top gene set is: `HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION%MSIGDB_C2%HALLMARK_EPITHELIAL_MESENCHYMAL_TRANSITION` 
![image](https://github.com/bcb420-2024/Aiden_Hiller/assets/101067335/910a294b-8d25-4480-a032-a38e73aa6904)
 - pval = 0
 - FDR q-val = 0
 - ES = 0.8635254
 - NES = 2.5444539 \
The leading edge has 82 genes. The top gene is *FBN1*: a structural component for microfibrils acting as structural support for connective tissue.

b) What is the top gene set returned for the immunoreactive sub type? \
`HALLMARK_INTERFERON_ALPHA_RESPONSE%MSIGDB_C2%HALLMARK_INTERFERON_ALPHA_RESPONSE`
![image](https://github.com/bcb420-2024/Aiden_Hiller/assets/101067335/a9a54d86-6588-42ec-9b35-f630120bccba)
 - pval = 0
 - FDR = 0
 - ES = -0.85694104
 - NES = -2.8643172 \
The leading edge has 57 genes. The top gene is *GBP4*, which is an interferon-induced GTPase. 


