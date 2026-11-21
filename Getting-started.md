<html><head></head><body><h1>Getting started</h1>
<p>A five-minute walkthrough using a real query. No installation is required — HIDDENdb runs in the browser at https://bofillderoslab.shinyapps.io/hiddendb/</p>
<blockquote>
<p><strong>First load may take 20–40 seconds.</strong> The app sleeps when idle and has to wake up. If the page looks blank, wait rather than reloading.</p>
</blockquote>
<hr>
<h2>1. Pick a gene</h2>
<p>In the left sidebar, open <strong>Select Gene</strong> and start typing a HGNC symbol. The list filters as you type.</p>
<p>For this walkthrough, select <strong>ZCCHC7</strong>.</p>
<p>The <strong>Chromosome</strong> label beside the selector updates to <code>chr9</code>, confirming the query gene has been registered. The tables and plots take a few seconds to recompute after you change gene — if the panel heading still names the previous gene, the query is still running.</p>
<h2>2. Read the Summary table</h2>
<p>The <strong>Summary</strong> tab lists every evaluated gene ranked by its relationship to your query gene, with one row per partner:</p>

Column | What it tells you
-- | --
Evaluated Gene | The candidate partner
Achilles Z-score | Co-dependency strength in the Achilles CRISPR screen
Sanger Z-score | The same, in the independent Sanger CRISPR screen
Clustered Z-score on Achilles | Computed on cell lines grouped into clusters rather than individually
Count – BioGrid ORCS | Number of CRISPR screen phenotypes recorded for that gene
Count – GWAS | Number of GWAS Catalog phenotype associations
MitoCarta3.0 Class | Mitochondrial localisation category of the gene pair


<p>For ZCCHC7 the top rows are <strong>TENT4B</strong> (9.81), <strong>C1D</strong> (5.22), <strong>C18orf21</strong> (4.75), <strong>DDX21</strong> (4.66) and <strong>EXOSC1</strong> (4.58).</p>
<p>Sort by any column with the arrows in the header, change page size with <strong>Show N entries</strong>, and search within the result with the <strong>Search</strong> box — useful when you have a specific candidate in mind and want its score rather than the top of the list.</p>
<h2>3. Check reproducibility</h2>
<p>A high score in one screen is a lead. A high score in two independent screens is a result.</p>
<p>Open <strong>Achilles vs Sanger</strong>. Each point is a candidate partner, positioned by its Z-score in each screen. Partners in the <strong>upper-right quadrant</strong> score positively in both and are the most robust.</p>
<p>Scores do not have the same scale in the two screens — Sanger has fewer cell lines (324 versus 800), so its Z-scores are compressed. Judge by quadrant and rank, not by absolute agreement.</p>
<h2>4. Look at the chromosomal distribution</h2>
<p>Open the <strong>Achilles</strong> tab. Every evaluated gene is plotted by chromosome, with its Z-score on the y-axis.</p>
<p>Two things to read here:</p>
<ul>
<li><strong>Where the outliers sit.</strong> A single high point on a distant chromosome, as TENT4B is for ZCCHC7, is the clean case.</li>
<li><strong>Whether there is a spike on the query gene's own chromosome.</strong> A cluster of high scores concentrated on the query gene's chromosome usually reflects a copy-number or proximity artefact rather than biology. See [[Interpreting results]].</li>
</ul>
<p>Point size reflects how many partners the two genes share — a large point is embedded in a shared network, not an isolated pair. Colour indicates whether the pair has prior support in BioGRID.</p>
<p>Equivalent plots for the other screens are on the <strong>Sanger</strong> and <strong>shRNA</strong> tabs.</p>
<h2>5. Explore the local network</h2>
<p>Open the <strong>Network</strong> tab to see first-degree neighbours and shared partners as a graph. The controls let you set:</p>
<ul>
<li><strong>Number of top evaluated genes to display</strong> — start low (15–30) and increase. Large values produce hairballs.</li>
<li><strong>Minimum |Achilles Z-score|</strong> — the inclusion threshold for edges. The default of 2 is permissive; 3 or above gives a cleaner graph.</li>
<li><strong>Show evaluated genes</strong> — restrict to partners shared by both selected genes (<em>Intersected</em>), to those unique to one (<em>Non-intersected</em>), or show <em>All</em>.</li>
<li><strong>Show nodes by Achilles Z-score sign</strong> — positive co-dependencies, negative, or both.</li>
</ul>
<blockquote>
<p>The Network tab has <strong>its own gene selectors</strong> (Gene 1 and Gene 2), independent of the sidebar selector used by the other tabs. Set them explicitly on this tab.</p>
</blockquote>
<h2>6. Export</h2>
<p>The <strong>Download</strong> button in the sidebar exports the current table as a file for downstream analysis. Plots can be saved from the plot toolbar.</p>
<hr>
<h2>Next steps</h2>
<ul>
<li>[[Interface guide]] — every control and plot element in detail</li>
<li>[[Interpreting results]] — how to tell a real hit from an artefact</li>
<li>[[Data sources]] — what is actually behind the numbers</li>
</ul></body></html>