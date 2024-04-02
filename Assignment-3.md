## Setup
 - Launched a new docker container
 - Created new rmd with necessary sections and added an introduction to the data w/ recap of previous assignments
 - Tried to install GSEA from the broad institute website, but was only getting partial/corrupt downloads from within R. Instead hosted the zip on my github for programmatic access. 
 - Downloaded the Bader lab genesets from March 2024, with the new wikipathways OCR feature and no IEA or GO biological process.

## Running GSEA
 - GSEA kept running out of memory despite using only 1000 permutations and gene sets between 5 and 500 genes.
 - At first, I tried to allocate more memory to the container, but then realized it was an issue with the allocation of ram to Java.
 - Had to manually edit the GSEA bash script to allocate more ram for java (from 4 gigs to 8)
 - After this, GSEA ran but took about an hour 

## Creating the Enrichment Map 
 - Looked into RCy3 and installing cytoscape and EnrichmentMap within the container, but needed to install a new JVM for cytoscape and decided it wasn't worth the hassle since I can't edit the docker file. 
 - Installed EnrichmentMap and AutoAnnotate to cytoscape
 - Created network with q-value < 0.001 and edge cutoff < 0.375
 - manually annotated the network, then also used autoannotate 
 - added figure legend in illustrator
 
## Looking at the 'dark matter'
 - wrote a function to extract the significant genes that were not present in any of the significant pathways
 - reused my previous heatmap function to plot the z-scores for the expression of those genes in each of the samples 
 - Notably, a very large proportion of the significant genes (~2/3) did not appear in any of the significant pathways, nor did ~1/3 of the genes 
   appear in any of the pathways tested.
 - I'm really surprised by how much unknown biology there is here, some of the most significant genes have little to no annotated function 