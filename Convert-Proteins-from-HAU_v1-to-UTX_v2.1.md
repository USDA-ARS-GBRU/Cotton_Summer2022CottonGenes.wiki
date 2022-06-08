# download fasta for HAU_v1 from CottonGen
Then unzip:
```bash
wget https://www.cottongen.org/cottongen_downloads/Gossypium_hirsutum/HAU_G.hirsutum_AD1genome_v1.1/genes/Ghirsutumv1.1_gene_peptide.fasta.gz
gunzip Ghirsutumv1.1_gene_peptide.fasta.gz
mv Ghirsutumv1.1_gene_peptide.fasta HAU_v1_protein.fasta
# file lives in /project/gbru_fy22_cottongenes/assemblies/HAU_v1
```
# get interactive node and make blast database
```bash
cd /project/gbru_fy22_cottongenes/assemblies/HAU_v1
salloc
# load the module
module load blast+
# make the database
makeblastdb -in HAU_v1_protein.fasta -dbtype prot -parse_seqids -input_type fasta -title "HAU v1" -out HAU
# test query
blastp -db HAU -query /project/gbru_fy22_cottongenes/fasta/Gohir.A01G014076.1.p.fasta -out test.out -outfmt 6 -num_threads 1 -num_alignments 10
```
# extract fasta sequences from the priority list
We did this by saving output from the data.frame in R.
```bash
# fill in here
```
# run with blastp
```bash
# the & puts the command in the background
# make sure you run this in an interactive node!
blastp -db HAU -query /project/gbru_fy22_cottongenes/assemblies/HAU_v1/UTX.fasta -out UTX_to_HAU.out -outfmt 6 -num_threads 1 -num_alignments 10 &
```
# submit as a batch job
run as `sbatch run_blastp.sh`
```bash
#!/bin/bash
#SBATCH -N 1                  # number of nodes
#SBATCH -n 18                  # n processor core(s) per node X 2 threads per core
#SBATCH --mem=54GB            # maximum memory per node
#SBATCH -p short              # standard node(s)
#SBATCH -J blast           # job name
#SBATCH --account="gbru_fy22_cottongenes" # account name

# load the blast+ module
module load blast+

# change directories
cd /project/gbru_fy22_cottongenes/assemblies/HAU_v1/

blastp -db HAU -query /project/gbru_fy22_cottongenes/assemblies/HAU_v1/UTX.fasta -out UTX_to_HAU.out -outfmt 6 -num_threads 18 -num_alignments 10
```
# extract best match in HAU coming from UTX_v2.1
```bash
# fill in here
```