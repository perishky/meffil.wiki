The first step is to obtain QC objects from each dataset. We'll assume that 
each dataset is located on different compute servers so QC for each dataset
is being completed on separate servers.

QC for dataset 1 is performed as [Perform sample QC](previously described for a single dataset).
This includes creating a samplesheet and then generating QC objects, cell count estimates and QC summaries 
and reports.
Below we just show the step where QC objects are created and then saved to an RData file.
```
qc.objects1 <- meffil.qc(samplesheet1, cell.type.reference="blood gse35069 complete", verbose=TRUE)
save(qc.objects1, file="qc-objects-1.rda")
```

On another server, dataset 2 objects are generated similarly and saved to a file "qc-objects-2.rda".

The two RData files are then sent to a central compute server and loaded for normalization.
```
load("qc-objects-1.rda")
load("qc-objects-2.rda")
qc.objects <- c(qc.objects1, qc.objects2)
```

Before normalization, we estimate the correct number of 
control probe principal components to include in the 
normalization.
```
y <- meffil.plot.pc.fit(qc.objects)
ggsave(y$plot,filename="pc-fit-combined.pdf",height=6,width=6)
```

The plot in "pc-fit-combined.pdf" should help identify the number of principal components.
We assume that it was 10 and proceed with normalization.
```
norm.objects <- meffil.normalize.quantiles(qc.objects, number.pcs=10)
```

We then save the normalized objects and send them back to their
respective dataset locations (servers 1 and 2).
```
norm.objects1 <- norm.objects[names(norm.objects) %in% names(qc.objects1)]
save(norm.objects1,file="norm-objects-1.rda")
norm.objects2 <- norm.objects[names(norm.objects) %in% names(qc.objects2)]
save(norm.objects2,file="norm-objects-2.rda")
```

On server 1 where dataset 1 is located,
the dataset is normalized using the normalized QC objects. 
```
load("norm-objects-1.rda")
beta1 <- meffil.normalize.samples(norm.objects1, ...) ## fill in remaining arguments as appropriate for dataset 1
```

The same is done on server 2 for dataset 2.
```
load("norm-objects-2.rda")
beta2 <- meffil.normalize.samples(norm.objects1, ...) ## fill in remaining arguments as appropriate for dataset 2
```

*Important*:
1. The normalized methylation levels now in `beta1` and `beta2` are exactly the same as if 
datasets 1 and 2 had been located on a single server and been normalized together as a single
dataset.
2. This procedure does not need to be limited to two datasets. The same approach could be applied 
to any number.  
3. EWAS can then be performed on each dataset separately and the summary statistics meta-analyzed on a central server.  [We show that](https://www.biorxiv.org/content/early/2017/04/27/125963) this can reduce heterogeneity.  The entire procedure is visualized below for three datasets.

![normalizing-datasets-at-distinct-locations](https://github.com/perishky/meffil/blob/master/docs/normalizing-datasets-at-distinct-locations.png)