<html><head></head><body><h1>Data sources</h1>
<p>HIDDENdb combines three independent perturbation screens, a transcriptomic dataset, and several annotation and benchmarking resources.</p>
<hr>
<h2>Primary dependency datasets</h2>

  | Achilles CRISPR | Sanger CRISPR | shRNA screen | Gene expression
-- | -- | -- | -- | --
Source | DepMap Public 20Q4 | depmap.sanger.ac.uk | DepMap RNAi | DepMap Public 24Q2
Release | 2020 Q4 | 2021 | 2017 | 2024 Q2
Genes | 18,119 | 17,995 | 7,735 | 19,193
Cell lines | 800 | 324 | 395 | 1,516
Measure | Gene effect (knockout depletion) | Gene effect | DEMETER2 dependency score | log2(TPM + 1), RSEM


<p><strong>Achilles</strong> is the backbone of the database. Genome-scale CRISPR–Cas9 knockout screens across a broad cancer cell line panel, scored as gene effect. Negative scores indicate that knockout impairs survival or proliferation; a gene is conventionally called essential in a line below −1. Positive scores — knockout conferring a growth advantage — are comparatively rare. Scores near zero indicate no measurable effect.</p>
<p><strong>Sanger</strong> uses a different sgRNA library and protocol. Although processed through the Achilles pipeline, it is treated as a separate dataset precisely because those design differences can produce systematic differences. This is what makes it useful as an independent check (Behan et al., 2019).</p>
<p><strong>shRNA</strong> perturbs by knockdown rather than knockout, with a completely different off-target profile, processed with DEMETER2. Coverage is narrower (~7,700 genes), but agreement here is strong evidence that a co-dependency is not an artefact of CRISPR cutting.</p>
<p><strong>Gene expression</strong> supports co-expression-based comparison alongside the dependency correlations.</p>
<hr>
<h2>Annotation layers</h2>
<p>These enrich each gene pair rather than contributing to the primary co-dependency score.</p>
<p><strong>MitoCarta3.0</strong> (Rath et al., 2021) with Maestro rankings — curated mitochondrial localisation. Each gene <em>pair</em> is classified into one of six categories (see [[Data dictionary]]). Mitochondrial genes form a tightly co-regulated block that inflates connectivity within organelle-restricted modules, so this annotation exists to let you recognise and discount that effect.</p>
<p><strong>Chromosomal position</strong> — chromosome identity and average gene position, used to derive same-chromosome and distance categories. These exist to expose proximity artefacts.</p>
<p><strong>BioGRID ORCS</strong> (Stark et al., 2006) — CRISPR screen phenotype counts per gene. The <code>Count – BioGrid ORCS</code> column tells you how often a gene has been picked up as a hit in published screens, which is a rough proxy for how well studied and how phenotypically active it is.</p>
<p><strong>GWAS Catalog</strong> (NHGRI-EBI; Cerezo et al., 2025) — gene-level phenotype associations, surfaced as <code>Count – GWAS</code>.</p>
<hr>
<h2>Benchmarking resources</h2>
<p>Used to establish which co-dependencies correspond to known interactions, and to set confidence expectations.</p>
<p><strong>BioGRID-ALL</strong> — experimentally validated physical and genetic interactions.</p>
<p><strong>OpenCell</strong> (Cho et al., 2022) — ~1,300 endogenously tagged proteins and ~30,000 interactions from IP-MS in HEK293T cells. Because the tagging is endogenous and the readout is mass spectrometry, this is a high-quality positive set for direct physical association.</p>
<p><strong>Gene Ontology</strong> (Harris et al., 2003) — used to construct the negative set: pairs absent from both BioGRID and OpenCell <em>and</em> sharing zero GO terms are taken as unlikely to interact.</p>
<p>Gene pairs present in <strong>both</strong> BioGRID and OpenCell form a benchmark set of <strong>24,558 high-confidence true interactions</strong>, drawn from a space of over 153 million possible pairs. The complementary low-likelihood set exceeds 140 million pairs and is randomly subsampled to match the positive set when used for model training.</p>
<p><strong>AlphaFold3</strong> (Abramson et al., 2024) — interface predicted TM (ipTM) scores, used to test whether strong co-dependencies correspond to predicted physical interfaces. They do: among the highest-scoring tier of pairs, 6.73% have ipTM &gt; 0.8 and 17.21% exceed 0.6, against 1.84% and 7.89% in the lowest tier.</p>
<hr>
<h2>Scale</h2>
<p>Correlations are computed across all gene pairs, giving over <strong>153 million unique pairs</strong> per dataset. Each query gene returns roughly <strong>17,300 evaluated partners</strong>.</p>
<hr>
<h2>Versioning note</h2>
<p>HIDDENdb is built on fixed dataset releases, not live DepMap queries. Scores will not change when DepMap publishes a new quarterly release, and may differ from numbers obtained directly from the current DepMap portal. The releases used are listed in the table above. Always report the HIDDENdb version alongside any score you publish.</p></body></html>