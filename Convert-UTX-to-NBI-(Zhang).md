# Read in table and assign column names
```{r}
seqs <- read.table("/project/gbru_fy22_cottongenes/assemblies/NBI_v1/UTX_to_NBI.out")

colnames(seqs) <- c("UTX","NBI","identity","length","mismatch","gapopens","UTXstart","UTXstop","NBIstart","NBIstop","e","bitscore")
```

# Sorting
# Extract chromosome names
```{r}

#Looking for the chromosome in the full gene name
seqs$UTXchr <- substr(seqs$UTX, 7, 9)
seqs$NBIchr <- substr(seqs$NBI, 4, 6)

seqs <- subset(seqs, UTXchr == NBIchr)

length(unique(seqs$UTX))

seqsout <- distinct(seqs, UTX, .keep_all = TRUE)

seqsout <- filter(seqsout, identity > 80, e < 1e-20)
```

# Compare priority list to seqs out
```{r}
prioritylist <- read.table("/project/gbru_fy22_cottongenes/Gene_List_With_Interpro_Info.txt", sep = "\t", header = TRUE, quote = "")

sum(seqsout$UTX %in% prioritylist$peptideName)

length(unique(prioritylist$peptideName))
```
```{r}

write.csv(subset(seqsout, select = c(UTX, NBI)),row.names = FALSE 
          , file = "/project/gbru_fy22_cottongenes/assemblies/NBI_v1/convert_UTX.csv")

```
