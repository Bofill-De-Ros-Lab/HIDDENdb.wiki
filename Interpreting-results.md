Guidance on distinguishing biologically meaningful co-dependencies from systematic artefacts. This page should be consulted before acting on any result.

---

## Confidence by Z-score

| Z-score | Interpretation |
|---|---|
| Above 6 | Very strong association; typically members of the same complex |
| 3.5 to 6 | High confidence |
| 2 to 3.5 | Intermediate range in which true and spurious associations overlap; additional evidence required |
| Below 2 | Not interpretable in isolation |

These ranges are guidance rather than thresholds. A Z-score of 3 reproduced across the Achilles, Sanger and shRNA datasets carries more weight than a Z-score of 5 observed in Achilles alone.

Benchmarking against OpenCell indicates that true interactions become clearly enriched above approximately Z = 3.5, with substantial overlap between true and spurious pairs below that value.

---

## Evaluation criteria

Four considerations apply to any candidate co-dependency.

**Reproducibility across datasets.** The **Achilles vs Sanger** tab compares scores from two screens that use different sgRNA libraries and largely non-overlapping cell line panels. Candidates in the upper-right quadrant are supported by both. Concordance with the shRNA dataset provides stronger support still, as knockdown and knockout have distinct off-target profiles.

**Chromosomal relationship.** Pairs located on the same chromosome are subject to the most frequent artefact in the database (see below).

**Mitochondrial status.** The `MitoCarta3.0 Class` column identifies pairs in which both genes are mitochondrial, a configuration associated with inflated connectivity.

**Shared partners.** Connectivity is encoded as point size in the plots and can be examined directly using the **Intersected genes** view of the Network tab. Members of a common complex share partners with one another; a high-scoring pair with no shared neighbours warrants greater caution than one embedded in a coherent module.

---

## Known artefacts

### Chromosomal proximity

**Basis.** Genes located close together on the same chromosome exhibit correlated dependency profiles for reasons unrelated to function. Two mechanisms contribute: copy-number variation, in which cell lines carrying amplifications or deletions of a region show coordinated effects across all genes within it; and collateral damage from Cas9 cleavage, in which double-strand breaks in amplified regions provoke a cutting-toxicity response scaling with copy number.

**Identification.** On the **Achilles** tab, a concentration of elevated Z-scores on the query gene's own chromosome indicates a positional rather than functional signal.

**Mitigation.** Cross-chromosomal co-dependencies are more reliable. For same-chromosome pairs, concordance in the shRNA dataset provides a useful control, as knockdown does not involve DNA cleavage.

### Mitochondrial connectivity

**Basis.** Mitochondrial genes, in particular components of oxidative phosphorylation, are tightly co-regulated. Although this reflects genuine biology, it inflates connectivity within mitochondrial modules to the extent that arbitrary pairs of mitochondrial genes may appear co-dependent.

**Identification.** The `MitoCarta3.0 Class` column; pairs classified as `Both_mito` should be interpreted against this elevated baseline.

**Mitigation.** Co-dependency between two mitochondrial genes requires evidence of specificity — for example, a partner scoring substantially above other mitochondrial genes — before it can be considered informative.

### Lineage representation

**Basis.** The cell line panel is not balanced across tissues of origin. An association driven predominantly by one over-represented lineage may be mistaken for a general relationship.

**Identification.** Compare the `Achilles Z-score` with the `Clustered Z-score on Achilles`. The clustered score groups cell lines prior to correlation, so relationships that hold broadly are retained while lineage-restricted ones are attenuated.

**Interpretation.** A substantial difference between the two scores is informative rather than disqualifying: it may indicate a genuinely context-specific relationship, which can itself be the finding of interest.

---

## Interpretation of negative results

The absence of a co-dependency does not constitute evidence against a functional relationship. Several mechanisms obscure genuine relationships in pooled screens:

- **Buffering and redundancy.** Where a paralog compensates, knockout of either gene alone produces no fitness effect and therefore no informative profile.
- **Absence of phenotype.** Co-dependency requires a measurable fitness effect in at least some cell lines. Genes without a phenotype anywhere in the panel yield flat, uninformative profiles.
- **Dataset coverage.** The shRNA dataset covers approximately 7,700 genes; the Achilles and Sanger panels differ in composition.

---

## Paralog specificity

Co-dependency can discriminate between paralogs that biochemical assays treat as functionally equivalent, and this represents one of the more informative applications of the resource.

ZCCHC7 exhibits a strong co-dependency with **TENT4B** (Z ≈ 9.8) but no comparable signal with **TENT4A**, its close paralog, despite the two being widely regarded as interchangeable. ZCCHC14 likewise shows no co-dependency with TENT4A. Such asymmetries suggest specificity in complex composition that is not apparent from in vitro characterisation.

Asymmetries of this kind should be treated as hypotheses about specificity, subject to the caveats on negative results above.

---

## From co-dependency to experimental design

A reproducible co-dependency supports an inference about functional relationship rather than physical association. Most co-dependencies reflect pathway-level organisation rather than direct contact.

Structural prediction provides additional discrimination. Among the highest-scoring tier of co-dependencies, 6.73% have an AlphaFold3 ipTM above 0.8 and 17.21% above 0.6, compared with 1.84% and 7.89% respectively in the lowest tier — enrichments of approximately 3.7-fold and 2.2-fold. A high-scoring pair with a high ipTM is an appropriate candidate for co-immunoprecipitation or structural analysis; one with a low ipTM is more likely to reflect a pathway relationship and is better addressed functionally.

---

## Suggested procedure

1. Query the gene of interest and record the highest-scoring partners by Achilles Z-score.
2. Flag same-chromosome partners and require concordance in the shRNA dataset before retaining them.
3. Examine the Achilles vs Sanger comparison and retain candidates in the upper-right quadrant.
4. Inspect shared partners using the **Intersected genes** view of the Network tab.
5. Assess whether the retained partners constitute a coherent module. Membership of several partners in a single known complex or pathway supports a specific hypothesis.
6. Consult the `Count – BioGrid ORCS` and `Count – GWAS` columns for independent phenotypic support.
7. Select between physical and functional validation according to whether structural prediction supports direct contact.
