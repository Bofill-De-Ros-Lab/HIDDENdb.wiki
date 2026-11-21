HIDDENdb is organised as a persistent sidebar plus six tabs. This page documents each one.

---

## Sidebar

Present on all tabs except **Network**, which has its own controls.

**Select Gene** — a searchable dropdown of all genes in the Achilles dataset. Type to filter; the selection drives every tab.

**Chromosome** — read-only, shows the chromosome of the selected gene. Use it as a confirmation that your selection has registered, and to recognise same-chromosome artefacts in the plots.

**Direction – Achilles Z-score** — filters which partners are shown:

| Option | Shows | Interpretation |
|---|---|---|
| Both | All partners | Default |
| Positive | Positive Z-scores only | Genes required *together* — the usual case for complex members and pathway partners |
| Negative | Negative Z-scores only | Anti-correlated dependency — one gene becomes more essential when the other is not, as in synthetic-lethal or buffering relationships |

**Download** — exports the current table.

---

## Summary tab

A sortable, searchable, paginated table of all evaluated genes for the query gene (~17,300 rows). Columns are defined in [[Data dictionary]].

Use it when you want numbers rather than a picture: looking up a specific candidate, exporting a ranked list, or sorting by a secondary column such as BioGRID ORCS count.

---

## Achilles / Sanger / shRNA tabs

One tab per source screen. Each shows the same plot type: every evaluated gene positioned by **chromosome** (x) and **Z-score** (y) for that dataset.

Visual encodings:

| Encoding | Meaning |
|---|---|
| Position on y | Co-dependency Z-score in that dataset |
| Position on x | Chromosome of the evaluated gene |
| Point size | Number of partners shared with the query gene (connectivity) |
| Point colour | Whether the pair has prior support in the external interaction resources |
| Shaded band | The low-confidence region around zero |

Hover a point for its gene name and score.

These three tabs differ in power. Achilles has the most cell lines and gives the most sensitive scores; Sanger provides independent confirmation with a different sgRNA library; shRNA covers fewer genes (~7,700) and uses an orthogonal perturbation chemistry, so agreement there is strong evidence that a signal is not a CRISPR artefact. See [[Data sources]].

---

## Achilles vs Sanger tab

A scatter of every evaluated gene, Achilles Z-score on x against Sanger Z-score on y.

This is the reproducibility view, and the single most useful tab for prioritisation. The two screens use different sgRNA libraries and largely different cell line panels, so a partner scoring positively in both is unlikely to be a library- or screen-specific artefact.

Read it by quadrant:

- **Upper right** — positive in both. Highest confidence.
- **Lower left** — negative in both. Reproducible anti-correlation.
- **Off-diagonal quadrants** — disagreement between screens. Treat with caution; the gene may be covered in only one panel, or the signal may be driven by lineages present in one screen and not the other.

---

## Network tab

An interactive graph of the local co-dependency neighbourhood.

**Controls**

| Control | Effect |
|---|---|
| Select Gene 1 / Select Gene 2 | The two genes whose neighbourhoods are drawn and compared |
| Number of top evaluated genes to display | How many ranked partners enter the graph (5 – 17,849) |
| Minimum \|Achilles Z-score\| | Edge inclusion threshold (0 – 6) |
| Show evaluated genes | *Intersected* (shared by both genes), *Non-intersected* (unique to one), or *All* |
| Show nodes by Achilles Z-score sign | Both, Positive only, or Negative only |

**Reading the graph** — node colour denotes the direction of the dependency effect; edges represent co-dependency relationships passing your threshold. Use **Select by id** to locate a specific gene in a dense graph.

**Practical settings.** The defaults (15 genes, |Z| ≥ 2) are deliberately permissive. For a figure-quality network, raise the threshold to 3 or above and keep the node count at 20–40. *Intersected genes* is the most informative mode when you are asking whether two genes sit in the same complex: the shared partners are the evidence.

> The Network tab's Gene 1 and Gene 2 selectors are independent of the sidebar **Select Gene**. Changing the sidebar gene does not change the network.

---

## Exporting

- **Tables** — the sidebar **Download** button exports the current table, respecting active filters.
- **Plots** — use the plot toolbar (appears on hover) to save a static image.
- **Networks** — export from the graph's own controls.

For large-scale or programmatic use, work from the source repository rather than scraping the interface: https://github.com/Bofill-De-Ros-Lab/HIDDENdb
