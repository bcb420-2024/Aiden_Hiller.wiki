## Prerequisites
 - Navigated to [g:Profiler](https://biit.cs.ut.ee/gprofiler/gost) and set up a query with [these genes](https://github.com/bcb420-2020/Student_Wiki/blob/master/genelist.txt). 
 - Under Data Sources: selected GO biological process, Reactome, and Wikipathways.
 - Under advanced options: changed significance threshold > benjamini-hochberg. 

(Accessed March 7th, 2024)

## Assignment

1. _What is the top term returned in each data source?_
 - GO: immune system process (p_adj = 6.376e-148)
 - Reactome: immune system (p_adj = 1.139e-77)
 - Wikipathways: TYROBP causal network in microglia (p_adj = 2.479e-21)

2 & 3. _How many genes are in each of the above genesets returned?_ & _How many genes from our query are found in the above genesets?_
 - GO: immune system process has 2776 genes, 287 of which were in our query
 - Reactome: immune system has 2052 genes, 218 of which were in our query
 - Wikipathways: TYROBP causal network in microglia has 60 genes, 27 of which were in our query. 

4. _Change g:profiler settings so that you limit the size of the returned genesets. Make sure the returned genesets are between 5 and 200 genes in size. Did that change the results?_ \
 Yes, limiting the term size has a profound effect on the results. This is especially the case for the GO and Reactome data, where many of the top    hits corresponding to broad terms such as 'immune system' or 'immune system process' are no longer included and now we have more specific pathways/processes such as 'antigen processing and presentation' (GO, p_adj = 8.639e-40) and 'immunoregulatory interactions between a lymphoid and non-lymphoid cell' (Reactome, p_adj = 9.825e-28). The results for Wikipathways don't change as much since many of the significant terms were already smaller in size. 

5. _Which of the 4 ovarian cancer expression subtypes do you think this list represents?_ \
This is likely the immunoreactive ovarian cancer subtype, considering the vast majority of significant terms are immune system-related. TCGA also classifies the immunoreactive subtype on the basis of _CXCL11_, _CXCL10_, and _CXCL3_ upregulation (2 of which are in our query set). By contrast, we don't have any terms associated with transcription factor or cell proliferation genes (proliferative subtype), nor were MUC16/MUC1 or HOX-related pathways significant (differentiated and mesenchymal subtypes, respectively). 

source:  
Bell, D. et al. Integrated genomic analyses of ovarian carcinoma. Nature 474, 609–615 (2011).
https://www.nature.com/articles/nature10166

6. _The top gene returned for this comparison is TFEC (ensembl gene id:ENSG00000105967). Is it found annotated in any of the pathways returned by g:profiler for our query? What terms is it associated with it g:profiler?_ \
In the term size-filtered results, TFEC is not associated with any of the significant terms. However, if we allow very large terms, TFEC is associated with several GO processes. These include: 'response to stimulus' (p_adj = 3.669e-68), 'response to stress' (p_adj = 6.965e-53), 'cellular response to stimulus' (p_adj = 1.545e-38), 'positive regulation of biological process' (p_adj = 2.086e-33). 


