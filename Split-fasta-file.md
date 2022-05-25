# install the package
```r
install.packages("seqinr")
```
```bash
ls > ../allfasta.txt
mkdir fastalists
cd fastalists
cat allfasta.txt | split --lines=100
```