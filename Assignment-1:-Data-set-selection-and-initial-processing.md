Dataset selected: [GSE249240](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE249240)\
 	Hepatitis D infection induces IFN-β-mediated NK cell activation and TRAIL-dependent cytotoxicity

## Selection Rationale
I am broadly interested in viroids and hepatitis-D (the only known viroid-like element known to infect humans). More generally, I wanted to find a study that tested differential gene expression of exogenous circular RNAs (like HepD) against endogenous ones, known to originate from intronic sequences, to see if it provided any clues for understanding how the immune system is able to differentiate the two. Unfortunately, there was only one study with this setup that I could find, and it only had two replicates between the control and experimental conditions. 

Instead, I landed on HepD, for which there are only a few studies available in GEO. I just decided to select the most recent one, which suggests on the basis of gene expression that HepD immune response is mediated by RIG-I, a nucleic acid sensor. Interestingly, RIG-I was previously only known to recognize the 5' ends of phosphate or m7G-capped mRNA. Here we're dealing with circularized RNA, so it's unclear how RIG-I recognition could be occurring.

## Loading Data into R

- Tried to load the data using GEOQuery, but it looks like the soft file is formatted incorrectly. Attempting to load the GSE file didn't load in any of the counts data, which also occurred for the individual GSM records. Downloading the data manually and saving it to the working directory, then loading in with GEOQuery that way didn't solve the problem either. 
- Instead, I decided to write code for downloading the tar file directly from within R, then unzipping the raw counts datasets into their own directory. 
- datasets were not stored as TSV files, instead in the format outputted by featureCounts program. Each replicate has multiple .sX files, which appear to be tab-separated read mappings to ensembl features. 
- wrote a function (processFeatureCounts()) to extract the count matrix from the split files for each replicate 

## Mapping to HUGO symbols
- Did some research on how to map ensembl feature IDs to HUGO symbols, came across this thread: https://support.bioconductor.org/p/87454/ 
- Following their advice, using AnnotationDBI and the EnsDb.Hsapiens.v75 mapping as the authors mapped reads to GRCh37 
- featureAnnotation output had version numbers, which were not present in EnsDB so Ensembl IDs weren't recognized initially, remove version numbers
- 40 IDs did not map to gene symbols. Upon inspection, it seems these are deprecated IDs, as they begin with `ENSGR` https://www.gencodegenes.org/pages/faq.html
- However, none of these IDs had any reads mapping to them, so I just decided to remove them entirely. 
- Some of the gene symbols were not mapped to unique Ensembl IDs. For this analysis, I decided to retain the non-unique ones by giving them unique identifiers. I did this on the assumption that it could be the case different splice isoforms of the same gene were diferentially regulated across conditions, and if this turned out to be the case I could retrieve the initial ensembl ID and work out the isoform. 

## Exploratory analysis
- In order to investigate batch effects, I decided to perform a PCA to see how much variability was due to treatment versus technical artifacts. 
- The PCA revealed 6 of the samples, which were across different groups, were clustered similarly, while the others were quite different.
- I wondered if this might be due to differences in library size, or different sequencing times.
- I consulted the original paper and in their methods section they don't state any concerns over batch effects or whether the samples were sequenced at different times.
- I attempted to use limma's removeBatchEffect() function, but it didn't seem to change the result much.

- I encountered 3 genes that were outliers for high read counts (MALAT1, ACTB, and RN7SK). I wasn't surprised to see Actin and MALAT1 here, but I'm not sure if RN7SK is a common outlier. An intial google search didn't have many results, but this warrants further research.
- The authors made no mention of removing outliers for their analysis

## Normalization
- To test whether the outliers would have a pronounced effect on the data, I normalized both in their presence and absence.
- The outlier genes were not differentially expressed across conditions, and did not seem to bias the normalization.
- I constructed a volcano plot for differentially expressed genes, and quickly compared with the original author's plot. Many of the same genes appear upregulated, but there are some key differences which will warrant further exploration in the next assignment.
- Constructing a PCA post-normalization revealed the normalization had little effect on the samples clustered together prior to normalization.
- I believe this suggests there is some variability present here that is not due to the condition being tested. If there are particularly strong batch effects, I don't think any form of batch correction will be able to fix the data. My hypothesis at the moment is since this is a co-culture experiment, some of the replicates might have HepG2 cells in addition to the NK cells which are biasing the results. Although, the authors claim they filtered for exclusively the NK cells. 
- There are probably gene markers for hepatocytes not present in NK cells which I could use to test this. In the next assignment, I will explore this further by looking at differences in gene expression patterns between the group clustered together and the rest of the samples.

## Update Re: NCBI-generated RNA-seq count data beta version
- Attempted to download NCBI-computed gene expression counts for my dataset, but it appears they aren't available.
- I'm guessing it may have failed due to the unusual formatting of the author's uploaded data.  

