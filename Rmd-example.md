---
title: "R Notebook"
output: html_notebook
---

This is an [R Markdown](http://rmarkdown.rstudio.com) Notebook. When you execute code within the notebook, the results appear beneath the code. 

Try executing this chunk by clicking the *Run* button within the chunk or by placing your cursor inside it and pressing *Ctrl+Shift+Enter*. 

```{r}
# install.packages("ape")
# if (!require("BiocManager", quietly = TRUE))
    # install.packages("BiocManager")

# BiocManager::install("rtracklayer")

 library(tidyverse)
 # library(ape)
```

Add a new chunk by clicking the *Insert Chunk* button on the toolbar or by pressing *Ctrl+Alt+I*.

When you save the notebook, an HTML file containing the code and output will be saved alongside it (click the *Preview* button or press *Ctrl+Shift+K* to preview the HTML file).

The preview shows you a rendered HTML copy of the contents of the editor. Consequently, unlike *Knit*, *Preview* does not run any R code chunks. Instead, the output of the chunk when it was last run in the editor is displayed.
# loading gff3

```{r}
ATGenes <- read.table("ATGenes.txt",header = TRUE)
CottonGenes <- read.table("CottonGenes.txt",header = TRUE)
CottonToAT <- read.table("CottonToAT.txt",header = TRUE)


```

# joins

```{r fig.height=10}
combine <- left_join(CottonToAT, CottonGenes)
combine <- subset(combine,!grepl("scaffold",seqid))
combine <- left_join(combine,ATGenes)
combine.A01  <- subset(combine,seqid == "D12")
ggplot(combine.A01,
       aes(x = start, y = Arab_start, color = Arab_seqid)) +
  geom_point() #+
 # facet_wrap(~Arab_seqid, ncol = 1)

```

# all chromosomes

```{r fig.height=16, fig.width=8}
myplot <- ggplot(combine,
       aes(x = start, y = Arab_start, color = Arab_seqid)) +
  geom_point() +
 facet_wrap(~seqid)

ggsave(filename = "Allchromosomes.png", plot = myplot, width = 40, height = 20)

```

