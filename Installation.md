Install the `meffil` R package for the first time. 

In R (version 4.0 or above):

```r
install.packages("BiocManager")
BiocManager::install("SmartSVA")
BiocManager::install("illuminaio")
BiocManager::install("limma")
BiocManager::install("DNAcopy")
BiocManager::install("preprocessCore")
```
In R (version 3.5 or above):

```r
wget https://cran.r-project.org/src/contrib/Archive/fastICA/fastICA_1.2-2.tar.gz
R CMD INSTALL fastICA_1.2-2.tar.gz
install.packages("BiocManager")
BiocManager::install("SmartSVA")
BiocManager::install("illuminaio")
BiocManager::install("limma")
BiocManager::install("DNAcopy")
BiocManager::install("preprocessCore")
```

In earlier versions of R:
```r
source("http://bioconductor.org/biocLite.R")
biocLite("SmartSVA")
biocLite("illuminaio")
biocLite("limma")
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

If the `install_github` command above fails
and you noticed a message like this:
```
Error: (converted from warning)
```
then you can try the following (option 2):
```
install.packages("remotes")
Sys.setenv(R_REMOTES_NO_ERRORS_FROM_WARNINGS="true")
remotes::install_github("perishky/meffil")
```

If that doesn't resolve the problem,
then you can try the following from the command line (option 3):
```
wget https://github.com/perishky/meffil/releases/download/v1.1.1/meffil.tar.gz
R CMD INSTALL meffil.tar.gz
```

Installation on a **Mac** may fail due to problems installing the 
[Cairo R package](https://cran.r-project.org/web/packages/Cairo/index.html).  
The [Cairo R package](https://cran.r-project.org/web/packages/Cairo/index.html)
requires that the [Cairo Graphics Library](https://www.cairographics.org/download/)
and [XQuartz](https://www.xquartz.org/) are installed. 
After these have been installed, the Cairo R package can be installed in R:
```
install.packages("Cairo")
```
