First you have to install R and R studio. Follow the instructions here to install R (language) and RStudio (IDE):
https://courses.edx.org/courses/UTAustinX/UT.7.01x/3T2014/56c5437b88fa43cf828bff5371c6a924/

Then run the following to install the BiocManager to install packages for R:

`if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install()
`
