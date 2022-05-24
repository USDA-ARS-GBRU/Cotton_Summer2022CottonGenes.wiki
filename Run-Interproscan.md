```bash
# get an interactive node
salloc
clear
module load interproscan
interproscan.sh --help
# get a test gene
head -n 9 Ghirsutum_527_v2.1.protein.fa > Test.fasta
# remove the asterisk
sed "s/\*//g" < Test.fasta > Test.fasta
# how long does it take to run?
interproscan.sh --input Test.fa --outfile test_output --format TSV
```