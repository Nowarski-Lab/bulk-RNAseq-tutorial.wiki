Adapted from this source: http://combine-australia.github.io/2016-05-11-RNAseq/.

This is all done for my setup, which is Windows 10, R version 3.6.3

1. After installing R, RStudio, install the following R packages:
     1. Install bioconda: https://www.bioconductor.org/install/
     2. Install the following: **limma**, **edgeR**, **gplots**, **org.Mm.eg.db**, **EDASeq**, **RColorBrewer**, **GO.db**, **BiasedUrn**, **DESeq2**, **Glimma**, **Rsubread** using
     
`BiocManager::install(c('limma','edgeR','gplots','org.Mm.eg.db','EDASeq','RColorBrewer','GO.db','BiasedUrn','DESeq2','Glimma','Rsubread'))`

