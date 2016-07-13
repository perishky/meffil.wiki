```r
cellcounts<-meffil.estimate.cell.counts.from.betas(norm.beta,cell.type.reference=cellcountref,verbose=T)
cellcounts<-data.frame(IID=row.names(cellcounts),cell counts)
```r