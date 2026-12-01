# Protein data overview

An overview of public protein sequence databases: how the large aggregates are
built from one another, how many sequences each collection holds, and how long
those sequences are.

## How the databases relate

![Provenance graph of public protein sequence databases](figures/datasets-graph.png)

Arrows show which resources a database is built from, and dashed arrows are
subset relationships. Node labels give the sequence identity and coverage
thresholds a resource applies before it is redistributed. Box colours give the
protein type. The collections in the column without arrows are not part of any
aggregate shown here. A vector version is in
[`figures/datasets-graph.pdf`](figures/datasets-graph.pdf).

| Abbreviation | Type | Full name | Reference |
| --- | --- | --- | --- |
| EMBL | Mixed | EMBL-Bank / ENA sequence archive | [paper](https://doi.org/10.1093/nar/gkae975) |
| RefSeq | Mixed | NCBI Reference Sequence Database | [paper](https://doi.org/10.1093/nar/gkae1038) |
| Ensembl | Mixed | Ensembl | [paper](https://doi.org/10.1093/nar/gkae1071) |
| UniProtKB | Mixed | UniProt Knowledgebase | [paper](https://doi.org/10.1093/nar/gkae1010) |
| PDB | Mixed | Protein Data Bank | [paper](https://doi.org/10.1093/nar/28.1.235) |
| MODs | Eukaryotic | Model organism databases | [FlyBase](https://doi.org/10.1093/genetics/iyad211), [WormBase](https://doi.org/10.1093/genetics/iyae050), [SGD](https://doi.org/10.1093/genetics/iyae185), [TAIR](https://doi.org/10.1093/genetics/iyae027) |
| IMG/M | Microbial | Integrated Microbial Genomes & Microbiomes | [paper](https://doi.org/10.1093/nar/gkac976) |
| Tara | Mixed | Tara Oceans Ocean Microbial Reference Gene Catalog (OM-RGC) | [paper](https://doi.org/10.1126/science.1261359) |
| UniParc | Mixed | UniProt Archive | [paper](https://doi.org/10.1093/bioinformatics/bth191) |
| TrEMBL | Mixed | UniProtKB/TrEMBL | [paper](https://doi.org/10.1093/nar/24.1.21) |
| Swiss-Prot | Mixed | UniProtKB/Swiss-Prot | [paper](https://doi.org/10.1093/nar/20.suppl.2019) |
| UniRef | Mixed | UniProt Reference Clusters | [paper](https://doi.org/10.1093/bioinformatics/btm098) |
| Metaclust | Microbial | Metaclust clustered metagenomic protein sequence resource | [paper](https://doi.org/10.1038/s41467-018-04964-5) |
| SRC | Microbial | Soil Reference Catalog (PLASS) | [paper](https://doi.org/10.1038/s41592-019-0437-4) |
| MERC | Eukaryotic | Marine Eukaryotic Reference Catalog (PLASS) | [paper](https://doi.org/10.1038/s41592-019-0437-4) |
| BFD | Mixed | Big Fantastic Database | [paper](https://doi.org/10.1038/s41586-021-03819-2) |
| MGnify | Microbial | MGnify microbiome resource | [paper](https://doi.org/10.1093/nar/gkac1080) |
| SPIRE | Microbial | Searchable, Planetary-scale mIcrobiome REsource | [paper](https://doi.org/10.1093/nar/gkad943) |
| Logan-H | Mixed | Logan planetary-scale assembly of the Sequence Read Archive, human-associated accessions: unclustered protein calls | [paper](https://doi.org/10.1101/2024.07.30.605881) |
| Logan-NH | Mixed | Logan, non-human-associated accessions: unclustered protein calls | [paper](https://doi.org/10.1101/2024.07.30.605881) |
| SMAG | Mixed | Single-cell and metagenome-assembled genomes from sunlit-ocean eukaryotic plankton | [paper](https://doi.org/10.1016/j.xgen.2022.100123) |
| MetaEuk | Eukaryotic | MetaEuk | [paper](https://doi.org/10.1186/s40168-020-00808-x) |
| TOPAZ | Eukaryotic | Tara Oceans Particle-Associated MAGs | [paper](https://doi.org/10.1128/mbio.01676-23) |
| MGV | Viral | Metagenomic Gut Virus catalogue | [paper](https://doi.org/10.1038/s41564-021-00928-6) |
| GPD | Viral | Gut Phage Database | [paper](https://doi.org/10.1016/j.cell.2021.01.029) |
| CFDB | Mixed | ColabFold environmental sequence database | [paper](https://doi.org/10.1038/s41592-022-01488-1) |
| MarFERReT | Eukaryotic | Marine Functional EukaRyotic Reference Taxa | [paper](https://doi.org/10.1038/s41597-023-02842-4) |
| EukZoo | Eukaryotic | Aquatic protistan protein database for meta-omics studies | [paper](https://doi.org/10.5281/ZENODO.1476236) |

## Sequence lengths

The length distributions come from an exact census of sixteen of these
collections, one count per observed length, so the curves and quantiles are not
estimated from a sample. Lengths are counted on the sequences as distributed, so
a trailing stop character counts as a residue.

![Length distribution of the seven largest databases](figures/length-largest.png)

![Length distribution per database](figures/length-histograms.png)

[`notebooks/length_histograms.ipynb`](notebooks/length_histograms.ipynb) has
these plots, an overlay of all sixteen databases and the per-database
statistics.

## Sources

Sequence and residue counts are measured over the files obtained from each
source. The databases overlap, so the
counts must not be summed into one total. For a versioned resource the date is
that of the release used; for a continuously updated one it is the date the
files were obtained.

| Source | Type | Sequences (M) | Residues (G) | Median length | Release or access date | Licence or terms | Download |
| --- | --- | ---: | ---: | ---: | --- | --- | --- |
| Logan-NH | Mixed | 109,375 | 14,746.4 | 88 | 2026-07-29 | [NCBI and NIH data-sharing policies](https://registry.opendata.aws/pasteur-logan/) | [link](https://github.com/IndexThePlanet/Logan/blob/main/Proteins.md) |
| SPIRE | Microbial | 40,745 | 6,534.7 | 123 | 2023-09 | [CC BY-SA 4.0](https://spire.embl.de/downloads) | [link](https://spire.embl.de/downloads) |
| Logan-H | Mixed | 31,257 | 2,974.8 | 74 | 2026-07-29 | [NCBI and NIH data-sharing policies](https://registry.opendata.aws/pasteur-logan/) | [link](https://github.com/IndexThePlanet/Logan/blob/main/Proteins.md) |
| MGnify | Microbial | 5,740 | 1,070.9 | 158 | 2026-07-13 | [CC0 1.0](https://ftp.ebi.ac.uk/pub/databases/metagenomics/peptide_database/2026_07/LICENSE) | [link](https://ftp.ebi.ac.uk/pub/databases/metagenomics/peptide_database/current_release/) |
| PLASS SRC | Microbial | 2,023 | 328.8 | 134 | 2018-08-06 | [CC BY 4.0](https://doi.org/10.1038/s41592-019-0437-4) | [link](https://wwwuser.gwdguser.de/~compbiol/plass/current_release/) |
| UniParc | Mixed | 1,129 | 422.0 | 286 | 2026-09-02 | [CC BY 4.0](https://www.uniprot.org/help/license) | [link](https://ftp.expasy.org/databases/uniprot/current_release/uniparc/) |
| Metaclust NR | Microbial | 896 | 122.7 | 88 | 2018-06-22 | [CC BY-NC-SA 4.0](https://metaclust.mmseqs.org/) | [link](https://metaclust.mmseqs.com/current_release/) |
| MGnify Genomes | Microbial | 308 | 104.1 | 287 | 2026-09-15 | [CC BY 4.0](https://www.ebi.ac.uk/about/terms-of-use/) | [link](https://ftp.ebi.ac.uk/pub/databases/metagenomics/mgnify_genomes/) |
| PLASS MERC | Eukaryotic | 292 | 57.2 | 146 | 2018-08-06 | [CC BY 4.0](https://doi.org/10.1038/s41592-019-0437-4) | [link](https://wwwuser.gwdguser.de/~compbiol/plass/current_release/) |
| MarFERReT | Eukaryotic | 28 | 7.8 | 200 | 2024-01-22 | [CC BY 4.0](https://doi.org/10.5281/zenodo.10553848) | [link](https://zenodo.org/records/10170983) |
| MGV | Viral | 12 | 2.7 | 146 | 2021-06-24 | [No restrictions](https://portal.nersc.gov/MGV/README.txt) | [link](https://portal.nersc.gov/MGV/) |
| EukZoo | Eukaryotic | 11 | 3.2 | 223 | 2018-10-31 | [CC BY 4.0](https://doi.org/10.5281/zenodo.1476236) | [link](https://zenodo.org/records/1476236) |
| SMAG | Mixed | 10 | 3.4 | 221 | 2023-08-08 | [CC BY 4.0](https://zenodo.org/records/8223844) | [link](https://www.genoscope.cns.fr/tara/localdata/data/SMAGs-v1/) |
| TOPAZ | Eukaryotic | 9 | 3.5 | 308 | 2023-11-10 | [CC BY 4.0](https://doi.org/10.1128/mbio.01676-23) | [link](https://osf.io/gm564/) |
| GPD | Viral | 8 | 1.6 | 140 | 2021-02-18 | [CC BY 4.0](https://www.sciencedirect.com/science/article/pii/S0092867421000726) | [link](https://ftp.ebi.ac.uk/pub/databases/metagenomics/genome_sets/gut_phage_database/) |
| MetaEuk | Eukaryotic | 6 | 1.6 | 143 | 2019-11-01 | [CC BY-SA 4.0](https://wwwuser.gwdguser.de/~compbiol/metaeuk/) | [link](https://wwwuser.gwdg.de/~compbiol/metaeuk/2019_11/) |

## Licence

The contents of this repository are released under the [MIT License](LICENSE).
The databases themselves stay under their own terms, listed in the table above.
