Install the `meffil` R package for the first time. In R (version 3.5 or above):

```r
install.packages("BiocManager")
BiocManager::install("SmartSVA")
BiocManager::install("SmartSVA")
BiocManager::install("sva")
BiocManager::install("illuminaio")
BiocManager::install("limma")
BiocManager::install("IlluminaHumanMethylation450kmanifest")
BiocManager::install("IlluminaHumanMethylation450kanno.ilmn12.hg19")
BiocManager::install("CopyNumber450kData")
BiocManager::install("DNAcopy")
```
In earlier versions of R:
```r
source("http://bioconductor.org/biocLite.R")
biocLite("SmartSVA")
biocLite("sva")
biocLite("illuminaio")
biocLite("limma")
biocLite("IlluminaHumanMethylation450kmanifest")
biocLite("IlluminaHumanMethylation450kanno.ilmn12.hg19")
biocLite("CopyNumber450kData")
biocLite("DNAcopy")
```

In all versions of R, complete the installation as follows:
```r
install.packages("markdown")
install.packages("knitr")
install.packages("devtools")
library(devtools)
install_github("perishky/meffil")
```

If the `install_github` command above fails, 
then you can try the following from the command line (option 2):
```
wget https://github.com/perishky/meffil/releases/download/v1.0.0/meffil.tar.gz
R CMD INSTALL meffil.tar.gz
```