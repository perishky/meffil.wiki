

###Extraction of cell counts form qc.objects
   ```r
   cc<-t(sapply(qc.objects, function(obj) obj$cell.counts$counts))
   cc<-data.frame(IID=row.names(cc),cc)
   write.table(cc,"cellcounts.txt",sep="\t",row.names=F,col.names=T,quote=F)
   ```
###Estimate cell counts from normalised betas

```r
cellcounts<-meffil.estimate.cell.counts.from.betas(norm.beta,cell.type.reference=cellcountref,verbose=T)
cellcounts<-data.frame(IID=row.names(cellcounts),cell counts)
```