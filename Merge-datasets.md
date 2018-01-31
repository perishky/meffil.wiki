Assuming that you've got QC objects from each dataset you could normalize them together like this:
```
qc.objects_1 <- meffil.qc(...)
qc.objects_2 <- meffil.qc(...)
```
Then:
```
norm.objects <- meffil.normalize.quantiles(c(qc.objects_1,qc.objects_2), number.pcs=pc)
norm.beta <- meffil.normalize.samples(norm.objects)
```