A worked example illustrating a complete query. HIDDENdb runs in the browser and requires no installation: https://bofillderoslab.shinyapps.io/hiddendb/

> The application enters an idle state when not in use and requires approximately 20–40 seconds to initialise. A blank page during this period is expected; reloading restarts the process.

---

## 1. Select a query gene

In the sidebar, open **Select Gene** and enter a HGNC symbol. The list filters as characters are entered.

This example uses **ZCCHC7**.

The **Chromosome** field adjacent to the selector updates to `chr9`, confirming registration of the query gene. Tables and plots recompute over several seconds; if the panel heading still names the previous gene, the query remains in progress.

## 2. Examine the summary table

The **Summary** tab lists all evaluated genes ranked by their relationship to the query gene:

| Column | Content |
|---|---|
| Evaluated Gene | Candidate partner |
| Achilles Z-score | Co-dependency strength in the Achilles CRISPR dataset |
| Sanger Z-score | Equivalent value in the independent Sanger CRISPR dataset |
| Clustered Z-score on Achilles | Computed on clustered rather than individual cell lines |
| Count – BioGrid ORCS | Number of recorded CRISPR screen phenotypes |
| Count – GWAS | Number of GWAS Catalog phenotype associations |
| MitoCarta3.0 Class | Mitochondrial localisation category of the pair |

For ZCCHC7 the highest-ranking partners are **TENT4B** (9.81), **C1D** (5.22), **C18orf21** (4.75), **DDX21** (4.66) and **EXOSC1** (4.58).

Columns are sortable via the header controls. Page size is set with **Show N entries**, and the **Search** field locates a specific candidate within the result, which is useful when the score of a particular gene is required rather than the top of the ranking.

## 3. Assess reproducibility

The **Achilles vs Sanger** tab plots each candidate by its Z-score in each dataset. Candidates in the **upper-right quadrant** score positively in both and are the most robust.

Scores are not directly comparable in magnitude between the two datasets: the Sanger panel is smaller (324 against 800 cell lines), which compresses its Z-score distribution. Assessment should therefore be based on quadrant and rank rather than on absolute agreement.

## 4. Examine the chromosomal distribution

The **Achilles** tab plots every evaluated gene by chromosome against its Z-score. Two features are relevant:

- **The position of outliers.** An isolated high-scoring partner on a chromosome distinct from the query gene, as observed for TENT4B, represents the unambiguous case.
- **The presence of a concentration on the query gene's own chromosome.** A cluster of elevated scores there generally indicates a copy-number or proximity artefact rather than a functional relationship. See [[Interpreting results]].

Point size reflects the number of partners shared by the two genes; a large point indicates embedding within a shared network. Point colour indicates prior support in BioGRID.

Equivalent plots for the remaining datasets are provided on the **Sanger** and **shRNA** tabs.

## 5. Examine the local network

The **Network** tab displays first-degree neighbours and shared partners as a graph. The available controls are:

- **Number of top evaluated genes to display** — values of 15–30 are recommended initially; larger values produce graphs of limited interpretability.
- **Minimum |Achilles Z-score|** — the edge inclusion threshold. The default of 2 is permissive; values of 3 or above yield a clearer graph.
- **Show evaluated genes** — restricts the display to partners shared by both selected genes (*Intersected*), to those unique to one (*Non-intersected*), or shows *All*.
- **Show nodes by Achilles Z-score sign** — positive co-dependencies, negative, or both.

> This tab provides its own gene selectors (Gene 1 and Gene 2), independent of the sidebar control used by the remaining tabs. They must be set explicitly.

## 6. Export

The **Download** control in the sidebar exports the current table for downstream analysis. Plots may be saved from the plot toolbar.

---

## Further reading

- [[Interface guide]] — complete documentation of controls and visual encodings
- [[Interpreting results]] — confidence thresholds and known artefacts
- [[Data sources]] — datasets, releases and coverage
