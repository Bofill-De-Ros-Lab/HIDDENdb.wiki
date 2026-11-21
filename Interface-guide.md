<html><head></head><body><h1>Interface guide</h1>
<p>HIDDENdb is organised as a persistent sidebar plus six tabs. This page documents each one.</p>
<hr>
<h2>Sidebar</h2>
<p>Present on all tabs except <strong>Network</strong>, which has its own controls.</p>
<p><strong>Select Gene</strong> — a searchable dropdown of all genes in the Achilles dataset. Type to filter; the selection drives every tab.</p>
<p><strong>Chromosome</strong> — read-only, shows the chromosome of the selected gene. Use it as a confirmation that your selection has registered, and to recognise same-chromosome artefacts in the plots.</p>
<p><strong>Direction – Achilles Z-score</strong> — filters which partners are shown:</p>

Option | Shows | Interpretation
-- | -- | --
Both | All partners | Default
Positive | Positive Z-scores only | Genes required together — the usual case for complex members and pathway partners
Negative | Negative Z-scores only | Anti-correlated dependency — one gene becomes more essential when the other is not, as in synthetic-lethal or buffering relationships


<p><strong>Reading the graph</strong> — node colour denotes the direction of the dependency effect; edges represent co-dependency relationships passing your threshold. Use <strong>Select by id</strong> to locate a specific gene in a dense graph.</p>
<p><strong>Practical settings.</strong> The defaults (15 genes, |Z| ≥ 2) are deliberately permissive. For a figure-quality network, raise the threshold to 3 or above and keep the node count at 20–40. <em>Intersected genes</em> is the most informative mode when you are asking whether two genes sit in the same complex: the shared partners are the evidence.</p>
<blockquote>
<p>The Network tab's Gene 1 and Gene 2 selectors are independent of the sidebar <strong>Select Gene</strong>. Changing the sidebar gene does not change the network.</p>
</blockquote>
<hr>
<h2>Exporting</h2>
<ul>
<li><strong>Tables</strong> — the sidebar <strong>Download</strong> button exports the current table, respecting active filters.</li>
<li><strong>Plots</strong> — use the plot toolbar (appears on hover) to save a static image.</li>
<li><strong>Networks</strong> — export from the graph's own controls.</li>
</ul>
<p>For large-scale or programmatic use, work from the source repository rather than scraping the interface: https://github.com/Bofill-De-Ros-Lab/HIDDENdb</p></body></html>