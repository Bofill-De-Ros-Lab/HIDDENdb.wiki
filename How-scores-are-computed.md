This page describes the pipeline from raw dependency scores to the numbers shown in the interface.

---

## The underlying idea

Each gene has a **dependency profile**: a vector of scores, one per cell line, describing how much that cell line's fitness suffers when the gene is knocked out.

Genes that work together tend to have similar profiles. Knock out any subunit of an essential complex and you get the same outcome, in the same cell lines. Genes that are functionally unrelated have uncorrelated profiles.

HIDDENdb quantifies that similarity for every gene pair.

---

## Step 1 — Correlation

For each dataset independently, a correlation matrix is computed across gene dependency profiles using **Pearson's correlation**.

Five correlation variables are produced:

| Variable | Computed from |
|---|---|
| `COR_Achil` | Achilles 20Q4 gene dependency |
| `COR_logFCS` | Sanger CRISPR |
| `COR_shRNA` | shRNA (DEMETER2) |
| `COR_lin` | Median gene dependency of **clustered** cell lines, Achilles 20Q4 |
| `COR_exp` | Gene expression |

`COR_lin` warrants particular comment. Rather than treating each cell line as an independent observation, cell lines are first grouped into clusters and the median dependency is taken per cluster. This reduces the influence of lineages that are heavily represented in the panel: an association driven predominantly by a single over-represented lineage is attenuated, whereas one holding across diverse lineages is retained. This quantity is reported in the **Clustered Z-score on Achilles** column.

---

## Step 2 — Z-score standardisation

Raw correlation coefficients are not comparable across datasets: different panel sizes and noise levels give different null distributions. Each correlation is therefore standardised:

```
Z = (correlation − mean) / standard deviation
```

giving `Zscore_Achil`, `Zscore_logFCS`, `Zscore_shRNA`, `Zscore_lin` and `Zscore_exp`.

A Z-score expresses how unusual a correlation is rather than its absolute magnitude, and this distinction is consequential. A Pearson correlation of 0.34 between DICER1 and DROSHA is modest in absolute terms, but against a null distribution centred near zero it constitutes a strong signal; co-dependency at this level recovers the miRNA biogenesis pathway in its entirety. Candidates should therefore be assessed by Z-score rather than by correlation coefficient.

The same standardisation is applied to the phenotype counts, producing `Zscore_BO` (BioGRID ORCS) and `Zscore_GC` (GWAS Catalog).

---

## Step 3 — Sigma categories

Absolute Z-scores are binned into seven categories:

| Category | Range |
|---|---|
| Below one sigma | \|Z\| < 1 |
| One sigma | 1 ≤ \|Z\| < 2 |
| Two sigma | 2 ≤ \|Z\| < 3 |
| Three sigma | 3 ≤ \|Z\| < 4 |
| Four sigma | 4 ≤ \|Z\| < 5 |
| Five sigma | 5 ≤ \|Z\| < 6 |
| Above six sigma | \|Z\| ≥ 6 |

These bins are used to compute connectivity (below) and as model features.

---

## Step 4 — Connectivity (shared partners)

For each gene pair, HIDDENdb counts how many **common neighbours** the two genes share — genes that are co-dependent with both.

The count is computed per sigma category. For a shared gene whose two relationships fall in different categories, the **lower** of the two is used, so a count at "three sigma" means every shared partner interacts with both genes at that strength or above.

This quantity is encoded as **point size** in the plots. A large point indicates that the pair is embedded within a shared network, which constitutes an independent line of evidence, since members of a common complex share partners with one another.

---

## Step 5 — Annotation features

Each pair is annotated with:

- **Mitochondrial class** — one of six categories combining the MitoCarta3.0 and Mito-Interacting status of the two genes.
- **Chromosomal relationship** — same or different chromosome. For same-chromosome pairs, the average distance between the genes is binned as lowest, low, median, high, highest or extreme, relative to the distribution of within-chromosome distances.
- **Phenotype counts** — BioGRID ORCS and GWAS Catalog associations.

Together with the correlation and connectivity variables these give a feature matrix of **20 categorical (binary-encoded) and 16 numerical features** per gene pair.

---

## Step 6 — Modelling (development track)

Beyond the descriptive scores shown in the interface, the feature matrix supports supervised prediction of whether a pair represents a true interaction.

Using the 24,558 high-confidence positive pairs and a size-matched negative set (49,558 pairs in total, 36 features, 80/20 train/test splits):

- **Lasso** (L1-regularised logistic regression) — identifies which features carry the signal.
- **Random Forest** — 84% accuracy, ROC-AUC 0.90.
- **Bayesian latent variable model** — unsupervised inference of interaction likelihood, which both recovers known interactions and assigns high latent scores to a small number of previously unverified pairs.

Across models, the Z-scores from the CRISPR screens dominate feature importance, with chromosomal and mitochondrial terms contributing as corrections rather than as primary signal.

> These models are a development track. The scores displayed in the current HIDDENdb interface are the descriptive Z-scores and connectivity counts described in steps 1–4, not model predictions.

---

## Summary of the pipeline

```
dependency profiles (per dataset)
        ↓  Pearson correlation
correlation matrices
        ↓  (x − mean) / sd
Z-scores  ──→  sigma categories  ──→  shared-partner counts
        +
annotation layers (mitochondrial, chromosomal, phenotype)
        ↓
per-pair feature matrix  ──→  interface display  /  predictive models
```

See [[Interpreting results]] for how to use these numbers, and [[Data dictionary]] for column-by-column definitions.
