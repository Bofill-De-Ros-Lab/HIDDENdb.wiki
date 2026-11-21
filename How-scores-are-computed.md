<html><head></head><body><h1>How scores are computed</h1>
<p>This page describes the pipeline from raw dependency scores to the numbers shown in the interface.</p>
<hr>
<h2>The underlying idea</h2>
<p>Each gene has a <strong>dependency profile</strong>: a vector of scores, one per cell line, describing how much that cell line's fitness suffers when the gene is knocked out.</p>
<p>Genes that work together tend to have similar profiles. Knock out any subunit of an essential complex and you get the same outcome, in the same cell lines. Genes that are functionally unrelated have uncorrelated profiles.</p>
<p>HIDDENdb quantifies that similarity for every gene pair.</p>
<hr>
<h2>Step 1 — Correlation</h2>
<p>For each dataset independently, a correlation matrix is computed across gene dependency profiles using <strong>Pearson's correlation</strong>.</p>
<p>Five correlation variables are produced:</p>

Variable | Computed from
-- | --
COR_Achil | Achilles 20Q4 gene dependency
COR_logFCS | Sanger CRISPR
COR_shRNA | shRNA (DEMETER2)
COR_lin | Median gene dependency of clustered cell lines, Achilles 20Q4
COR_exp | Gene expression


<p>These bins are used to compute connectivity (below) and as model features.</p>
<hr>
<h2>Step 4 — Connectivity (shared partners)</h2>
<p>For each gene pair, HIDDENdb counts how many <strong>common neighbours</strong> the two genes share — genes that are co-dependent with both.</p>
<p>The count is computed per sigma category. For a shared gene whose two relationships fall in different categories, the <strong>lower</strong> of the two is used, so a count at "three sigma" means every shared partner interacts with both genes at that strength or above.</p>
<p>This is what <strong>point size</strong> encodes in the plots. A large point means the pair is embedded in a shared network rather than standing alone, which is a meaningful second line of evidence: complex members share partners with each other.</p>
<hr>
<h2>Step 5 — Annotation features</h2>
<p>Each pair is annotated with:</p>
<ul>
<li><strong>Mitochondrial class</strong> — one of six categories combining the MitoCarta3.0 and Mito-Interacting status of the two genes.</li>
<li><strong>Chromosomal relationship</strong> — same or different chromosome. For same-chromosome pairs, the average distance between the genes is binned as lowest, low, median, high, highest or extreme, relative to the distribution of within-chromosome distances.</li>
<li><strong>Phenotype counts</strong> — BioGRID ORCS and GWAS Catalog associations.</li>
</ul>
<p>Together with the correlation and connectivity variables these give a feature matrix of <strong>20 categorical (binary-encoded) and 16 numerical features</strong> per gene pair.</p>
<hr>
<h2>Step 6 — Modelling (development track)</h2>
<p>Beyond the descriptive scores shown in the interface, the feature matrix supports supervised prediction of whether a pair represents a true interaction.</p>
<p>Using the 24,558 high-confidence positive pairs and a size-matched negative set (49,558 pairs in total, 36 features, 80/20 train/test splits):</p>
<ul>
<li><strong>Lasso</strong> (L1-regularised logistic regression) — identifies which features carry the signal.</li>
<li><strong>Random Forest</strong> — 84% accuracy, ROC-AUC 0.90.</li>
<li><strong>Bayesian latent variable model</strong> — unsupervised inference of interaction likelihood, which both recovers known interactions and assigns high latent scores to a small number of previously unverified pairs.</li>
</ul>
<p>Across models, the Z-scores from the CRISPR screens dominate feature importance, with chromosomal and mitochondrial terms contributing as corrections rather than as primary signal.</p>
<blockquote>
<p>These models are a development track. The scores displayed in the current HIDDENdb interface are the descriptive Z-scores and connectivity counts described in steps 1–4, not model predictions.</p>
</blockquote>
<hr>
<h2>Summary of the pipeline</h2>
<pre><code>dependency profiles (per dataset)
        ↓  Pearson correlation
correlation matrices
        ↓  (x − mean) / sd
Z-scores  ──→  sigma categories  ──→  shared-partner counts
        +
annotation layers (mitochondrial, chromosomal, phenotype)
        ↓
per-pair feature matrix  ──→  interface display  /  predictive models
</code></pre>
<p>See [[Interpreting results]] for how to use these numbers, and [[Data dictionary]] for column-by-column definitions.</p></body></html>