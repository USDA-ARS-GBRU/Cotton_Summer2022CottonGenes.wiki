Instructions are here: https://agbase-docs.readthedocs.io/en/latest/interproscan/using_iprs_ceres.html
```bash
# get an interactive node
salloc
clear
module load agbase_interproscan
agbase_interproscan --help
# get a test gene
head -n 9 Ghirsutum_527_v2.1.protein.fa > Test.fasta
# remove the asterisk
cat Test.fasta | sed "s/\*//g" > Test_fixed.fasta
# how long does it take to run?
agbase_interproscan --input Test_fixed.fa --outfile test_output --format TSV
```