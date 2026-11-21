HIDDENdb comprises a persistent sidebar and six tabs. Each component is documented below.

---

## Sidebar

The sidebar is present on all tabs except **Network**, which provides its own controls.

**Select Gene** — a searchable list of all genes present in the Achilles dataset. The selection determines the content of every tab.

**Chromosome** — a read-only field reporting the chromosome of the selected gene. It confirms that a selection has registered and assists in recognising same-chromosome artefacts in the plots.

**Direction – Achilles Z-score** — restricts the displayed partners:

| Option | Displays | Interpretation |
|---|---|---|
| Both | All partners | Default |
| Positive | Positive Z-scores | Genes required concurrently; the typical configuration for complex members and pathway partners |
| Negative | Negative Z-scores | Anti-correlated dependency, as observed in synthetic-lethal or buffering relationships |

**Download** — exports the current table.

---

## Summary tab

A sortable, searchable and paginated table of all evaluated genes for the selected query gene (approximately 17,300 rows). Column definitions are given in [[Data dictionary]].

This tab is appropriate when numerical values are required: retrieving the score of a specific candidate, exporting a ranked list, or sorting by a secondary column such as the BioGRID ORCS count.

---

## Achilles, Sanger and shRNA tabs

One tab is provided per source screen. Each displays every evaluated gene positioned by **chromosome** (x-axis) and **Z-score** (y-axis) for that dataset.

| Encoding | Represents |
|---|---|
| Position on y-axis | Co-dependency Z-score in the dataset |
| Position on x-axis | Chromosome of the evaluated gene |
| Point size | Number of partners shared with the query gene (connectivity) |
| Point colour | Presence of prior support in the external interaction resources |
| Shaded band | Low-confidence region around zero |

Gene identity and score are available on hover.

The three datasets differ in statistical power. Achilles comprises the largest cell line panel and yields the most sensitive scores; Sanger provides independent confirmation using a different sgRNA library; the shRNA dataset covers fewer genes (approximately 7,700) but employs an orthogonal perturbation chemistry, such that concordance constitutes strong evidence against a CRISPR-specific artefact. See [[Data sources]].

---

## Achilles vs Sanger tab

A scatter plot of all evaluated genes, with the Achilles Z-score on the x-axis and the Sanger Z-score on the y-axis.

This comparison is the principal basis for prioritisation. The two screens employ different sgRNA libraries and largely distinct cell line panels, so a partner scoring positively in both is unlikely to reflect a library- or screen-specific artefact.

Interpretation by quadrant:

- **Upper right** — positive in both datasets; highest confidence.
- **Lower left** — negative in both; reproducible anti-correlation.
- **Off-diagonal quadrants** — discordance between datasets. Such cases warrant caution: the gene may be covered in only one panel, or the signal may derive from lineages represented in one screen and not the other.

---

## Network tab

An interactive graph of the local co-dependency neighbourhood.

| Control | Function |
|---|---|
| Select Gene 1 / Select Gene 2 | The two genes whose neighbourhoods are drawn and compared |
| Number of top evaluated genes to display | Number of ranked partners included (5 – 17,849) |
| Minimum \|Achilles Z-score\| | Edge inclusion threshold (0 – 6) |
| Show evaluated genes | *Intersected* (shared by both genes), *Non-intersected* (unique to one), or *All* |
| Show nodes by Achilles Z-score sign | Both, Positive, or Negative |

Node colour denotes the direction of the dependency effect; edges represent co-dependency relationships exceeding the selected threshold. The **Select by id** control locates a specific gene within a dense graph.

The default settings (15 genes, |Z| ≥ 2) are deliberately permissive. For presentation-quality networks, a threshold of 3 or above with 20–40 nodes produces a more interpretable graph. The *Intersected genes* mode is the most informative setting when assessing whether two genes belong to a common complex, since the shared partners constitute the relevant evidence.

> The Gene 1 and Gene 2 selectors on this tab operate independently of the sidebar **Select Gene** control. Changing the sidebar selection does not alter the network.

---

## Export

- **Tables** — the sidebar **Download** control exports the current table, respecting active filters.
- **Plots** — static images can be saved from the plot toolbar, which appears on hover.
- **Networks** — exported from the graph controls.

For large-scale or programmatic access, the source repository should be used in preference to the interface: https://github.com/Bofill-De-Ros-Lab/HIDDENdb
