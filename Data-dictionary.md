<html><head></head><body><h1>Data dictionary</h1>
<p>Definitions for every column and category in HIDDENdb.</p>
<hr>
<h2>Interface columns</h2>

Column | Definition
-- | --
Evaluated Gene | The candidate partner gene. The query gene is the selected gene; every other gene is an evaluated gene
Achilles Z-score | Standardised Pearson correlation between the two genes' dependency profiles in Achilles 20Q4 (800 cell lines)
Sanger Z-score | The same, computed on the Sanger CRISPR dataset (324 cell lines)
Clustered Z-score on Achilles | Computed after grouping cell lines into clusters and taking the median dependency per cluster. Less sensitive to over-represented lineages
Count – BioGrid ORCS | Number of CRISPR screen phenotypes recorded for the evaluated gene in BioGRID ORCS
Count – GWAS | Number of phenotype associations for the evaluated gene in the NHGRI-EBI GWAS Catalog
MitoCarta3.0 Class | Mitochondrial localisation category of the gene pair (see below)


<p>The negative set is randomly subsampled to match the positive set size when used for training, to avoid class imbalance.</p>
<hr>
<h2>Feature matrix</h2>
<p>The full per-pair feature matrix contains <strong>20 categorical features</strong> (binary encoded) and <strong>16 numerical features</strong>, 36 in total. Used by the predictive models described in [[How scores are computed]].</p></body></html>