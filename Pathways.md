Pathway analyses are done using fold-change values returned by limma or DESeq2. Since there are fold-change values for each comparison, so pathway analysis can be conducted on each comparison. Note that pathway analysis uses fold-change values of all genes and hence is independent of the selected DEGs.

Pathway analysis can be performed using several methods. GSEA (Gene Set Enrichment Analysis) (Subramanian et al., 2005) is conducted in the pre-ranked mode using a recent faster algorithm based on the fgsea package (Sergushichev, 2016). PAGE (Parametric Analysis of Gene Set Enrichment) (Kim and Volsky, 2005) is used as implemented in PGSEA package(Furge and Dykema, 2012). For PGSEA there are two versions one only analyzes the selected comparisons and another option (“PGSEA w/ all samples”) enables the user to analyze all sample groups.

Unlike all of these methods rely on the built-in gene set databases, ReactomePA (Reactome Pathway Analysis) (Yu and He, 2016) retrieves gene sets from Reactome (Fabregat et al., 2016; Yu and He, 2016)

Gene expression data can be visualized on KEGG pathway diagrams (Kanehisa et al., 2017) using Pathview (Luo and Brouwer, 2013). Note that Pathview download pathway diagrams directly from KEGG website and thus is slow.

On the lower left side of the screen, there is check box named “Use absolute values of fold changes for GSEA and GAGE”. This is useful as some molecular pathways can be modulated by up-regulating some genes while down- regulating others. This is especially useful when using KEGG pathways. For others genes sets such as TF target genes, microRNA target genes where we know the regulation is one-directional, we should not check this box.


# R code used for GAGE using the gage package:
```
paths <- gage(fold, gsets = gmt, ref = NULL, samp = NULL)
```

# R code for GSEA via fgsea pckage:
```
paths <- fgsea(pathways = gmt,
stats = fold,
minSize=input$minSetSize,
maxSize=input$maxSetSize,
nperm=5000)
```

# R code for PAGE using the PGSEA package:
```
pg= PGSEA (convertedData – rowMeans(convertedData), cl=gmt, range=myrange, p.value=TRUE, weighted=FALSE)

R code for ReactomePA:

paths <- gsePathway(fold, nPerm=5000, organism = ReactomePASpecies[ix],
minGSSize= input$minSetSize,
maxGSSize= input$maxSetSize,
pvalueCutoff=0.5,
pAdjustMethod=”BH”, verbose=FALSE)
```