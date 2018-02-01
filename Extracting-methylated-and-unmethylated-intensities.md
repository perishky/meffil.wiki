```r
mu <- meffil.load.raw.data(qc.objects, just.beta=F)
mu$M[1:5,1:2] ## show methylated intensities of the first 5 CpG sites and the first two samples 
mu$U[1:5,1:2] ## show their unmethylated intensities 
```