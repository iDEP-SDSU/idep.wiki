
Linear Models for Microarray Data (limma) (Ritchie et al., 2015) is a Bioconductor package for identifying differentially expressed genes (DEGs). If the input is normalized expression data, limma is the method used to analyze all possible comparisons between sample groups. FDR and fold-change cutoff can be adjusted. A Venn diagram comparing all gene lists is also produced. When there are more than 5 comparisons, only the first 5 gene lists are shown.  Users can download the gene lists and produce Venn diagrams themselves. The downloaded gene lists contain gene ids, one column for each comparison with gene list information. If a gene is upregulated in “Treatment-Control” comparison, it is denoted as 1. “Treatment-Control” means Treatment compared with Control. Downregulated genes are marked as -1. Genes not significantly different are indicated as 0. These genes are included because they are differentially expressed in other comparisons, specified in another column. Raw expression data is also attached, which the users can use to analyze further.

The lower half of the sidebar enables the user to select and examine each of comparisons using scatter plots, volcano plots.  For each comparison, the up- and down-regulated genes are labeled like “Treatment > Control” and “Treatment < Control”. The former include genes that are significantly highly expressed in Treatment samples than in Control samples.  These gene lists are used to conduct enrichment analysis using GO and other available gene sets. Similarly, enrichment of TF binding motif in promoters are conducted and the result is shown in a pop-up window.  On the main panel, a heatmap is also produced showing the expression pattern and number of genes in the up- and down-regulated genes. The top genes among DEGs sorted by the absolute value of fold-change are shown at the bottom of the main panel.

For read counts data, three methods are available in iDEP for identifying DEGs, namely DESeq2 (Love et al., 2014), limma-voom(Law et al., 2014; Liu et al., 2015), and limma-trend. DESeq2 is recommended, but it is not set as default as it is slower than other methods. Limma-trend and limma-voom first transform read counts data as continuous data. According to the limma user guide(Smyth, 2016): “If the sequencing depth is reasonably consistent across the RNA samples, then the simplest and most robust approach to differential expression is to use limma-trend. …When the library sizes are quite variable between samples, then the voom approach is theoretically more powerful than limma-trend.”

# R code for limma on normalized gene expression data: 

```
groups = detectGroups( colnames(x) )

eset = new(“ExpressionSet”, exprs=as.matrix(x))

design <- model.matrix(~0+groups)

cont.matrix <- makeContrasts(contrasts=comparisons, levels=design)

fit2 <- contrasts.fit(fit, cont.matrix)

fit2 <- eBayes(fit2, trend=FALSE)

results <- decideTests(fit2, p.value=maxP_limma, lfc=log2(minFC_limma) )
```

# R code for limma-trend:

```
dge <- DGEList(counts=rawCounts);

dge <- calcNormFactors(dge)

eset <- cpm(dge, log=TRUE, prior.count=priorCounts)

limmaTrend = TRUE

design <- model.matrix(~0+groups)

fit <- lmFit(eset, design)

cont.matrix <- makeContrasts(contrasts=comparisons, levels=design)

fit2 <- contrasts.fit(fit, cont.matrix)

fit2 <- eBayes(fit2, trend=FALSE)

results <- decideTests(fit2, p.value= maxP_limma, lfc= log2(minFC_limma) )

topGenes1 =topTable(fit2, number = 1e12,sort.by=”M” )
```

# R code for limma-voom:

```
design <- model.matrix(~0+groups)

v <- voom(rawCounts, design);

fit <- lmFit(v, design)

cont.matrix <- makeContrasts(contrasts=comparisons, levels=design)

fit2 <- contrasts.fit(fit, cont.matrix)

fit2 <- eBayes(fit2, trend=limmaTrend)

results <- decideTests(fit2, p.value=maxP_limma, lfc=log2(minFC_limma) )

topGenes1 =topTable(fit2, number = 1e12,sort.by=”M” )
```

# R code for DESeq2:
```
colData = cbind(colnames(rawCounts), groups )

dds = DESeqDataSetFromMatrix(countData=rawCounts,

colData=colData,

design=~groups)

dds = DESeq(dds)
```

## References 

+ Law, C.W., Chen, Y., Shi, W., and Smyth, G.K. (2014). voom: Precision weights unlock linear model analysis tools for RNA-seq read counts. Genome Biol 15, R29.

+ Liu, R., Holik, A.Z., Su, S., Jansz, N., Chen, K., Leong, H.S., Blewitt, M.E., Asselin-Labat, M.L., Smyth, G.K., and Ritchie, M.E. (2015). Why weight? Modelling sample and observational level variability improves power in RNA-seq analyses. Nucleic Acids Res 43, e97.

+ Love, M.I., Huber, W., and Anders, S. (2014). Moderated estimation of fold change and dispersion for RNA-seq data with DESeq2. Genome Biol 15, 550.

+ Ritchie, M.E., Phipson, B., Wu, D., Hu, Y., Law, C.W., Shi, W., and Smyth, G.K. (2015). limma powers differential expression analyses for RNA-sequencing and microarray studies. Nucleic Acids Res 43, e47.

+ Smyth, G.K. (2016). limma: Linear Models for Microarray and RNA-Seq Data: User’s Guide.

