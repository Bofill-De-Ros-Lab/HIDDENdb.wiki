# Welcome to the HIDDENdb wiki!

The application consists of six functional tabs: five dedicated to single-gene query analyses and one devoted to visualizing the most probable gene interaction network.

## Gene Query Framework
Users initiate analysis by selecting a gene of interest from a dropdown menu (Select Gene). The platform then retrieves all interacting genes, referred to as Evaluated Genes, which are assessed in relation to the selected gene.

### Gene Dependency Scores

To quantify genetic dependencies, we integrated multiple large-scale functional genomics datasets:

**Achilles Z-score:** Z-score values computed for the selected gene and each evaluated gene using gene dependency data from the Achilles 2020 Q4 dataset (DepMap).

**Sanger Z-score:** Z-score values calculated using gene dependency data from the Sanger dataset (DepMap).

**Clustered Z-score (Achilles):** Z-scores derived from clustered cell line data in DepMap. Median dependency values per cluster were used to calculate gene-level Z-scores.

**shRNA Z-score:** Z-score values computed from shRNA-based gene dependency screens. These scores assess the impact of gene knockdown on cell viability or phenotype. shRNAs target specific mRNA transcripts for degradation, thereby reducing protein expression and influencing cellular function.

## Gene Phenotype Association Metrics

To further support functional interpretation, we incorporated gene–phenotype association indicators:

**Count–BioGrid ORCS:** The number of times a given gene pair is observed under the same phenotype association in the BioGrid ORCS dataset.

**Count–GWAS:** The number of times a gene pair is reported under the same phenotype association in genome-wide association study (GWAS) datasets.

These metrics provide complementary evidence for shared biological roles or disease associations.

Mitochondrial Localization Classification

To contextualize interactions within mitochondrial biology, we integrated curated annotations from the MitoCarta3.0 database and Maestro rankings (Rath et al., 2020). Each gene pair, consisting of a selected gene and an evaluated gene, was classified into one of six mitochondrial localization categories:

Both genes belong to the MitoCarta3.0 category (Both_mito).
Both genes are classified as Mito-Interacting (Both_mitointer).
One gene belongs to MitoCarta3.0 and the other is Mito-Interacting (Mito_mitointer).
One gene is Mito-Interacting and the other is non-MitoCarta (Mitointer_nonmito).
One gene belongs to MitoCarta3.0 and the other is non-MitoCarta (Mito_nonmito).
Both genes are non-MitoCarta (Both_nonmito).


Direction - Achilles Z-score : Users can filter results based on the Direction of the Achilles Z-score, selecting positive values, negative values, or both.

To indicate support from external datasets, interaction evidence is annotated as follows:
OC: Interaction represented in the OpenCell dataset.
NOC: Interaction not represented in the OpenCell dataset.
BG: Interaction represented in the BioGrid dataset.
NBG: Interaction not represented in the BioGrid dataset.
