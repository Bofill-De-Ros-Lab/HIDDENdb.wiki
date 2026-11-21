**Harnessing Intelligent Data Discovery to Explore Gene Networks**

HIDDENdb is a database of genetic and protein co-dependencies inferred from genome-wide loss-of-function screens. For any human gene, it reports the genes whose fitness profiles covary with it across cancer cell lines.

Genes that are required by the same cell lines, and dispensable in the same cell lines, frequently act together — within a complex, a pathway, or a shared process. HIDDENdb quantifies this relationship for every gene pair across three independent perturbation screens and annotates each pair with evidence from interaction, phenotype and localisation resources.

**Application:** https://bofillderoslab.shinyapps.io/hiddendb/

---

## Documentation

| Topic | Page |
|---|---|
| Worked example and first query | [[Getting started]] |
| Tabs, controls and visual encodings | [[Interface guide]] |
| Datasets, releases and versions | [[Data sources]] |
| Derivation of Z-scores and connectivity | [[How scores are computed]] |
| Confidence thresholds and known artefacts | [[Interpreting results]] |
| Column and variable definitions | [[Data dictionary]] |
| Common questions | [[FAQ]] |
| Citation and contact | [[Citing and contact]] |

---

## Scope

HIDDENdb is intended to support:

- **Functional annotation of understudied genes.** Co-dependency with members of a characterised complex constitutes a testable hypothesis about a gene's site of action.
- **Prioritisation of candidate complex members.** Strong co-dependencies are enriched for predicted direct physical interactions, making high-ranking pairs appropriate candidates for co-immunoprecipitation or structural analysis.
- **Assessment of paralog specificity.** Co-dependency can discriminate between paralogs that biochemical assays treat as functionally interchangeable.
- **Filtering of screen-derived candidate lists** by reproducibility across independent datasets.

## Limitations

- A co-dependency is a statistical association between fitness profiles. It is not evidence of physical interaction, and the majority of co-dependencies reflect pathway-level rather than direct relationships.
- Results are hypotheses requiring experimental validation.
- The database retains known systematic artefacts, principally those arising from chromosomal proximity and from the coordinated regulation of mitochondrial genes. These are annotated and can be identified in the interface, but are not removed. See [[Interpreting results]].

---

## Illustrative query

Querying **ZCCHC7**, a zinc-finger protein with limited functional annotation, returns **TENT4B** as its highest-scoring partner (Achilles Z ≈ 9.8), followed by **C1D**, **DDX21**, **EXOSC1** and **PINX1**. This set is consistent with the TRAMP-like complexes and the RNA exosome, and is recovered without reference to prior literature.

This query is described step by step in [[Getting started]].

---

## Availability

- Source code: https://github.com/Bofill-De-Ros-Lab/HIDDENdb
- Preprint and citation details: [[Citing and contact]]

HIDDENdb is developed in the [RNA Metabolism and Therapeutics Lab](https://www.drug.ku.dk/RNAtx), Aarhus University and University of Copenhagen.
