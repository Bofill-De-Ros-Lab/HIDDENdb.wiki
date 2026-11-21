A five-minute walkthrough using a real query. No installation is required — HIDDENdb runs in the browser at https://bofillderoslab.shinyapps.io/hiddendb/

> **First load may take 20–40 seconds.** The app sleeps when idle and has to wake up. If the page looks blank, wait rather than reloading.

---

## 1. Pick a gene

In the left sidebar, open **Select Gene** and start typing a HGNC symbol. The list filters as you type.

For this walkthrough, select **ZCCHC7**.

The **Chromosome** label beside the selector updates to `chr9`, confirming the query gene has been registered. The tables and plots take a few seconds to recompute after you change gene — if the panel heading still names the previous gene, the query is still running.

## 2. Read the Summary table

The **Summary** tab lists every evaluated gene ranked by its relationship to your query gene, with one row per partner:

| Column | What it tells you |
|---|---|
| Evaluated Gene | The candidate partner |
| Achilles Z-score | Co-dependency strength in the Achilles CRISPR screen |
| Sanger Z-score | The same, in the independent Sanger CRISPR screen |
| Clustered Z-score on Achilles | Computed on cell lines grouped into clusters rather than individually |
| Count – BioGrid ORCS | Number of CRISPR screen phenotypes recorded for that gene |
| Count – GWAS | Number of GWAS Catalog phenotype associations |
| MitoCarta3.0 Class | Mitochondrial localisation category of the gene pair |

For ZCCHC7 the top rows are **TENT4B** (9.81), **C1D** (5.22), **C18orf21** (4.75), **DDX21** (4.66) and **EXOSC1** (4.58).

Sort by any column with the arrows in the header, change page size with **Show N entries**, and search within the result with the **Search** box — useful when you have a specific candidate in mind and want its score rather than the top of the list.

## 3. Check reproducibility

A high score in one screen is a lead. A high score in two independent screens is a result.

Open **Achilles vs Sanger**. Each point is a candidate partner, positioned by its Z-score in each screen. Partners in the **upper-right quadrant** score positively in both and are the most robust.

Scores do not have the same scale in the two screens — Sanger has fewer cell lines (324 versus 800), so its Z-scores are compressed. Judge by quadrant and rank, not by absolute agreement.

## 4. Look at the chromosomal distribution

Open the **Achilles** tab. Every evaluated gene is plotted by chromosome, with its Z-score on the y-axis.

Two things to read here:

- **Where the outliers sit.** A single high point on a distant chromosome, as TENT4B is for ZCCHC7, is the clean case.
- **Whether there is a spike on the query gene's own chromosome.** A cluster of high scores concentrated on the query gene's chromosome usually reflects a copy-number or proximity artefact rather than biology. See [[Interpreting results]].

Point size reflects how many partners the two genes share — a large point is embedded in a shared network, not an isolated pair. Colour indicates whether the pair has prior support in BioGRID.

Equivalent plots for the other screens are on the **Sanger** and **shRNA** tabs.

## 5. Explore the local network

Open the **Network** tab to see first-degree neighbours and shared partners as a graph. The controls let you set:

- **Number of top evaluated genes to display** — start low (15–30) and increase. Large values produce hairballs.
- **Minimum |Achilles Z-score|** — the inclusion threshold for edges. The default of 2 is permissive; 3 or above gives a cleaner graph.
- **Show evaluated genes** — restrict to partners shared by both selected genes (*Intersected*), to those unique to one (*Non-intersected*), or show *All*.
- **Show nodes by Achilles Z-score sign** — positive co-dependencies, negative, or both.

> The Network tab has **its own gene selectors** (Gene 1 and Gene 2), independent of the sidebar selector used by the other tabs. Set them explicitly on this tab.

## 6. Export

The **Download** button in the sidebar exports the current table as a file for downstream analysis. Plots can be saved from the plot toolbar.

---

## Next steps

- [[Interface guide]] — every control and plot element in detail
- [[Interpreting results]] — how to tell a real hit from an artefact
- [[Data sources]] — what is actually behind the numbers
