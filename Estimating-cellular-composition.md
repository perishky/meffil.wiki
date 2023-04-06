The `meffil.qc` function processes your `idat` files and returns a qc.object for each sample. You need to specify which cell type reference you need. You can find cell type references with the `meffil.list.cell.type.references()` function. Currently there are whole blood, cord blood, saliva and brain references implemented:

* **Whole blood**
  * `"blood gse35069"` Cell type reference from [Reinius et al. (PLoS One, 2012)](https://www.ncbi.nlm.nih.gov/pubmed/22848472)(GEO: [GSE35069](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE35069)).
  * `"blood gse35069 complete"` Same as `"blood gse35069"` above but replaces granulocytes with eosinophils and neutrophils.
  * `"blood gse35069 chen"` Same as `"blood gse35069"` above but restricted to CpG sites in Table E2 of
[Chen et al. (J Allergy Clin Immunol. 2017)](https://www.ncbi.nlm.nih.gov/pubmed/28069425).
  * `"blood idoloptimized"` Recreates cell type reference from bioconductor package [FlowSorted.Blood.EPIC](https://doi.org/doi:10.18129/B9.bioc.FlowSorted.Blood.EPIC) but restricted to the `IDOLOptimizedCpGs450klegacy` CpG sites.
  * `"blood idoloptimized epic"` Recreates cell type reference from bioconductor package [FlowSorted.Blood.EPIC](https://doi.org/doi:10.18129/B9.bioc.FlowSorted.Blood.EPIC).
  * `"blood gse167998"` recreates cell type reference from [Salas et al. (Nature Comms 2022)](https://doi.org/10.1038/s41467-021-27864-7).

* **Cord blood**
  * `"andrews and bakulski cord blood"` Recreates cell type reference from bioconductor package [FlowSorted.CordBlood.450k](https://doi.org/doi:10.18129/B9.bioc.FlowSorted.CordBlood.450k).
  * `"combined cord blood"` Recreates cell type reference from bioconductor package [FlowSorted.CordBloodCombined.450k](https://doi.org/doi:10.18129/B9.bioc.FlowSorted.CordBloodCombined.450k).
  * `"cord blood gse68456"` Cell type reference from [de Goede et al. (Clin Epigenetics, 2015)](https://www.ncbi.nlm.nih.gov/pubmed/26366232)(GEO: [GSE68456](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE68456)).
  * `"gervin and lyle cord blood"` Cell type reference from [Gervin et al. (Clin Epigenetics, 2019)](https://www.ncbi.nlm.nih.gov/pubmed/31455416)(GEO: [GSE127824](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE127824)).

* **Brain**
  * `"guintivano dlpfc"` Recreates cell type reference from bioconductor package [FlowSorted.DLPFC.450k](https://doi.org/doi:10.18129/B9.bioc.FlowSorted.DLPFC.450k). Differentiates between neurons and other cell types.

* **Saliva**
  * `"saliva gse48472"` Cell type reference for saliva that combines a buccal cell reference (GEO: [GSE48472](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE48472)) with a blood cell reference (GEO: [GSE35069](https://www.ncbi.nlm.nih.gov/geo/query/acc.cgi?acc=GSE35069)).

Cellular composition predictions are done using the [Houseman et al.](http://www.ncbi.nlm.nih.gov/pubmed/22568884). meffil and minfi are all using the houseman algorithm for estimating cellular composition. In meffil we do something slightly different by normalizing each sample individually to the cell type reference dataset rather than normalizing all samples in a dataset to the cell type reference in order to avoid having cellular composition estimates depend on the other samples being included in the normalization.

```r
meffil.list.cell.type.references()
qc.objects <- meffil.qc(samplesheet, cell.type.reference="blood gse35069 complete", verbose=TRUE)
save(qc.objects,file="qc.objects.Robj")
```
### Extraction of cellular composition from qc.objects
```r
cc<-t(sapply(qc.objects, function(obj) obj$cell.counts$counts))
cc<-data.frame(IID=row.names(cc),cc)
write.table(cc,"cellcounts.txt",sep="\t",row.names=F,col.names=T,quote=F)
```

### Estimate cellular composition from normalised betas if you don't have idat files

```r
cellcounts<-meffil.estimate.cell.counts.from.betas(norm.beta,cell.type.reference=cellcountref,verbose=T)
cellcounts<-data.frame(IID=row.names(cellcounts),cellcounts)
```