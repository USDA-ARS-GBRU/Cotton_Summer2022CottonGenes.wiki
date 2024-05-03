# get a node and load packages
```bash
salloc -N1 -n6 -p short --time 0-8:00:00 --account="XXXXXXX"
module load orthofinder
module load mcscanx
module load diamond
module load r/4.3.1
echo "R_LIBS_USER=/project/XXXXXX/R4.3/" > ~/.Renviron
```

```r
install.packages("remotes")

remotes::install_github("igraph/rigraph")
remotes::install_github("jtlovell/GENESPACE")

if (!requireNamespace("BiocManager", quietly = TRUE))
    install.packages("BiocManager")
BiocManager::install(c("Biostrings", "rtracklayer"))
```