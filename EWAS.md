###Models
Meffil has four different EWAS models implemented:

1. none=no covariates
2. all=user covariates
3. isva0=independent surrogate variables (unsupervised)
4. isva1=independent surrogate variables derived using "all" and "isva0" covariates (supervised)

See [here](http://www.ncbi.nlm.nih.gov/pubmed/21471010/) for a link to the isva paper.

###Running EWAS
```r
load(beta_file)

    keep_ids <- subset(covs, Age_numeric >= min_age & Age_numeric < max_age)$IID

	phen <- subset(phen, IID %in% colnames(norm.beta) & IID %in% keep_ids, select=phen_name)
	if(sum(!is.na(phen[[phen_name]])) < 10)
	{
		message("There are fewer than 10 individuals remaining. Stopping the analysis.")
		q()
	}
    
    phen<-na.omit(phen)

	norm.beta <- norm.beta[, colnames(norm.beta) %in% rownames(phen)]
	phen <- phen[match(colnames(norm.beta), rownames(phen)), , drop=FALSE]
	stopifnot(all(rownames(phen) == colnames(norm.beta)))
    
    covs <- covs[match(colnames(norm.beta), rownames(covs)), , drop=FALSE]
	covs<-covs[,which(colnames(covs)%in%c("IID")==F)]
    
    message("\nPerforming EWAS for ", phen_name)
    ewas.ret <- meffil.ewas(norm.beta, variable=phen[,1], covariates=covs,winsorize.pct = NA,most.variable = min(nrow(norm.beta), 20000))
    ewas.parameters <- meffil.ewas.parameters(sig.threshold=1e-7, max.plots=100,qq.inflation.method="regression",model="isva1")

    ewas.summary<-meffil.ewas.summary(ewas.ret,norm.beta,parameters=ewas.parameters)                              

    meffil.ewas.report(ewas.summary, output.file=paste(report_file,".ewas.report.html",sep=""))
```