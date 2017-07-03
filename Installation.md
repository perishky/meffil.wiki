### Installation

Install the `meffil` R package for the first time. On the command line:

```r
source("http://bioconductor.org/biocLite.R")
biocLite("illuminaio")
biocLite("limma")
biocLite("IlluminaHumanMethylation450kmanifest")
biocLite("IlluminaHumanMethylation450kanno.ilmn12.hg19")
biocLite("CopyNumber450kData")
biocLite("DNAcopy")
install.packages("markdown")
install.packages("knitr")
install.packages("devtools")
library(devtools)
install_github("perishky/meffil")
```

####If it doesn't work you can try the following from the command line (option 2):
```
wget https://github.com/perishky/meffil/archive/v0.1.0.tar.gz
mv v0.1.0 v0.1.0.tar.gz
R CMD INSTALL v0.1.0.tar.gz
```