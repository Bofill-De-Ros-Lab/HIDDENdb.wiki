---

## Citing HIDDENdb

If HIDDENdb contributes to published work, please cite the preprint:

> De Silva, I., Bandu, S.P., Kidmose, R.T., Maseras, G.T., Bataillon, T., Bofill-De Ros, X. HIDDENdb: Co-dependency database reveals a plethora of genetic and protein interactions.

*(Update with DOI and year on posting.)*

Please also cite the primary data sources your result depends on — a co-dependency score is derived from them:

- **Achilles / DepMap** — Tsherniak et al. (2017) *Cell* 170, 564–576; Dempster et al. (2019) *Nat Commun* 10, 5817
- **Sanger CRISPR** — Behan et al. (2019); Pacini et al. (2021) *Nat Commun* 12, 1661
- **BioGRID** — Stark et al. (2006) *Nucleic Acids Res* 34, D535
- **GWAS Catalog** — Cerezo et al. (2025) *Nucleic Acids Res* 53, D998
- **MitoCarta3.0** — Rath et al. (2021) *Nucleic Acids Res* 49, D1541
- **OpenCell** — Cho et al. (2022) *Science* 375, eabi6983
- **AlphaFold3** — Abramson et al. (2024) *Nature* 630, 493

## Reporting a result

State the query gene, the partner, the score and its source dataset, and whether it reproduced:

> TENT4B was identified as the top co-dependent partner of ZCCHC7 (HIDDENdb, Achilles 20Q4, Z = 9.8), with concordant signal in the Sanger CRISPR dataset.

Give the HIDDENdb version or access date, since the underlying releases are fixed but the resource may be updated.

---

## Links

| | |
|---|---|
| Application | https://bofillderoslab.shinyapps.io/hiddendb/ |
| Source code | https://github.com/Bofill-De-Ros-Lab/HIDDENdb |
| Issues | https://github.com/Bofill-De-Ros-Lab/HIDDENdb/issues |
| Lab website | https://www.drug.ku.dk/RNAtx |

## Contact

Correspondence: Xavier Bofill-De Ros — xavier.bofill@sund.ku.dk

For bugs, unexpected results or feature requests, please open a GitHub issue rather than emailing, so that the answer is visible to other users.

---

## Development team

HIDDENdb was developed by Iresha De Silva, Shantha Pathma Bandu, Rune T. Kidmose, Genona T. Maseras, Thomas Bataillon and Xavier Bofill-De Ros, at the Department of Molecular Biology and Genetics and the Bioinformatics Research Centre (BiRC), Aarhus University, and the Department of Drug Design and Pharmacology, University of Copenhagen.

## Funding

Lundbeck Foundation (R368-2021-428) and Direktør Michael Hermann Nielsens mindelegat (2024-0093141). I.D.S. was supported by the Ranganatha Rajagopal Scholarship. Computation was carried out on the EMCC cluster (https://emcc.au.dk).

## Licence

See the LICENSE file in the source repository.
