Definitions for every column and category in HIDDENdb.

---

## Interface columns

| Column | Definition |
|---|---|
| **Evaluated Gene** | The candidate partner gene. The query gene is the *selected gene*; every other gene is an *evaluated gene* |
| **Achilles Z-score** | Standardised Pearson correlation between the two genes' dependency profiles in Achilles 20Q4 (800 cell lines) |
| **Sanger Z-score** | The same, computed on the Sanger CRISPR dataset (324 cell lines) |
| **Clustered Z-score on Achilles** | Computed after grouping cell lines into clusters and taking the median dependency per cluster. Less sensitive to over-represented lineages |
| **Count – BioGrid ORCS** | Number of CRISPR screen phenotypes recorded for the evaluated gene in BioGRID ORCS |
| **Count – GWAS** | Number of phenotype associations for the evaluated gene in the NHGRI-EBI GWAS Catalog |
| **MitoCarta3.0 Class** | Mitochondrial localisation category of the gene *pair* (see below) |

---

## Underlying variables

Variable names as used in the source data and code.

### Correlations

| Variable | Source |
|---|---|
| `COR_Achil` | Achilles 20Q4 gene dependency |
| `COR_logFCS` | Sanger CRISPR |
| `COR_shRNA` | shRNA, DEMETER2 |
| `COR_lin` | Median dependency of clustered cell lines, Achilles 20Q4 |
| `COR_exp` | Gene expression, DepMap 24Q2 |

### Z-scores

| Variable | Standardised from |
|---|---|
| `Zscore_Achil` | `COR_Achil` |
| `Zscore_logFCS` | `COR_logFCS` |
| `Zscore_shRNA` | `COR_shRNA` |
| `Zscore_lin` | `COR_lin` |
| `Zscore_exp` | `COR_exp` |
| `Zscore_BO` | BioGRID ORCS phenotype count |
| `Zscore_GC` | GWAS Catalog phenotype count |

All computed as `(value − mean) / standard deviation`.

---

## Sigma categories

Bins of absolute Z-score, used for connectivity counting and as model features.

| Label | Range |
|---|---|
| Below one sigma | \|Z\| < 1 |
| One sigma | 1 ≤ \|Z\| < 2 |
| Two sigma | 2 ≤ \|Z\| < 3 |
| Three sigma | 3 ≤ \|Z\| < 4 |
| Four sigma | 4 ≤ \|Z\| < 5 |
| Five sigma | 5 ≤ \|Z\| < 6 |
| Above six sigma | \|Z\| ≥ 6 |

---

## Connectivity variables

Seven counts per gene pair, one per sigma category: the number of genes co-dependent with **both** members of the pair at that strength or above. Where a shared gene's two relationships fall in different categories, the lower is used.

Encoded in the plots as **point size**.

---

## MitoCarta3.0 classes

Each pair is assigned exactly one of six categories, based on the MitoCarta3.0 and Mito-Interacting status of the selected and evaluated genes.

| Category | Meaning |
|---|---|
| Both MitoCarta3.0 | Both genes are MitoCarta3.0 mitochondrial genes |
| Both Mito-interacting | Both are classified as mitochondria-interacting |
| One MitoCarta3.0, one Mito-interacting | Mixed |
| One Mito-interacting, one non-MitoCarta | Mixed |
| One MitoCarta3.0, one non-MitoCarta | Mixed |
| Both non-MitoCarta | Neither is mitochondrial — the most common class |

Source: MitoCarta3.0 with Maestro rankings (Rath et al., 2021).

---

## Chromosomal features

**Same or different chromosome** — binary.

**Average distance category** — for same-chromosome pairs only, the average distance between the two genes is binned relative to the within-chromosome distance distribution:

| Category | Definition |
|---|---|
| Lowest | Equal to the minimum |
| Low | Between the minimum and Q1 |
| Median | Between Q1 and the mean |
| High | Between the mean and Q3 |
| Highest | Between Q3 and the maximum |
| Extreme | All other cases |

Pairs on different chromosomes form a separate category.

All chromosomal predictors are binary encoded.

---

## Benchmarking labels

| Label | Definition | Size |
|---|---|---|
| True interaction | Present in **both** BioGRID-ALL and OpenCell | 24,558 pairs |
| No / low likelihood | Absent from both, **and** sharing zero GO terms | > 140 million pairs |
| Unverified | Everything else | — |

The negative set is randomly subsampled to match the positive set size when used for training, to avoid class imbalance.

---

## Feature matrix

The full per-pair feature matrix contains **20 categorical features** (binary encoded) and **16 numerical features**, 36 in total. Used by the predictive models described in [[How scores are computed]].
