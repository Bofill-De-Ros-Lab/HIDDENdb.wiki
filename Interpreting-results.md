How to tell a real co-dependency from an artefact. Read this before acting on a hit.

---

## Confidence by Z-score

| Z-score | Reading |
|---|---|
| Above 6 | Very strong. Typically members of the same complex |
| 3.5 to 6 | High confidence. Worth following up |
| 2 to 3.5 | Grey zone. Real signals and noise overlap here; require additional evidence |
| Below 2 | Not interpretable on its own |

These are guides, not cut-offs. A Z-score of 3 that reproduces across Achilles, Sanger and shRNA is a better lead than a Z-score of 5 seen only in Achilles.

Benchmarking against OpenCell shows that true interactions become clearly enriched above roughly Z = 3.5, with a grey zone below it where true and false pairs overlap substantially.

---

## The four questions to ask about any hit

**1. Does it reproduce across screens?**
Check the **Achilles vs Sanger** tab. Different sgRNA libraries and largely different cell line panels — a partner in the upper-right quadrant has survived both. Agreement with the shRNA screen is stronger still, since knockdown has an entirely different off-target profile from cutting.

**2. Are the two genes on the same chromosome?**
This is the most common false positive in the database. See below.

**3. Are both genes mitochondrial?**
Check the `MitoCarta3.0 Class` column. See below.

**4. Do they share partners?**
Point size in the plots, and the **Intersected genes** view on the Network tab. Genes in the same complex share partners with each other. A high-scoring pair with no shared neighbours deserves more scepticism than one embedded in a coherent module.

---

## Known artefacts

### Chromosomal proximity

**The problem.** Genes close together on the same chromosome show correlated dependency profiles for reasons that have nothing to do with function. Two mechanisms drive this: copy-number variation, where cell lines that have amplified or lost a region show coordinated effects across every gene in it; and collateral damage from Cas9 cutting, where double-strand breaks in amplified regions cause a cutting-toxicity response that scales with copy number.

**How to spot it.** Open the **Achilles** tab and look for a spike of high Z-scores concentrated on the query gene's own chromosome. If your top partners are all neighbours of the query gene, the signal is positional.

**What to do.** Cross-chromosomal co-dependencies are more reliable. For same-chromosome pairs, require reproduction in the shRNA screen — shRNA does not cut DNA, so it is not subject to this artefact.

### Mitochondrial connectivity

**The problem.** Mitochondrial genes, particularly oxidative phosphorylation components, are tightly co-regulated as a functional block. This is real biology, but it inflates connectivity within mitochondrial modules to the point where almost any two mitochondrial genes appear co-dependent.

**How to spot it.** The `MitoCarta3.0 Class` column. `Both_mito` pairs should be read with the base rate in mind.

**What to do.** A co-dependency between two mitochondrial genes needs more than a high Z-score to be interesting — look for specificity, such as a particular partner standing well above other mitochondrial genes.

### Lineage dominance

**The problem.** The cell line panel is not balanced across tissues. A correlation driven entirely by one over-represented lineage can look like a general relationship.

**How to spot it.** Compare the `Achilles Z-score` with the `Clustered Z-score on Achilles`. The clustered score groups cell lines before correlating, so a relationship that holds broadly survives it while a lineage-specific one drops.

**What to do.** A large gap between the two is informative rather than disqualifying — it may mean the relationship is genuinely context-specific, which can itself be the interesting result.

---

## Interpreting an absence

**A missing co-dependency is not evidence against interaction.** Several mechanisms hide real relationships in pooled screens:

- **Buffering and redundancy.** If a paralog compensates, knocking out either gene alone produces no fitness effect and no detectable profile.
- **Non-essentiality.** Co-dependency requires a measurable fitness phenotype in some cell lines. Genes with no phenotype anywhere in the panel have flat, uninformative profiles.
- **Coverage.** The shRNA dataset covers ~7,700 genes; Sanger and Achilles differ in panel composition.

---

## Interpreting paralogs

Co-dependency can distinguish paralogs that biochemical assays treat as interchangeable, and this is one of its more useful properties.

A worked example: ZCCHC7 shows a strong co-dependency with **TENT4B** (Z ≈ 9.8), but no comparable signal with **TENT4A**, its close paralog, despite the two being widely considered functionally equivalent. Similarly, ZCCHC14 shows no co-dependency with TENT4A. The asymmetry suggests specificity in complex composition that is not apparent from in vitro work.

Treat such asymmetries as hypotheses about specificity — but remember the previous section: absence of signal has several possible explanations.

---

## From hit to experiment

A strong, reproducible co-dependency supports a claim about *functional relationship*, not about *physical binding*. Most co-dependencies reflect pathway-level organisation rather than direct contact.

If you want to test for direct interaction, the structural tier is informative: among the highest-scoring co-dependencies, 6.73% have an AlphaFold3 ipTM above 0.8 and 17.21% above 0.6, against 1.84% and 7.89% in the lowest tier — roughly a 3.7-fold and 2.2-fold enrichment. A high-scoring pair with a high ipTM is a reasonable candidate for co-IP or structural work. A high-scoring pair with a low ipTM is more likely a pathway relationship, and better tested functionally.

---

## A reasonable workflow

1. Query the gene. Note the top 10–20 partners by Achilles Z-score.
2. Discard or flag same-chromosome partners unless they reproduce in shRNA.
3. Check the Achilles vs Sanger quadrant; keep the upper right.
4. Check shared partners on the Network tab with **Intersected genes**.
5. Ask whether the surviving partners form a coherent module. If several belong to one known complex or pathway, that is your hypothesis.
6. Check `Count – BioGrid ORCS` and `Count – GWAS` for independent phenotypic support.
7. Decide between a physical test and a functional test based on whether a structural prediction supports direct contact.
