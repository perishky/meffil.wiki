# Error "return code from pthread_create() is 22"

There is likely a problem with the `openblas` library that can be fixed by reinstalling `preprocessCore` and disabling threading.

```r
BiocManager::install("preprocessCore", configure.args="--disable-threading", force=TRUE)
```

*Note that meffil will still be able to use multiple cores to perform multiple processing after this change.*