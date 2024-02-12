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
- 47 IDs did not map to gene symbols. Upon inspection, it seems these are deprecated IDs, as they begin with `ENSGR` https://www.gencodegenes.org/pages/faq.html
- However, none of these IDs had any reads mapping to them, so I just decided to remove them entirely. 


