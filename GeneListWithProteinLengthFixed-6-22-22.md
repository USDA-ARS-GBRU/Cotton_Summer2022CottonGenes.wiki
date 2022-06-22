---
title: "R Notebook"
output: html_notebook
---

Making the gene list

# Adding Columns
```{r}
genelist <- read.table("/project/gbru_fy22_cottongenes/DUF_unique.txt", sep = "\t")

colnames(genelist) <- c("pacId", "locusName", "transcriptName", "peptideName",  "Pfam", "Panther", "KOG", "ec", "KO", "GO", "Best-hit-arabi-name", "arabi-symbol", "arabi-defline")
```

# Finding Length of Proteins


```{r}
library(tidyverse)

proteinlength <-  read.table("/project/gbru_fy22_cottongenes/protein_lengths.txt")[,c(1,2)]
colnames(proteinlength) <- c("peptideName", "proteinLength")

genelist <- left_join(genelist, proteinlength)

```

# Histogram

```{r}

ggplot(genelist, aes(x = proteinLength)) + 
  geom_histogram() +
  xlim(0,750)
  table(cut(genelist$proteinLength, breaks = 100))

```
# Pfam

```{r}
genelist <- mutate(genelist, goodprotein = proteinLength < 750 & nchar(Pfam) > 0)
sum(genelist$goodprotein)

View(subset(genelist, goodprotein))
```

# Gene List with chromsome 

```{r}
# read in table
genelocation <-  read.table("/project/gbru_fy22_cottongenes/gene_locations_fixed.txt", sep = "\t", header = TRUE)

#create a subset
genelocation <- subset(genelocation, 
                       subset = type == "mRNA",
                       select = c(seqid, start, end, pacid))
#join subset to genelist
genelist <- left_join(genelist, genelocation, by = c("pacId" = "pacid"))

```

# Plotting Chromosomes

```{r}


ggplot(subset(genelist, !grepl("scaffold", seqid)), 
       aes(x = start/1000000)) +
  geom_density(bw = 2) +
  facet_wrap(~seqid,scales = "free_x") +
  geom_density(data = subset(genelocation, !grepl("scaffold", seqid)), 
               aes(x = start/1000000), color = "red", bw = 2
  )

# Chromosome D05 has a peak around 50 Mbp of unannotated proteins. These all appear to contain the DUF784 domain. In cotton there is a duplication relative to arabidopsis. 

```

```{r}
# used to view each chromosome
view(subset(genelist, seqid == "D03"))

unique(genelist$`arabi-defline`)
table(genelist$ `arabi-defline`) %>% data.frame() %>% view

```




# Opening Fasta files for Interpro scan

```{r}
# install.packages("seqinr")
library(seqinr)
# library(tidyverse)
# read in the fasta file
# formatted correctly
fasta <- read.fasta("/project/gbru_fy22_cottongenes/Phytozome/PhytozomeV13/Ghirsutum/v2.1/annotation/Ghirsutum_527_v2.1.protein.fa", seqtype = "AA", as.string = TRUE) %>% lapply(., as.character) %>%
  unlist %>%
  data.frame() %>%
  rownames_to_column(., "peptideName") %>%
  rename(., "AAsequence" = ".") %>%
  mutate(., AAsequence = substr(AAsequence, start = 1, stop = nchar(AAsequence) -1))
```

# Add AA sequences to genelist

```{r}
genelist <- left_join(genelist, fasta, by = c("peptideName" = "peptideName"))
# make a copy 
genelist.old <- genelist
```

# Making new Fasta files

```{r}
# /home/jonathan.zirkel/project/fasta
# loop that for each row creates a variable for the AA sequence and sequence name, using those name it will make a file that cpmtaoms the AA sequence
# for(rownumber in 1: nrow(genelist)) {
#   seq <- genelist[rownumber, "AAsequence", drop = TRUE]
#   seqname <- genelist[rownumber, "peptideName", drop = TRUE]
#   write.fasta(seq, names = seqname, 
#               file.out = paste0("/home/jonathan.zirkel/project/fasta/", seqname,".fasta"),
#               as.string = TRUE)
#   }
```

# Read in Interproscan

```{r}
# having a bug here - trying to fix it
interproscan <- read.table("/project/gbru_fy22_cottongenes/interpro_all.tsv", 
                            sep = "\t", fill = TRUE, 
                            col.names = paste0("a", 1:13),
                            quote = "", comment.char = "")
# count the number of characters in each line, find the max to see
# if things were ready in wrongly again

# this looks much better
lapply(interproscan, function(x) max(nchar(x)))
length(unique(interproscan $ a1 ))
interproscan <- subset(interproscan, nchar(a12) > 0 | a4 == "Pfam")
length(unique(interproscan $ a1 ))
```

# Add Interpro Column to genelist

```{r}
genelist <- mutate(genelist, "hasinterpro" = peptideName %in% unique(interproscan $ a1))

genelist <- mutate(genelist, "goodprotein" = proteinLength < 750 & (hasinterpro | nchar (Pfam) > 0))

sum(genelist$goodprotein)
```
# Priority List

```{r}
prioritylist <- subset(genelist, goodprotein)
```

# Read in RNA seq data and compare to priority proteins

```{r}
for(fname in list.files(path = "/project/gbru_fy22_cottongenes/RNAseq")){
 colname <- substr(fname, 1, nchar(fname) - 4)
 RNA <-read.table (paste0("/project/gbru_fy22_cottongenes/RNAseq/", colname, ".txt"))$V1

prioritylist <-  mutate(prioritylist, !!colname := locusName %in% RNA)
}
# Makes a new column for ranking the proteins. Using how many RNAseq data sets it appears in
prioritylist$rank <- apply(subset(prioritylist, select = grepl("_", colnames(prioritylist))
                                  ),
                           1,sum)
table(prioritylist$rank)
```

# Making a Fasta file of all Prioritylist proteins

```{r}

# write.fasta(sequences = list(prioritylist$AAsequence), names = prioritylist$peptideName, 
#               file.out ="/home/jonathan.zirkel/project/assemblies/HAU_v1/UTX.fasta", 
#             # open = "a",
#             as.string = FALSE)

write(x = paste0(">", prioritylist$peptideName, "\n",  prioritylist$AAsequence, "\n"), file = "/home/jonathan.zirkel/project/assemblies/HAU_v1/UTX.fasta")


```

# Superfamily/family identification

```{r}

# interproscan %>% filter(nchar (a13) > 0 | nchar(a6)  > 0 , grepl(".1.p", a1)) %>% distinct(a1) %>% nrow()
interproscan %>% filter(nchar (a13) > 0 | nchar(a6)  > 0 , grepl(".1.p", a1)) %>% View  

interproid <- distinct(interproscan, a1,a12,a13) %>% mutate(interproinfo = paste0(a12, " : ", a13 )) %>% select(-a12,-a13) %>% group_by(a1) %>% summarise(allinterpro = paste(interproinfo, collapse = "; ")) %>% data.frame()
# check length
max(nchar(interproid$allinterpro))

interprodb <- distinct(interproscan, a1,a6,a4,a5) %>% mutate(interprodbinfo = paste0(a4, " ", a5, " - ", a6)) %>% select(-a4,-a5,-a6) %>% group_by(a1) %>% summarise(allDB = paste(interprodbinfo, collapse = "; ")) %>% data.frame()
max(nchar(interprodb$allDB))

prioritylist <- left_join(prioritylist, interproid, 
                          by = c("peptideName" = "a1")) %>% 
  left_join(interprodb, by = c("peptideName" = "a1"))

ForAmanda <-  subset(prioritylist, select = -c(hasinterpro, Ando_2021_0DPA, Ando_2021_TM1_0DPA, Ando_2021_TM1_2DPA, rank))

# fix the line breaks in table
ForAmanda$allinterpro <- str_replace_all(ForAmanda$allinterpro, "[\r\n]" , "")
ForAmanda$allDB <- str_replace_all(ForAmanda$allDB, "[\r\n]" , "")

# fixed!!!
write.table(ForAmanda, file = "/project/gbru_fy22_cottongenes/Gene_List_With_Interpro_Info.txt", na = "", row.names = FALSE,
          quote = FALSE, col.names = TRUE, sep = "\t")
```



