Welcome to meffil! 

> Min JL, Hemani G, Davey Smith G, Relton C, Suderman M.
> [Meffil: efficient normalization and analysis of very large DNA methylation datasets](https://www.ncbi.nlm.nih.gov/pubmed/29931280).
> Bioinformatics. 2018 Jun 21.

This wiki will guide you through processing and analyzing 450k and 850k (EPIC) methylation arrays.

**Please make sure you have installed version 1.1.0 or higher.** You can check the version like this:

```
packageVersion("meffil")
``` 

Meffil has been optimised for speed and memory, and instructions on how to do this can be found here:

1. [Installation](Installation)
2. [Sample QC](Sample-QC)
3. [Functional normalization](Functional-normalization)
4. [Functional normalizing separate datasets](Functional-normalizing-separate-datasets)
5. [Extracting structural variants](Extracting-structural-variants)
6. [Estimating cellular composition](Estimating-cellular-composition)
7. [Removing chrX and chrY probes](Removing-chrX-and-chrY-probes)
8. [Running EWAS](Running-EWAS)
9. [Extracting CpG annotations](Extracting-CpG-annotations)
10. [Extracting CpG annotations](Extracting-SNP-annotations)
11. [Extracting detection p-values](Extracting-detection-p-values)
12. [Extracting methylated and unmethylated intensities](Extracting-methylated-and-unmethylated-intensities)
13. [Generate normalization report from normalised betas](Generate-normalization-report-from-normalised-betas)
14. [Full pipeline for analysing massive datasets](Full-pipeline-for-analysing-massive-datasets)
15. [Common problems](Common-problems)
16. [Citation](Citation)

In addition, the [tests](https://github.com/perishky/meffil/tree/master/tests) directory has several complete analysis examples applied to publicly available datasets.

1. [Normalization of a small GEO dataset (GSE86831)](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/GSE86831.html)
2. [Normalization of a slightly larger GEO dataset (GSE55491) and calculation of cell count estimates](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/450k-demo.html)
3. [Normalization of an Illumina EPIC dataset and identification of CpG sites in popular DNA methylation age models that are missing from the EPIC microarray](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/epic-demo.html)
4. [Normalization of Illumina 450K and EPIC microarrays together](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/450k-and-epic.html) 
5. [Normalization of Illumina EPIC v2 dataset](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/epic2-demo.html)
6. [Normalization and EWAS of a cord blood dataset and comparison of cord cell type references](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/cord.html)
7. [Saving normalized data to disk to minimize memory requirements and performing a basic EWAS without loading the full dataset into memory](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/gds.html)
8. [Comprehensive comparison to minfi outputs](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/minfi.html)
9. [Adjusting for random effects in functional normalization](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/random.html) 
10. [QC, normalization and EWAS without loading the full dataset into memory](http://htmlpreview.github.io/?https://github.com/perishky/meffil/blob/master/tests/html/gds.html) 