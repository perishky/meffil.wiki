###Estimating cell counts from idat files
The `meffil.qc` function processes your `idat` files and returns a qc.object for each sample. You need to specify which cell type reference you need. You can find cell type references with the `meffil.list.cell.type.references()` function. Currently there are whole blood and cord blood references implemented. Cell count predictions are done using the [Houseman et al.](http://www.ncbi.nlm.nih.gov/pubmed/22568884). meffil and minfi are all using the houseman algorithm for estimating cell counts. In meffil we do something slightly different by normalizing each sample individually to the cell type reference dataset rather than normalizing all samples in a dataset to the cell type reference in order to avoid having cell count estimates depend on the other samples being included in the normalization.

```r
meffil.list.cell.type.references()
qc.objects <- meffil.qc(samplesheet, cell.type.reference="blood gse35069 complete", verbose=TRUE)
save(qc.objects,file="qc.objects.Robj")
```
###Extraction of cell counts form qc.objects
   ```r
   cc<-t(sapply(qc.objects, function(obj) obj$cell.counts$counts))
   cc<-data.frame(IID=row.names(cc),cc)
   write.table(cc,"cellcounts.txt",sep="\t",row.names=F,col.names=T,quote=F)
   ```
###Estimate cell counts from normalised betas if you don't have idat files

```r
cellcounts<-meffil.estimate.cell.counts.from.betas(norm.beta,cell.type.reference=cellcountref,verbose=T)
cellcounts<-data.frame(IID=row.names(cellcounts),cell counts)
```