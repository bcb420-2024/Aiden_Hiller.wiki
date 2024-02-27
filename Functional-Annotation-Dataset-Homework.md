## Comparative Toxicogenomics Database (CTD)

1. **What sort of data is it? What sort of information does it offer us?** \
The CTD is a manually-curated, publicly available, knowledgebase providing information on interactions between chemicals (primarily focused on environmental toxins), human and animal model genes, and disease. CTD classifies five types of interaction:
 - Chemical:Disease
 - Chemical:Gene
 - Gene:Disease
 - Chemical:Phenotype (GO Annotation)
 - Gene:Phenotype (GO Annotation) \
Notably, the authors distinguish between a disease and a phenotype, where a phenotype is a more specific association with a GO term as opposed to the clinical presentation of a disease. The database seeks to integrate these annotations to support testable hypotheses for associating chemical perturbations, genes, and disease. Most relevant to our use, one can conduct a 'gene-first' search for chemicals interacting with a gene of interest, pathway enrichment of those genes, chemicals with similar gene expression signatures, and associated diseases. 

2. **When and where was it published? Was it published?** \
The CTD was originally published in 2004, but the latest publication was in 2023 in Nucleic Acids Research, [PMID: 36169237](https://pubmed.ncbi.nlm.nih.gov/36169237/). 

3. **Is this annotation set updated regularly or is it a static source?** \
It's updated monthly (last update February 1st) and an accompanying publication is published every other year. 

4. **Where can I find this data?** \
The data are available from the [CTD website](https://ctdbase.org/) and can be downloaded locally. The authors also provide a batch query feature to download a relevant subset of the data. 

5. **How is the data formatted and released? Does it exist in some sort of standard file format?** \
The data can be downloaded in CSV, TSV, or XML format. 

6. **What identifiers are associated with these annotations?** \
Genes can be queried using HGNC identifiers, but the database also stores many synonymous gene symbols including NCBI gene symbols, and the official HGNC full name. 
Chemicals are stored by their common names, IUPAC names, and MeSH IDs. 