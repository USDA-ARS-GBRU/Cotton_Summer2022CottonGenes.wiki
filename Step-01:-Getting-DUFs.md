# Extract the items without functional information
```bash
# extract the entries with unknown in the name and append to a new file
grep "unknown" Ghirsutum_527_v2.1.annotation_info.txt > ~/project/DUF.txt
# extract those with Unknown and append to existing file
grep "Unknown" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# extract those that have no functional information in the last field
awk -F'\t' '$13 == ""' Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# also get those with DUF in the name
grep "DUF" Ghirsutum_527_v2.1.annotation_info.txt >> ~/project/DUF.txt
# sort the file and extract the unique entries (some will have unknown and DUF)
sort -u ~/project/DUF.txt > ~/project/DUF_unique.txt
```
# Read into R
```r
genelist <- read.table("../DUF_unique.txt", sep = "\t")
colnames(genelist) <- c("pacId", "locusName", "transcriptName", "peptideName",  "Pfam", "Panther", "KOG", "ec", "KO", "GO", "Best-hit-arabi-name", "arabi-symbol", "arabi-defline")
```
# Add on the protein lengths
```r
library(tidyverse)

proteinlength <-  read.table("../protein_lengths.txt")[,c(1,2)]
colnames(proteinlength) <- c("peptideName", "proteinLength")

genelist <- left_join(genelist, proteinlength)
```
# Examing lengths with a histogram
```r

ggplot(genelist, aes(x = proteinLength)) +
  geom_histogram() +
  xlim(0,500)
  table(cut(genelist$proteinLength, breaks = 100))
```
# check if there is a Pfam entry for the peptide
```r
genelist <- mutate(genelist, goodprotein = proteinLength < 501 & nchar(Pfam) > 0)
sum(genelist$goodprotein)

View(subset(genelist, goodprotein))
```
# Add on the gene locations on the chromosomes
```r
# read in table
genelocation <-  read.table("../gene_locations_fixed.txt", sep = "\t", header = TRUE)

#create a subset
genelocation <- subset(genelocation,
                       subset = type == "mRNA",
                       select = c(seqid, start, end, pacid))
#join subset to genelist
genelist <- left_join(genelist, genelocation, by = c("pacId" = "pacid"))
```
# Plot each chromosome
```r


ggplot(subset(genelist, !grepl("scaffold", seqid)),
       aes(x = start/1000000)) +
  geom_density(bw = 2) +
  facet_wrap(~seqid,scales = "free_x") +
  geom_density(data = subset(genelocation, !grepl("scaffold", seqid)),
               aes(x = start/1000000), color = "red", bw = 2
  )

# Chromosome D05 has a peak around 50 Mbp of unannotated proteins. These all appear to contain the DUF784 domain. In cotton there is a duplication relative to arabidopsis.
```
# Open fasta files and print out for interpro
```r
# install.packages("seqinr")
library(seqinr)
library(tidyverse)
# read in the fasta file
# formatted correctly
fasta <- read.fasta("/home/jonathan.zirkel/project/Phytozome/PhytozomeV13/Ghirsutum/v2.1/annotation/Ghirsutum_527_v2.1.protein.fa", seqtype = "AA", as.string = TRUE) %>% lapply(., as.character) %>%
  unlist %>%
  data.frame() %>%
  rownames_to_column(., "peptideName") %>%
  rename(., "AAsequence" = ".") %>%
  mutate(., AAsequence = substr(AAsequence, start = 1, stop = nchar(AAsequence) -1))
genelist <- left_join(genelist, fasta, by = c("peptideName" = "peptideName"))
for(rownumber in 1: nrow(genelist)) {
  seq <- genelist[rownumber, "AAsequence", drop = TRUE]
  seqname <- genelist[rownumber, "peptideName", drop = TRUE]
  write.fasta(seq, names = seqname,
              file.out = paste0("/home/jonathan.zirkel/project/fasta/", seqname,".fasta"),
              as.string = TRUE)
```