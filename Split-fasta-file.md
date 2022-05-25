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
```bash
#!/bin/bash
#SBATCH -N 1                  # number of nodes
#SBATCH -n 1                  # n processor core(s) per node X 2 threads per core
#SBATCH --mem=16GB            # maximum memory per node
#SBATCH -p short              # standard node(s)
#SBATCH -J interpro           # job name
#SBATCH --account="gbru_fy22_cottongenes" # account name
#import input filename

module load interproscan/5.44-79.0

cd /project/gbru_fy22_cottongenes/interpro_output/
pwd
echo "$filename"

while read p; do echo "$p"; interproscan.sh -d . -f tsv -i ../fasta/"$p"; done < /project/gbru_fy22_cottongenes/fastalists/"$filename"
```
```bash
sbatch --export=filename="$fname" ../run_interpro.sh
# check what's running  
squeue -u grant.billings
for fname in $(ls x*); do echo "$fname"; sbatch --export=filename="$fname" ../run_interpro.sh; done
```