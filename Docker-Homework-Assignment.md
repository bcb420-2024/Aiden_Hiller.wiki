# Docker Homework Assignment

Time estimate: 1 hour \
Time taken: 30 mins

## Log

- Cloned my BCB420 github repository to my local machine
- created a new Dockerfile using the bcb420-base-image:winter2024-arm64 version as a base image
- added `RUN R -e "BiocManager::install(c('DESeq2', 'pheatmap'))"` to install the DESeq2 and pheatmap packages from bioconductor. 
- Built the image with `docker build -t custom-image .`
- Launched a container using `docker run -it -e PASSWORD=bioc -p 8787:8787 -v ~/MEGA/MEGAsync/Year4/BCB420/Aiden_Hiller:/home/rstudio/data custom-image` 
- created a new .rmd file that makes a 5x10 matrix of random integers sampled from a normal distribution with mean 10 and sd 3. 
- assigned 5 columns to 'cond' group and 5 to 'ctrl' group. defined rows as genes1-5
- wrote a simple function to calculate log2 fold-change of the treatment columns against the control columns. 
- ensured the .rmd file saved properly to the assigned volume.
- stopped the container
- committed the two new files (Dockerfile and dockerTesting.rmd) and pushed to remote
