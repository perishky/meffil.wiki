```
meffil.list.featuresets()
featureset<-"450k"
autosomal.sites <- meffil.get.autosomal.sites(featureset)
autosomal.sites <- intersect(autosomal.sites, rownames(norm.beta))
norm.beta <- norm.beta[autosomal.sites,]
```