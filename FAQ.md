---

### The application does not load

The application enters an idle state when not in use and requires 20–40 seconds to initialise. Reloading during this period restarts the process. If the page remains blank after a minute, reload once; persistent failure may indicate that the instance has reached its monthly usage allocation.

### The results did not update after changing gene

Recomputation requires several seconds. The panel heading names the gene currently displayed; if it still reports the previous gene, the query remains in progress. Changing the selection while a query is in progress may leave the table transiently inconsistent with the selector.

### A gene is not available in the selector

The gene list derives from the Achilles dataset (18,119 genes). Genes absent from that screen cannot be queried. Confirm that the current HGNC symbol is being used rather than an alias or superseded name.

### The Network tab displays a different gene

The Network tab provides its own **Select Gene 1** and **Select Gene 2** controls, independent of the sidebar selector used by the remaining tabs. They must be set on that tab.

### The highest-scoring partners are all on the query gene's chromosome

This is the chromosomal proximity artefact, arising from copy-number effects and Cas9 cutting toxicity, which produce correlated profiles among neighbouring genes. Cross-chromosomal associations are more reliable; for same-chromosome pairs, concordance in the shRNA dataset provides a control, as knockdown does not involve DNA cleavage. See [[Interpreting results]].

### What constitutes a reliable Z-score?

Values above 3.5 indicate high confidence; 2–3.5 represents an intermediate range in which true and spurious associations overlap. Reproducibility across datasets is more informative than absolute magnitude. See [[Interpreting results]].

### Why are Sanger scores lower than Achilles scores?

The smaller panel (324 against 800 cell lines) yields a noisier correlation estimate and a compressed Z-score distribution. Comparison should be based on rank and quadrant rather than absolute value.

### What does a negative Z-score indicate?

An anti-correlated dependency, in which the two profiles vary in opposite directions across cell lines. This may reflect synthetic-lethal or buffering relationships, in which one gene becomes more important in the absence of the other. Such pairs can be isolated using the **Negative** option in the sidebar.

### What does point size represent in the plots?

The number of partners shared by the query gene and the candidate, that is, the connectivity of the pair. Larger points indicate embedding within a shared network.

### Two genes known to interact show no co-dependency

Absence of co-dependency does not exclude interaction. Common explanations include buffering by a paralog, such that neither knockout produces a phenotype; absence of a fitness effect in any cell line in the panel; or absence of one gene from the dataset in question. See [[Interpreting results]].

### Is the full dataset available for download?

The sidebar **Download** control exports the current table. For bulk or programmatic access, the source repository should be used: https://github.com/Bofill-De-Ros-Lab/HIDDENdb

### Why do HIDDENdb scores differ from values obtained from DepMap directly?

HIDDENdb is constructed from fixed dataset releases (Achilles 20Q4, Sanger 2021, shRNA 2017, expression 24Q2) rather than live queries, and DepMap has issued subsequent releases. The HIDDENdb version should be reported alongside any published score. See [[Data sources]].

### Does a co-dependency indicate physical interaction?

No. Co-dependency is a statistical relationship between fitness profiles. Strong co-dependencies are enriched for predicted physical interfaces, by approximately 3.7-fold for high-confidence AlphaFold3 predictions, but the majority reflect pathway-level organisation rather than direct contact.

### How should a HIDDENdb result be reported?

Report the query gene, the partner, the Z-score, the source dataset, and whether the association was reproduced across datasets. For example: *"TENT4B was identified as the highest-scoring co-dependent partner of ZCCHC7 (Achilles Z = 9.8), with concordant signal in the Sanger dataset."* See [[Citing and contact]].

### Reporting bugs and requesting features

Issues may be submitted at https://github.com/Bofill-De-Ros-Lab/HIDDENdb/issues
