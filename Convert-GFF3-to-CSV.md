
```r
setwd("I:/.shortcut-targets-by-id/1eUiUVh0yCHAvtciEr09lpfwFjpj3QD7S/JonathanZirkel_SharedWorkingFolder/Code/Week 2")

library(rtracklayer)
library(tidyverse)

# read in the GFF file
data_input <- rtracklayer::readGFF("E:/Ghirsutum_527_v2.1.gene.gff3")

# convert to a data frame
data_output <- as.data.frame(data_input)

# replace the empty values with a string with no letters
data_output$Parent[which(lapply(data_output$Parent, length) == 0)] <- ""

# convert from a list column to regular column
data_output$Parent <- unlist(data_output$Parent)

# save the output
write.table(data_output,
            file = "gene_locations_fixed.txt",
            sep = "\t",
            col.names = TRUE,
            row.names = FALSE,
            quote = FALSE, na = "")
```
