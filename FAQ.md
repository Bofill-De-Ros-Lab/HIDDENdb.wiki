# FAQ

---

### The app is blank or will not load

The application sleeps when idle and takes 20–40 seconds to wake. Wait rather than reloading — reloading restarts the wake cycle. If it is still blank after a minute, reload once; if that fails, the instance may have hit its monthly usage limit.

### I changed gene but the results did not update

Recomputation takes a few seconds. The panel heading names the gene currently displayed — if it still shows the previous gene, the query is still running. Changing gene while a query is in flight can leave the table briefly out of step with the selector.

### My gene is not in the dropdown

The gene list comes from the Achilles dataset (18,119 genes). Genes absent from that screen cannot be queried. Check that you are using the current HGNC symbol rather than an alias or an older name.

### Why does the Network tab show a different gene?

The Network tab has its own **Select Gene 1** and **Select Gene 2** controls, independent of the sidebar selector used by the other tabs. Set them on that tab.

### Why are my top hits all on the same chromosome as my query gene?

This is the chromosomal proximity artefact — copy-number effects and Cas9 cutting toxicity produce correlated profiles among neighbouring genes. See [[Interpreting results]]. Cross-chromosomal hits are more reliable; for same-chromosome pairs, require support from the shRNA screen, which does not cut DNA.

### What counts as a good Z-score?

Above 3.5 is high confidence; 2–3.5 is a grey zone where true and false signals overlap. Reproducibility across screens matters more than the absolute value. See [[Interpreting results]].

### Why does Sanger give lower scores than Achilles?

Fewer cell lines (324 versus 800) means a noisier correlation estimate and a compressed Z-score distribution. Compare rank and quadrant rather than absolute values.

### What does a negative Z-score mean?

An anti-correlated dependency: the two genes' profiles move in opposite directions across cell lines. This can indicate synthetic-lethal or buffering relationships, where one gene becomes more important when the other is absent. Filter for these with the **Negative** option in the sidebar.

### What does point size mean in the plots?

The number of partners shared by the query gene and that candidate — the connectivity of the pair. Larger points are embedded in a shared network rather than standing alone.

### Two genes I know interact show no co-dependency. Why?

Absence of co-dependency does not rule out interaction. Common causes: a paralog buffers the loss, so neither knockout produces a phenotype; the genes have no fitness effect in any cell line in the panel; or one gene is not covered in that dataset. See [[Interpreting results]].

### Can I download the full dataset?

The sidebar **Download** button exports the current table. For bulk or programmatic access, work from the source repository: https://github.com/Bofill-De-Ros-Lab/HIDDENdb

### Why do HIDDENdb scores differ from what I get from DepMap directly?

HIDDENdb is built on fixed dataset releases (Achilles 20Q4, Sanger 2021, shRNA 2017, expression 24Q2), not live queries. DepMap has published newer releases since. Report the HIDDENdb version alongside any score you publish. See [[Data sources]].

### Does a co-dependency mean the proteins physically interact?

No. Co-dependency is a statistical relationship between fitness profiles. Strong co-dependencies are enriched for predicted physical interfaces — roughly 3.7-fold for high-confidence AlphaFold3 predictions — but most reflect pathway-level organisation rather than direct contact.

### How should I report a HIDDENdb result in a paper?

Give the query gene, the partner, the Z-score and which dataset it came from, plus whether it reproduced across screens. Example: *"TENT4B was the top co-dependent partner of ZCCHC7 (Achilles Z = 9.8), reproduced in the Sanger dataset."* See [[Citing and contact]].

### I found a bug or have a feature request

Open an issue at https://github.com/Bofill-De-Ros-Lab/HIDDENdb/issues