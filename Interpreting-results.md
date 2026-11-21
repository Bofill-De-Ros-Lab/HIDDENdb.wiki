<html><head></head><body><h1>Interpreting results</h1>
<p>How to tell a real co-dependency from an artefact. Read this before acting on a hit.</p>
<hr>
<h2>Confidence by Z-score</h2>

Z-score | Reading
-- | --
> 6 | Very strong. Typically members of the same complex
3.5 – 6 | High confidence. Worth following up
2 – 3.5 | Grey zone. Real signals and noise overlap here; require additional evidence
< 2 | Not interpretable on its own


<p>These are guides, not cut-offs. A Z-score of 3 that reproduces across Achilles, Sanger and shRNA is a better lead than a Z-score of 5 seen only in Achilles.</p>
<p>Benchmarking against OpenCell shows that true interactions become clearly enriched above roughly Z = 3.5, with a grey zone below it where true and false pairs overlap substantially.</p>
<hr>
<h2>The four questions to ask about any hit</h2>
<p><strong>1. Does it reproduce across screens?</strong>
Check the <strong>Achilles vs Sanger</strong> tab. Different sgRNA libraries and largely different cell line panels — a partner in the upper-right quadrant has survived both. Agreement with the shRNA screen is stronger still, since knockdown has an entirely different off-target profile from cutting.</p>
<p><strong>2. Are the two genes on the same chromosome?</strong>
This is the most common false positive in the database. See below.</p>
<p><strong>3. Are both genes mitochondrial?</strong>
Check the <code>MitoCarta3.0 Class</code> column. See below.</p>
<p><strong>4. Do they share partners?</strong>
Point size in the plots, and the <strong>Intersected genes</strong> view on the Network tab. Genes in the same complex share partners with each other. A high-scoring pair with no shared neighbours deserves more scepticism than one embedded in a coherent module.</p>
<hr>
<h2>Known artefacts</h2>
<h3>Chromosomal proximity</h3>
<p><strong>The problem.</strong> Genes close together on the same chromosome show correlated dependency profiles for reasons that have nothing to do with function. Two mechanisms drive this: copy-number variation, where cell lines that have amplified or lost a region show coordinated effects across every gene in it; and collateral damage from Cas9 cutting, where double-strand breaks in amplified regions cause a cutting-toxicity response that scales with copy number.</p>
<p><strong>How to spot it.</strong> Open the <strong>Achilles</strong> tab and look for a spike of high Z-scores concentrated on the query gene's own chromosome. If your top partners are all neighbours of the query gene, the signal is positional.</p>
<p><strong>What to do.</strong> Cross-chromosomal co-dependencies are more reliable. For same-chromosome pairs, require reproduction in the shRNA screen — shRNA does not cut DNA, so it is not subject to this artefact.</p>
<h3>Mitochondrial connectivity</h3>
<p><strong>The problem.</strong> Mitochondrial genes, particularly oxidative phosphorylation components, are tightly co-regulated as a functional block. This is real biology, but it inflates connectivity within mitochondrial modules to the point where almost any two mitochondrial genes appear co-dependent.</p>
<p><strong>How to spot it.</strong> The <code>MitoCarta3.0 Class</code> column. <code>Both_mito</code> pairs should be read with the base rate in mind.</p>
<p><strong>What to do.</strong> A co-dependency between two mitochondrial genes needs more than a high Z-score to be interesting — look for specificity, such as a particular partner standing well above other mitochondrial genes.</p>
<h3>Lineage dominance</h3>
<p><strong>The problem.</strong> The cell line panel is not balanced across tissues. A correlation driven entirely by one over-represented lineage can look like a general relationship.</p>
<p><strong>How to spot it.</strong> Compare the <code>Achilles Z-score</code> with the <code>Clustered Z-score on Achilles</code>. The clustered score groups cell lines before correlating, so a relationship that holds broadly survives it while a lineage-specific one drops.</p>
<p><strong>What to do.</strong> A large gap between the two is informative rather than disqualifying — it may mean the relationship is genuinely context-specific, which can itself be the interesting result.</p>
<hr>
<h2>Interpreting an absence</h2>
<p><strong>A missing co-dependency is not evidence against interaction.</strong> Several mechanisms hide real relationships in pooled screens:</p>
<ul>
<li><strong>Buffering and redundancy.</strong> If a paralog compensates, knocking out either gene alone produces no fitness effect and no detectable profile.</li>
<li><strong>Non-essentiality.</strong> Co-dependency requires a measurable fitness phenotype in some cell lines. Genes with no phenotype anywhere in the panel have flat, uninformative profiles.</li>
<li><strong>Coverage.</strong> The shRNA dataset covers ~7,700 genes; Sanger and Achilles differ in panel composition.</li>
</ul>
<hr>
<h2>Interpreting paralogs</h2>
<p>Co-dependency can distinguish paralogs that biochemical assays treat as interchangeable, and this is one of its more useful properties.</p>
<p>A worked example: ZCCHC7 shows a strong co-dependency with <strong>TENT4B</strong> (Z ≈ 9.8), but no comparable signal with <strong>TENT4A</strong>, its close paralog, despite the two being widely considered functionally equivalent. Similarly, ZCCHC14 shows no co-dependency with TENT4A. The asymmetry suggests specificity in complex composition that is not apparent from in vitro work.</p>
<p>Treat such asymmetries as hypotheses about specificity — but remember the previous section: absence of signal has several possible explanations.</p>
<hr>
<h2>From hit to experiment</h2>
<p>A strong, reproducible co-dependency supports a claim about <em>functional relationship</em>, not about <em>physical binding</em>. Most co-dependencies reflect pathway-level organisation rather than direct contact.</p>
<p>If you want to test for direct interaction, the structural tier is informative: among the highest-scoring co-dependencies, 6.73% have an AlphaFold3 ipTM above 0.8 and 17.21% above 0.6, against 1.84% and 7.89% in the lowest tier — roughly a 3.7-fold and 2.2-fold enrichment. A high-scoring pair with a high ipTM is a reasonable candidate for co-IP or structural work. A high-scoring pair with a low ipTM is more likely a pathway relationship, and better tested functionally.</p>
<hr>
<h2>A reasonable workflow</h2>
<ol>
<li>Query the gene. Note the top 10–20 partners by Achilles Z-score.</li>
<li>Discard or flag same-chromosome partners unless they reproduce in shRNA.</li>
<li>Check the Achilles vs Sanger quadrant; keep the upper right.</li>
<li>Check shared partners on the Network tab with <strong>Intersected genes</strong>.</li>
<li>Ask whether the surviving partners form a coherent module. If several belong to one known complex or pathway, that is your hypothesis.</li>
<li>Check <code>Count – BioGrid ORCS</code> and <code>Count – GWAS</code> for independent phenotypic support.</li>
<li>Decide between a physical test and a functional test based on whether a structural prediction supports direct contact.</li>
</ol></body></html>