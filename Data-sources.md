HIDDENdb combines three independent perturbation screens, a transcriptomic dataset, and several annotation and benchmarking resources.

---

## Primary dependency datasets

| | Achilles CRISPR | Sanger CRISPR | shRNA screen | Gene expression |
|---|---|---|---|---|
| **Source** | DepMap Public 20Q4 | depmap.sanger.ac.uk | DepMap RNAi | DepMap Public 24Q2 |
| **Release** | 2020 Q4 | 2021 | 2017 | 2024 Q2 |
| **Genes** | 18,119 | 17,995 | 7,735 | 19,193 |
| **Cell lines** | 800 | 324 | 395 | 1,516 |
| **Measure** | Gene effect (knockout depletion) | Gene effect | DEMETER2 dependency score | log2(TPM + 1), RSEM |

**Achilles** is the backbone of the database. Genome-scale CRISPR–Cas9 knockout screens across a broad cancer cell line panel, scored as gene effect. Negative scores indicate that knockout impairs survival or proliferation; a gene is conventionally called essential in a line below −1. Positive scores — knockout conferring a growth advantage — are comparatively rare. Scores near zero indicate no measurable effect.

**Sanger** uses a different sgRNA library and protocol. Although processed through the Achilles pipeline, it is treated as a separate dataset precisely because those design differences can produce systematic differences. This is what makes it useful as an independent check (Behan et al., 2019).

**shRNA** perturbs by knockdown rather than knockout, with a completely different off-target profile, processed with DEMETER2. Coverage is narrower (~7,700 genes), but agreement here is strong evidence that a co-dependency is not an artefact of CRISPR cutting.

**Gene expression** supports co-expression-based comparison alongside the dependency correlations.

---

## Annotation layers

These enrich each gene pair rather than contributing to the primary co-dependency score.

**MitoCarta3.0** (Rath et al., 2021) with Maestro rankings — curated mitochondrial localisation. Each gene *pair* is classified into one of six categories (see [[Data dictionary]]). Mitochondrial genes form a tightly co-regulated block that inflates connectivity within organelle-restricted modules, so this annotation exists to let you recognise and discount that effect.

**Chromosomal position** — chromosome identity and average gene position, used to derive same-chromosome and distance categories. These exist to expose proximity artefacts.

**BioGRID ORCS** (Stark et al., 2006) — CRISPR screen phenotype counts per gene. The `Count – BioGrid ORCS` column reports how frequently a gene has been identified in published screens, providing an approximate indication of how extensively it has been studied and how phenotypically active it is.

**GWAS Catalog** (NHGRI-EBI; Cerezo et al., 2025) — gene-level phenotype associations, surfaced as `Count – GWAS`.

---

## Benchmarking resources

Used to establish which co-dependencies correspond to known interactions, and to set confidence expectations.

**BioGRID-ALL** — experimentally validated physical and genetic interactions.

**OpenCell** (Cho et al., 2022) — ~1,300 endogenously tagged proteins and ~30,000 interactions from IP-MS in HEK293T cells. Because the tagging is endogenous and the readout is mass spectrometry, this is a high-quality positive set for direct physical association.

**Gene Ontology** (Harris et al., 2003) — used to construct the negative set: pairs absent from both BioGRID and OpenCell *and* sharing zero GO terms are taken as unlikely to interact.

Gene pairs present in **both** BioGRID and OpenCell form a benchmark set of **24,558 high-confidence true interactions**, drawn from a space of over 153 million possible pairs. The complementary low-likelihood set exceeds 140 million pairs and is randomly subsampled to match the positive set when used for model training.

**AlphaFold3** (Abramson et al., 2024) — interface predicted TM (ipTM) scores, used to test whether strong co-dependencies correspond to predicted physical interfaces. They do: among the highest-scoring tier of pairs, 6.73% have ipTM > 0.8 and 17.21% exceed 0.6, against 1.84% and 7.89% in the lowest tier.

---

## Scale

Correlations are computed across all gene pairs, giving over **153 million unique pairs** per dataset. Each query gene returns roughly **17,300 evaluated partners**.

---

## Versioning note

HIDDENdb is built on fixed dataset releases, not live DepMap queries. Scores will not change when DepMap publishes a new quarterly release, and may differ from numbers obtained directly from the current DepMap portal. The releases used are listed in the table above. Always report the HIDDENdb version alongside any score you publish.
