# download fasta for HAU_v1 from CottonGen
Then unzip:
```bash
wget https://www.cottongen.org/cottongen_downloads/Gossypium_hirsutum/HAU_G.hirsutum_AD1genome_v1.1/genes/Ghirsutumv1.1_gene_peptide.fasta.gz
gunzip Ghirsutumv1.1_gene_peptide.fasta.gz
# file lives in /project/gbru_fy22_cottongenes/assemblies/HAU_v1
```
# get interactive node and make blast database
```bash
salloc
module load blast
makeblastdb -in Gbarbadense_526_v1.0.fa -dbtype nucl -parse_seqids -input_type fasta -title "Gobar 1" -out Gobar
```