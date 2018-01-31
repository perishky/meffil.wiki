Assuming that you've got QC objects from each dataset you could normalize them together like this:
```
qc.objects_1 <- meffil.qc(...)
qc.objects_2 <- meffil.qc(...)
```
Then:
```
y <- meffil.plot.pc.fit(c(qc.objects_1,qc.objects_2))
ggsave(y$plot,filename="pc.fit.combined.pdf",height=6,width=6)
#check pc.fit.combined.pdf to determine number of pcs.

pc <- 10 

norm.objects <- meffil.normalize.quantiles(c(qc.objects_1,qc.objects_2), number.pcs=pc)
save(norm.objects,file=paste("norm.obj.pc",pc,".Robj",sep=""))

# first dataset
norm.objects_1 <- norm.objects[names(norm.objects) %in% names(qc.objects_1)]
save(norm.objects_1, file="norm.objects_1.RData")

norm.beta_1 <- meffil.normalize.samples(norm.objects_1, cpglist.remove=qc.summary_1$bad.cpgs$name)
save(norm.beta_1,file="../data/ProcessedData_1st_2nd_batch/norm.beta_1.RData")

# second dataset
norm.objects_2=norm.objects[names(norm.objects) %in% names(qc.objects_2)]
save(norm.objects_2, file="norm.objects_2.RData")

norm.beta_2 <- meffil.normalize.samples(norm.objects_2, cpglist.remove=qc.summary_2$bad.cpgs$name)
save(norm.beta_2,file="norm.beta_2.RData")


```