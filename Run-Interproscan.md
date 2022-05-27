Instructions are here: https://agbase-docs.readthedocs.io/en/latest/interproscan/using_iprs_ceres.html
```bash
# get an interactive node
salloc
clear
module load interproscan/5.44-79.0
# get a test gene
head -n 9 Ghirsutum_527_v2.1.protein.fa > Test.fasta
# remove the asterisk
cat Test.fasta | sed "s/\*//g" > Test_fixed.fasta
# how long does it take to run?
interproscan.sh -d test1 -f tsv -i Test_fixed.fasta
```
Takes about 1.5 min per protein
Create a job that we can run for each file containing 10 proteins:
```bash
#!/bin/bash
#SBATCH -N 1                  # number of nodes
#SBATCH -n 18                  # n processor core(s) per node X 2 threads per core
#SBATCH --mem=54GB            # maximum memory per node
#SBATCH -p short              # standard node(s)
#SBATCH -J interpro           # job name
#SBATCH --account="gbru_fy22_cottongenes" # account name
#import input filename

module load interproscan/5.44-79.0

cd /project/gbru_fy22_cottongenes/interpro_output/
pwd
echo "$filename"
squeue -u $USER -h | awk '{print $1}' | xargs scancel
while read p; do echo "$p"; interproscan.sh -d . -f tsv -i ../fasta/"$p" -dp; done < /project/gbru_fy22_cottongenes/fastalists/"$filename"
```
# then run that script for each of the input files
```bash
sbatch --export=filename="$fname" ../run_interpro.sh
# check what's running  
squeue -u grant.billings
cd /project/gbru_fy22_cottongenes/fastalists/
for fname in $(ls x*); do echo "$fname"; sbatch --export=filename="$fname" ../run_interpro.sh; done
```
# rerun for some of them that did not finish (added -dp to do local calculation)
```bash 
# cancel running jobs
squeue -u $USER -h | awk '{print $1}' | xargs scancel
# submit the new jobs
for fname in xgy xgz xha xhb xhc xhd xhe xhf xhg xhh xhi xhj xhk xhl xft xfu xfv xfw xfx xfy xfz xga xgb xgc xgd xge xgf xgg xgh xcs xct xcu xcv xcw xcx xcy xcz xda xdb; do echo "$fname"; sbatch --export=filename="$fname" ../run_interpro.sh; done
--
```

# combine output
```bash
cd /project/gbru_fy22_cottongenes/interpro_output/
cat *.tsv > /project/gbru_fy22_cottongenes/interpro_all.tsv
```
