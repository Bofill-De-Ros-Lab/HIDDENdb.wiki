**Harnessing Intelligent Data Discovery to Explore Gene Networks**

HIDDENdb is a database of genetic and protein co-dependencies inferred from genome-wide loss-of-function screens. It lets you ask a simple question about any human gene:

> Which other genes does my gene appear to need?

When two genes are required by the same cell lines and dispensable in the same cell lines, they often act together — in the same complex, the same pathway, or the same process. HIDDENdb computes that relationship for every gene pair across three independent perturbation screens and layers on evidence from interaction, phenotype and localisation resources so you can judge which signals to trust.

**Launch the app:** https://bofillderoslab.shinyapps.io/hiddendb/

---

## Start here

| If you want to… | Go to |
|---|---|
| Run your first query in five minutes | [[Getting started]] |
| Understand what each tab and plot shows | [[Interface guide]] |
| Know which datasets and versions are behind the scores | [[Data sources]] |
| Understand how Z-scores and connectivity are computed | [[How scores are computed]] |
| Decide whether a hit is real | [[Interpreting results]] |
| Look up a column name | [[Data dictionary]] |
| Troubleshoot something | [[FAQ]] |
| Cite HIDDENdb | [[Citing and contact]] |

---

## What HIDDENdb is good for

- **Assigning function to understudied genes.** If a poorly annotated gene is co-dependent with members of a known complex, that is a concrete, testable hypothesis about where it acts.
- **Finding candidate complex members.** Strong co-dependencies are enriched for direct physical interactions, so top hits are reasonable candidates for co-IP or structural work.
- **Checking specificity between paralogs.** Co-dependency often distinguishes paralogs that biochemical assays treat as interchangeable.
- **Prioritising from a screen hit list.** Filter a candidate list by whether partners reproduce across independent screens.

## What HIDDENdb is not

- It is **not** a physical interaction database. A co-dependency is a statistical relationship between fitness profiles, not evidence of binding. Many strong co-dependencies are pathway-level rather than direct.
- It is **not** a substitute for experimental validation. Treat every hit as a hypothesis.
- It carries **known systematic artefacts** — chromosomal proximity and mitochondrial connectivity in particular. These are documented and flagged in the interface, but not removed. See [[Interpreting results]].

---

## Quick example

Querying **ZCCHC7**, a zinc-finger protein with limited annotation, returns **TENT4B** as its top partner with an Achilles Z-score of ~9.8, followed by **C1D**, **DDX21**, **EXOSC1** and **PINX1**. That set points directly at TRAMP-like complexes and the RNA exosome — recovered without any prior literature input.

Walk through this query step by step in [[Getting started]].

---

## Source code and data

- Application source: https://github.com/Bofill-De-Ros-Lab/HIDDENdb
- Preprint: see [[Citing and contact]]

HIDDENdb is developed in the [RNA Metabolism and Therapeutics Lab](https://www.drug.ku.dk/RNAtx) (Bofill-De Ros lab), Aarhus University and University of Copenhagen.
