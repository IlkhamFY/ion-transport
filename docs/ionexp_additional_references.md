# Additional references for the IONexp manuscript

Thirty-one works for the IONexp data paper and the universal-potential benchmark that uses it. Gurwell et al. are one work with two verified records: the J. Mater. Chem. A article and the ChemRxiv preprint of the same manuscript. Every other numbered item is one work and one DOI.

Verification was done on 18 December 2026 against the Crossref works API (`https://api.crossref.org/works/<DOI>`) or, for the two preprints Crossref does not carry, against the OpenAlex works API. Author order and spelling follow that record. Accents are ASCII BibTeX escapes. Journal abbreviations are ACS-style. Volume, issue, and page or article number are the Crossref fields, except that UMA's volume 38 is the trailing number in the Crossref container title `Advances in Neural Information Processing Systems 38` (the volume field itself is empty). No page number in this file was guessed. Preprints are labeled as preprints.

The byline of the OMat24 paper is Luis Barros-Luque on both Crossref and the Nature Computational Science page. A Zenodo record cited inside that paper uses the spelling Barroso-Luque. The BibTeX below follows the article byline.

Paste sentences are written to drop into a manuscript. They cite the paper. They are not praise.

## Index

| # | Pillar | Work | Year | DOI |
|---:|---|---|---:|---|
| 1 | 1 | OBELiX | 2026 | `10.1039/d5dd00441a` |
| 2 | 1 | McHaffie structure-conductivity database | 2025 | `10.1039/d5dd00052a` |
| 3 | 1 | Liverpool ionics dataset | 2023 | `10.1038/s41524-022-00951-z` |
| 4 | 1 | Laskowski semi-supervised screen | 2023 | `10.1039/d2ee03499a` |
| 5 | 1 | Materials Project | 2013 | `10.1063/1.4812323` |
| 6 | 1 | Matbench | 2020 | `10.1038/s41524-020-00406-3` |
| 7 | 2 | Gurwell uMLIP NMR benchmark | 2026 | `10.1039/d6ta03615e` |
| 8 | 2 | MACE-MP-0 | 2025 | `10.1063/5.0297006` |
| 9 | 2 | CHGNet | 2023 | `10.1038/s42256-023-00716-3` |
| 10 | 2 | M3GNet | 2022 | `10.1038/s43588-022-00349-3` |
| 11 | 2 | SevenNet | 2024 | `10.1021/acs.jctc.4c00190` |
| 12 | 2 | MatterSim | 2024 | `10.48550/arxiv.2405.04967` |
| 13 | 2 | Orb | 2024 | `10.48550/arxiv.2410.22570` |
| 14 | 2 | UMA | 2025 | `10.52202/085713-4310` |
| 15 | 2 | OMat24 | 2026 | `10.1038/s43588-026-00996-w` |
| 16 | 2 | Du uMLIP screen on solid electrolytes | 2025 | `10.1021/acsmaterialslett.5c00336` |
| 17 | 2 | Duangdangchote transferability | 2024 | `10.1039/d4dd00140k` |
| 18 | 2 | Dembitskiy migration-barrier benchmark | 2025 | `10.1038/s41524-025-01571-z` |
| 19 | 3 | Famprikis review | 2019 | `10.1038/s41563-019-0431-3` |
| 20 | 3 | Bachman review | 2016 | `10.1021/acs.chemrev.5b00563` |
| 21 | 3 | Kamaya LGPS | 2011 | `10.1038/nmat3066` |
| 22 | 3 | Murugan LLZO | 2007 | `10.1002/anie.200701144` |
| 23 | 3 | Deiseroth argyrodites | 2008 | `10.1002/anie.200703900` |
| 24 | 3 | He, Zhu, and Mo concerted diffusion | 2017 | `10.1038/ncomms15893` |
| 25 | 3 | Marcolongo and Marzari, Nernst-Einstein | 2017 | `10.1103/PhysRevMaterials.1.025402` |
| 26 | 3 | Indris single-crystal NMR and conductivity | 2012 | `10.1021/jp3042928` |
| 27 | 3 | Ou grain boundaries in Li6PS5Cl | 2024 | `10.1103/PhysRevMaterials.8.115407` |
| 28 | 4 | FAIR principles | 2016 | `10.1038/sdata.2016.18` |
| 29 | 4 | ChemDataExtractor | 2016 | `10.1021/acs.jcim.6b00207` |
| 30 | 4 | Polak and Morgan extraction accuracy | 2024 | `10.1038/s41467-024-45914-8` |
| 31 | 4 | Vakal and Laar dataset audit | 2026 | `10.26434/chemrxiv.15012245/v1` |

## Pillar 1. Close experimental electrolyte datasets and benchmarks

### 1. OBELiX

**Cite in:** Related experimental datasets.

**Why this belongs:** OBELiX is the closest lithium-only crystal-and-conductivity table, and it is the baseline IONexp has to beat on structure rather than on row count. Therrien et al. attach a room-temperature conductivity to a space group and, where they can, a CIF. IONexp has the method split OBELiX does not have, and it does not have those CIFs.

**Paste:** OBELiX collects 599 lithium solid electrolytes with a measured room-temperature ionic conductivity, a space group and lattice parameters, and a CIF for 321 of the structures.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1039/d5dd00441a`. Type `journal-article`. Container: Digital Discovery. Volume 5, issue 2, pages 910-918. Issued date-parts [2026]. Authors on the record: 13.

```bibtex
@article{therrien2026obelix,
  author = {F{\'e}lix Therrien and Jamal Abou Haibeh and Divya Sharma and Rhiannon Hendley and Leah Wairimu Mungai and Sun Sun and Alain Tchagang and Jiang Su and Samuel Huberman and Yoshua Bengio and Hongyu Guo and Alex Hern{\'a}ndez-Garc{\'i}a and Homin Shin},
  title = {{OBELiX: a curated dataset of crystal structures and experimentally measured ionic conductivities for lithium solid-state electrolytes}},
  journal = {Digital Discovery},
  year = {2026},
  volume = {5},
  number = {2},
  pages = {910--918},
  doi = {10.1039/d5dd00441a},
}
```

### 2. McHaffie structure-conductivity database

**Cite in:** Related experimental datasets.

**Why this belongs:** McHaffie et al. are the strict EIS-plus-ICSD design: one conductivity family, structures matched to the measurement, duplicates collapsed to a median. IONexp's sigma_total column is the loose version of that design. The manuscript should say where it refuses their extrapolation-to-room-temperature step, because IONexp often stores the reported temperature instead, and often stores none on Ea.

**Paste:** McHaffie et al. paired EIS ionic conductivities with ICSD structures for 548 lithium compounds, taking the median when several reports mapped to one structure.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1039/d5dd00052a`. Type `journal-article`. Container: Digital Discovery. Volume 4, issue 6, pages 1518-1533. Issued date-parts [2025]. Authors on the record: 5.

```bibtex
@article{mchaffie2025classification,
  author = {Daniel B. McHaffie and Zachery W. B. Iton and Jadon M. Bienz and Forrest A. L. Laskowski and Kimberly A. See},
  title = {{Classification of (dis)ordered structures as superionic lithium conductors with an experimental structure-conductivity database}},
  journal = {Digital Discovery},
  year = {2025},
  volume = {4},
  number = {6},
  pages = {1518--1533},
  doi = {10.1039/d5dd00052a},
}
```

### 3. Liverpool ionics dataset

**Cite in:** Related experimental datasets.

**Why this belongs:** Hargreaves et al. are the expert-curated lithium conductivity set that OBELiX and the release checklist both treat as a parent. They record temperature and an expert family, and they mix bulk and total conductivity because the source papers do. That mixture is the explicit reason IONexp keeps sigma_total, sigma_bulk, and sigma_gb apart. Their academic-use licence is also why those rows were not copied into the CC BY file.

**Paste:** Hargreaves et al. released 820 lithium-electrolyte conductivities from 214 sources, each with a composition, a temperature between 5 and 873 C, and an expert structural family, and they identified 403 unique compositions with a near-room-temperature value.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s41524-022-00951-z`. Type `journal-article`. Container: npj Computational Materials. Volume 9, issue 1, pages 9. Issued date-parts [2023, 1, 16]. Authors on the record: 32.

```bibtex
@article{hargreaves2023database,
  author = {Cameron J. Hargreaves and Michael W. Gaultois and Luke M. Daniels and Emma J. Watts and Vitaliy A. Kurlin and Michael Moran and Yun Dang and Rhun Morris and Alexandra Morscher and Kate Thompson and Matthew A. Wright and Beluvalli-Eshwarappa Prasad and Fr{\'e}d{\'e}ric Blanc and Chris M. Collins and Catriona A. Crawford and Benjamin B. Duff and Jae Evans and Jacinthe Gamon and Guopeng Han and Bernhard T. Leube and Hongjun Niu and Arnaud J. Perez and Aris Robinson and Oliver Rogan and Paul M. Sharp and Elvis Shoko and Manel Sonni and William J. Thomas and Andrij Vasylenko and Lu Wang and Matthew J. Rosseinsky and Matthew S. Dyer},
  title = {{A database of experimentally measured lithium solid electrolyte conductivities evaluated with machine learning}},
  journal = {npj Comput. Mater.},
  year = {2023},
  volume = {9},
  number = {1},
  pages = {9},
  doi = {10.1038/s41524-022-00951-z},
}
```

### 4. Laskowski semi-supervised screen

**Cite in:** Related experimental datasets.

**Why this belongs:** The 2023 Energy & Environmental Science paper is the citable Laskowski record. OBELiX builds on a Laskowski compilation and reports that most of its overlap with McHaffie is also in that compilation. The IONexp release checklist names the compilation as excluded. Cite the paper for the scientific program, and do not invent a row count the repository does not contain.

**Paste:** Laskowski, McHaffie, and See used experimental lithium conductivities as labels in a semi-supervised screen of lithium-containing crystal structures.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1039/d2ee03499a`. Type `journal-article`. Container: Energy &amp; Environmental Science. Volume 16, issue 3, pages 1264-1276. Issued date-parts [2023]. Authors on the record: 3.

```bibtex
@article{laskowski2023identification,
  author = {Forrest A. L. Laskowski and Daniel B. McHaffie and Kimberly A. See},
  title = {{Identification of potential solid-state Li-ion conductors with semi-supervised learning}},
  journal = {Energy Environ. Sci.},
  year = {2023},
  volume = {16},
  number = {3},
  pages = {1264--1276},
  doi = {10.1039/d2ee03499a},
}
```

### 5. Materials Project

**Cite in:** Structures and identifiers.

**Why this belongs:** The structure identifier on 1,505 of the 1,541 linked lithium and sodium rows is a Materials Project id. Jain et al. are the citation for that identifier. A parent mp- id is still their structure, not a measured CIF, which is the caveat the benchmark section has to repeat.

**Paste:** Structure links in the lithium and sodium table use Materials Project identifiers as defined by Jain et al.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1063/1.4812323`. Type `journal-article`. Container: APL Materials. Volume 1, issue 1, pages 011002. Issued date-parts [2013, 7, 1]. Authors on the record: 11.

```bibtex
@article{jain2013materials,
  author = {Anubhav Jain and Shyue Ping Ong and Geoffroy Hautier and Wei Chen and William Davidson Richards and Stephen Dacek and Shreyas Cholia and Dan Gunter and David Skinner and Gerbrand Ceder and Kristin A. Persson},
  title = {{Commentary: The Materials Project: A materials genome approach to accelerating materials innovation}},
  journal = {APL Mater.},
  year = {2013},
  volume = {1},
  number = {1},
  pages = {011002},
  doi = {10.1063/1.4812323},
}
```

### 6. Matbench

**Cite in:** Benchmarks that do not yet include ion transport.

**Why this belongs:** Readers will ask for a Matbench number. Dunn et al. defined the community test set for materials property prediction, and that test set does not contain ionic conductivity, activation energy, or diffusivity. Citing it makes the absence explicit, so a transport leaderboard is not quietly compared with formation-energy MAEs.

**Paste:** Dunn et al. defined the Matbench test set for materials property prediction. Ionic conductivity and activation energy are not tasks in that test set, so a transport score needs its own experimental target.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s41524-020-00406-3`. Type `journal-article`. Container: npj Computational Materials. Volume 6, issue 1, pages 138. Issued date-parts [2020, 9, 15]. Authors on the record: 5.

```bibtex
@article{dunn2020matbench,
  author = {Alexander Dunn and Qi Wang and Alex Ganose and Daniel Dopp and Anubhav Jain},
  title = {{Benchmarking materials property prediction methods: the Matbench test set and Automatminer reference algorithm}},
  journal = {npj Comput. Mater.},
  year = {2020},
  volume = {6},
  number = {1},
  pages = {138},
  doi = {10.1038/s41524-020-00406-3},
}
```

## Pillar 2. uMLIPs and molecular-dynamics benchmarks for ionic transport

### 7. Gurwell uMLIP NMR benchmark

**Cite in:** uMLIP transport benchmarks.

**Why this belongs:** This is the experimental protocol IONexp is built to extend: universal potentials, Arrhenius slopes from molecular dynamics, and 7Li PFG-NMR as the target, with LAGP failing for every potential they tried and LGPS and LSnPS much closer. Cite the J. Mater. Chem. A version of record. The ChemRxiv deposit is the same manuscript and is the DOI the collaboration has been using.

**Paste:** Gurwell et al. benchmarked 18 universal potentials from the CHGNet, M3GNet, MACE, and ORB families against 7Li PFG-NMR activation energies for LAGP, LGPS, and LSnPS, and found the diffusion error to be strongly system dependent.

**Verification, record 1 (`10.1039/d6ta03615e`):** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1039/d6ta03615e`. Type `journal-article`. Container: Journal of Materials Chemistry A. Volume 14, issue 75, pages 50300-50317. Issued date-parts [2026]. Authors on the record: 6.

```bibtex
@article{gurwell2026validation,
  author = {Cameron A. Gurwell and Taiana L. E. Pereira and Mengyang Cui and Carlos A. Martins Junior and Gillian R. Goward and Rodrigo A. Vargas-Hern{\'a}ndez},
  title = {{Experimental validation of universal machine learning interatomic potentials for lithium-ion dynamics in solid electrolytes via $^{7}$Li NMR}},
  journal = {J. Mater. Chem. A},
  year = {2026},
  volume = {14},
  number = {75},
  pages = {50300--50317},
  doi = {10.1039/d6ta03615e},
}
```

**Verification, record 2 (`10.26434/chemrxiv.15002480/v1`):** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.26434/chemrxiv.15002480/v1`. Type `posted-content`. Container: (none). Volume None, issue None, pages None. Issued date-parts [2026, 4, 28]. Authors on the record: 6.

```bibtex
@misc{gurwell2026validation_preprint,
  author = {Cameron A. Gurwell and Taiana L. E. Pereira and Mengyang Cui and Carlos A. Martins Junior and Gillian R. Goward and Rodrigo A. Vargas-Hern{\'a}ndez},
  title = {{Experimental Validation of Universal Machine Learning Interatomic Potentials for Lithium-Ion Dynamics in Solid Electrolytes via $^{7}$Li NMR}},
  publisher = {ChemRxiv},
  year = {2026},
  month = {apr},
  doi = {10.26434/chemrxiv.15002480/v1},
  note = {Preprint, 28 April 2026. Not peer reviewed. Version of record: 10.1039/d6ta03615e.},
}
```

### 8. MACE-MP-0

**Cite in:** uMLIP potentials.

**Why this belongs:** MACE-MP-0 is the foundation checkpoint behind the MACE family in the Gurwell benchmark, including the later MACE-MPA models that did best on their disordered electrolytes. The manuscript should cite the version of record rather than only the 2024 preprint.

**Paste:** Batatia et al. introduced MACE-MP-0, a general-purpose equivariant potential trained on a public materials dataset and intended as a starting model for molecular dynamics across chemistries.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1063/5.0297006`. Type `journal-article`. Container: The Journal of Chemical Physics. Volume 163, issue 18, pages 184110. Issued date-parts [2025, 11, 13]. Authors on the record: 88.

```bibtex
@article{batatia2025foundation,
  author = {Ilyes Batatia and Philipp Benner and Yuan Chiang and Alin M. Elena and D{\'a}vid P. Kov{\'a}cs and Janosh Riebesell and Xavier R. Advincula and Mark Asta and Matthew Avaylon and William J. Baldwin and Fabian Berger and Noam Bernstein and Arghya Bhowmik and Filippo Bigi and Samuel M. Blau and Vlad C{\u{a}}rare and Michele Ceriotti and Sanggyu Chong and James P. Darby and Sandip De and Flaviano Della Pia and Volker L. Deringer and Rokas Elijo{\v{s}}ius and Zakariya El-Machachi and Edvin Fako and Fabio Falcioni and Andrea C. Ferrari and John L. A. Gardner and Miko{\l}aj J. Gawkowski and Annalena Genreith-Schriever and Janine George and Rhys E. A. Goodall and Jonas Grandel and Clare P. Grey and Petr Grigorev and Shuang Han and Will Handley and Hendrik H. Heenen and Kersti Hermansson and Cheuk Hin Ho and Stephan Hofmann and Christian Holm and Jad Jaafar and Konstantin S. Jakob and Hyunwook Jung and Venkat Kapil and Aaron D. Kaplan and Nima Karimitari and James R. Kermode and Panagiotis Kourtis and Namu Kroupa and Jolla Kullgren and Matthew C. Kuner and Domantas Kuryla and Guoda Liepuoniute and Chen Lin and Johannes T. Margraf and Ioan-Bogdan Magd{\u{a}}u and Angelos Michaelides and J. Harry Moore and Aakash A. Naik and Samuel P. Niblett and Sam Walton Norwood and Niamh O'Neill and Christoph Ortner and Kristin A. Persson and Karsten Reuter and Andrew S. Rosen and Louise A. M. Rosset and Lars L. Schaaf and Christoph Schran and Benjamin X. Shi and Eric Sivonxay and Tam{\'a}s K. Stenczel and Christopher Sutton and Viktor Svahn and Thomas D. Swinburne and Jules Tilly and Cas van der Oord and Santiago Vargas and Eszter Varga-Umbrich and Tejs Vegge and Martin Vondr{\'a}k and Yangshuai Wang and William C. Witt and Thomas Wolf and Fabian Zills and G{\'a}bor Cs{\'a}nyi},
  title = {{A foundation model for atomistic materials chemistry}},
  journal = {J. Chem. Phys.},
  year = {2025},
  volume = {163},
  number = {18},
  pages = {184110},
  doi = {10.1063/5.0297006},
}
```

### 9. CHGNet

**Cite in:** uMLIP potentials.

**Why this belongs:** CHGNet is one of the four families Gurwell et al. run under a common protocol, and it is the charge-informed baseline those comparisons keep finding behind MACE and ORB on diffusion. Cite the potential, not only the benchmark that used it.

**Paste:** Deng et al. released CHGNet, a pretrained universal potential that uses charge information and Materials Project relaxation data.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s42256-023-00716-3`. Type `journal-article`. Container: Nature Machine Intelligence. Volume 5, issue 9, pages 1031-1041. Issued date-parts [2023, 9, 14]. Authors on the record: 7.

```bibtex
@article{deng2023chgnet,
  author = {Bowen Deng and Peichen Zhong and KyuJung Jun and Janosh Riebesell and Kevin Han and Christopher J. Bartel and Gerbrand Ceder},
  title = {{CHGNet as a pretrained universal neural network potential for charge-informed atomistic modelling}},
  journal = {Nat. Mach. Intell.},
  year = {2023},
  volume = {5},
  number = {9},
  pages = {1031--1041},
  doi = {10.1038/s42256-023-00716-3},
}
```

### 10. M3GNet

**Cite in:** uMLIP potentials.

**Why this belongs:** M3GNet is the fourth family in the Gurwell set. Leaving it out of the reference list makes that four-family comparison look like a three-family comparison.

**Paste:** Chen and Ong introduced a universal graph deep learning interatomic potential for the periodic table, the model used as the M3GNet family in later solid-electrolyte benchmarks.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s43588-022-00349-3`. Type `journal-article`. Container: Nature Computational Science. Volume 2, issue 11, pages 718-728. Issued date-parts [2022, 11, 28]. Authors on the record: 2.

```bibtex
@article{chen2022m3gnet,
  author = {Chi Chen and Shyue Ping Ong},
  title = {{A universal graph deep learning interatomic potential for the periodic table}},
  journal = {Nat. Comput. Sci.},
  year = {2022},
  volume = {2},
  number = {11},
  pages = {718--728},
  doi = {10.1038/s43588-022-00349-3},
}
```

### 11. SevenNet

**Cite in:** uMLIP potentials.

**Why this belongs:** SevenNet is the scalable equivariant potential Du et al. include in their 12-model diffusivity screen, and it is the practical LAMMPS route if the Gurwell ASE protocol is repeated on larger supercells. It was not one of Gurwell's four families, so a rerun that adds it should say so.

**Paste:** Park et al. released SevenNet, including the pretrained SevenNet-0 potential, and a spatial-decomposition scheme for running graph-network potentials in LAMMPS.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1021/acs.jctc.4c00190`. Type `journal-article`. Container: Journal of Chemical Theory and Computation. Volume 20, issue 11, pages 4857-4868. Issued date-parts [2024, 5, 30]. Authors on the record: 4.

```bibtex
@article{park2024sevennet,
  author = {Yutack Park and Jaesun Kim and Seungwoo Hwang and Seungwu Han},
  title = {{Scalable Parallel Algorithm for Graph Neural Network Interatomic Potentials in Molecular Dynamics Simulations}},
  journal = {J. Chem. Theory Comput.},
  year = {2024},
  volume = {20},
  number = {11},
  pages = {4857--4868},
  doi = {10.1021/acs.jctc.4c00190},
}
```

### 12. MatterSim

**Cite in:** uMLIP potentials.

**Why this belongs:** MatterSim is the potential Du et al. find closest to their DeepMD diffusivity reference on sulfide, halide, and oxide electrolytes. It is a preprint, which the manuscript should say, and it is absent from the Gurwell four-family list. Any leaderboard that adds it needs the model citation, not only the application paper.

**Paste:** Yang et al. released MatterSim, a deep-learning atomistic model trained across elements, temperatures, and pressures.

**Verification:** OpenAlex works API, retrieved 18 December 2026. DOI `https://doi.org/10.48550/arxiv.2405.04967` resolved to a 2024 preprint, 22 authors, no volume and no pages. Crossref works API returned HTTP 404 for `10.48550/arxiv.2405.04967` and for the capitalized `arXiv` form on the same day.

```bibtex
@misc{yang2024mattersim,
  author = {Han Yang and Chenxi Hu and Yichi Zhou and Xixian Liu and Shi Yu and Jielan Li and Guanzhi Li and Zekun Chen and Shuizhou Chen and Claudio Zeni and Matthew K. Horton and Robert Pinsler and Andrew T. Fowler and Daniel Z{\"u}gner and Tian Xie and Jake A. Smith and Lixin Sun and Qian Wang and Lingyu Kong and Chang Liu and Hongxia Hao and Ziheng Lu},
  title = {{MatterSim: A Deep Learning Atomistic Model Across Elements, Temperatures and Pressures}},
  publisher = {arXiv},
  year = {2024},
  doi = {10.48550/arxiv.2405.04967},
  note = {Preprint. No volume or pages. Verified on OpenAlex; Crossref has no record for this DOI.},
}
```

### 13. Orb

**Cite in:** uMLIP potentials.

**Why this belongs:** ORB is one of Gurwell's four families, and the energy-conserving ORB-v3 checkpoints are part of the set that tracks LGPS and LSnPS. The model paper is still a preprint. Cite it as a preprint.

**Paste:** Neumann et al. released Orb, a family of fast universal interatomic potentials evaluated for geometry optimization, Monte Carlo, and molecular dynamics.

**Verification:** OpenAlex works API, retrieved 18 December 2026. DOI `https://doi.org/10.48550/arxiv.2410.22570` resolved to a 2024 preprint, 8 authors, no volume and no pages. Crossref works API returned HTTP 404 for `10.48550/arxiv.2410.22570` and for the capitalized `arXiv` form on the same day.

```bibtex
@misc{neumann2024orb,
  author = {Mark Neumann and James Gin and Benjamin Rhodes and Steven Bennett and Zhiyi Li and Hitarth Choubisa and Arthur Hussey and Jonathan Godwin},
  title = {{Orb: A Fast, Scalable Neural Network Potential}},
  publisher = {arXiv},
  year = {2024},
  doi = {10.48550/arxiv.2410.22570},
  note = {Preprint. No volume or pages. Verified on OpenAlex; Crossref has no record for this DOI.},
}
```

### 14. UMA

**Cite in:** uMLIP potentials.

**Why this belongs:** UMA is the natural next checkpoint after the Gurwell four-family list: one family trained across molecules, inorganic materials, and catalysts, with a small model aimed at long molecular dynamics. It post-dates their comparison. Running it is a result. Citing it as if they had already run it is not.

**Paste:** Wood et al. introduced UMA, a family of universal models for atoms trained across chemical domains, including a small model intended for molecular dynamics.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.52202/085713-4310`. Type `proceedings-article`. Container: Advances in Neural Information Processing Systems 38. Volume None, issue None, pages 143528-143564. Issued date-parts [2025]. Authors on the record: 18.

```bibtex
@inproceedings{wood2025uma,
  author = {Brandon Wood and Misko Dzamba and Xiang Fu and Meng Gao and Muhammed Shuaibi and Luis Barroso-Luque and Kareem Abdelmaqsoud and Vahe Gharakhanyan and John Kitchin and Daniel Levine and Kyle Michel and Anuroop Sriram and Taco Cohen and Abhishek Das and Sushree Sahoo and Ammar Rizvi and Zachary Ulissi and Larry Zitnick},
  title = {{UMA: A Family of Universal Models for Atoms}},
  journal = {Adv. Neural Inf. Process. Syst.},
  year = {2025},
  volume = {38},
  pages = {143528--143564},
  doi = {10.52202/085713-4310},
}
```

### 15. OMat24

**Cite in:** uMLIP potentials.

**Why this belongs:** Several MACE and ORB checkpoints in the Gurwell comparison are trained on OMat24 or on mixtures that include it. Barros-Luque et al. show that the broader dataset corrects a softening bias in energies, forces, and phonons. A phonon improvement is not yet a diffusivity improvement, which is why OMat24 belongs in the potential section and Gurwell belongs in the transport section.

**Paste:** Barros-Luque et al. released the Open Materials 2024 dataset, more than 110 million DFT calculations, and models trained on it that correct a systematic softening of energies, forces, and phonons seen in potentials trained on narrower relaxation data.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s43588-026-00996-w`. Type `journal-article`. Container: Nature Computational Science. Volume 6, issue 6, pages 642-652. Issued date-parts [2026, 6, 2]. Authors on the record: 10.

```bibtex
@article{barrosluque2026omat24,
  author = {Luis Barros-Luque and Muhammed Shuaibi and Xiang Fu and Brandon M. Wood and Misko Dzamba and Meng Gao and Ammar Rizvi and Matt Uyttendaele and C. Lawrence Zitnick and Zachary W. Ulissi},
  title = {{The Open Materials 2024 (OMat24) inorganic materials dataset and models}},
  journal = {Nat. Comput. Sci.},
  year = {2026},
  volume = {6},
  number = {6},
  pages = {642--652},
  doi = {10.1038/s43588-026-00996-w},
}
```

### 16. Du uMLIP screen on solid electrolytes

**Cite in:** uMLIP transport benchmarks.

**Why this belongs:** Du et al. are the 2025 multi-potential diffusivity screen that complements Gurwell. They rank 12 potentials, including MatterSim, MACE, SevenNet, CHGNet, M3GNet, and ORB, on lithium diffusivity against a DeepMD reference, then use MatterSim on Li3YCl6 and Li6PS5Cl. Both formulas are in the IONexp gold file. Their reference is another potential, not PFG-NMR, so the manuscript can put the two rankings on one figure and keep the targets distinct.

**Paste:** Du et al. compared 12 universal potentials on energies, forces, phonons, elastic properties, and lithium diffusivity for sulfide, halide, and oxide electrolytes, and then used MatterSim to connect anion disorder in Li6PS5Cl and lithium content in Li3YCl6 with migration pathways.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1021/acsmaterialslett.5c00336`. Type `journal-article`. Container: ACS Materials Letters. Volume 7, issue 10, pages 3403-3412. Issued date-parts [2025, 9, 9]. Authors on the record: 6.

```bibtex
@article{du2025assessment,
  author = {Hongwei Du and Xiang Huang and Jian Hui and Lanting Zhang and Yuanxun Zhou and Hong Wang},
  title = {{Assessment and Application of Universal Machine Learning Interatomic Potentials in Solid-State Electrolyte Research}},
  journal = {ACS Mater. Lett.},
  year = {2025},
  volume = {7},
  number = {10},
  pages = {3403--3412},
  doi = {10.1021/acsmaterialslett.5c00336},
}
```

### 17. Duangdangchote transferability

**Cite in:** uMLIP transport benchmarks.

**Why this belongs:** Gurwell et al. cite this paper when every potential misses LAGP. It is the short, citable warning that a force field can look acceptable on energies and still fail in molecular dynamics outside the training domain. That is the right frame for a family-level failure plot.

**Paste:** Duangdangchote, Seferos, and Voznyy showed that stability on benchmark energies does not guarantee that a machine-learning force field remains transferable in molecular dynamics.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1039/d4dd00140k`. Type `journal-article`. Container: Digital Discovery. Volume 3, issue 11, pages 2177-2182. Issued date-parts [2024]. Authors on the record: 3.

```bibtex
@article{duangdangchote2024stability,
  author = {Salatan Duangdangchote and Dwight S. Seferos and Oleksandr Voznyy},
  title = {{Stability and transferability of machine learning force fields for molecular dynamics applications}},
  journal = {Digital Discovery},
  year = {2024},
  volume = {3},
  number = {11},
  pages = {2177--2182},
  doi = {10.1039/d4dd00140k},
}
```

### 18. Dembitskiy migration-barrier benchmark

**Cite in:** uMLIP transport benchmarks.

**Why this belongs:** This 2025 npj Computational Materials paper benchmarks models on lithium migration barriers. It will be cited next to Gurwell by reviewers. It is a barrier benchmark, and the IONexp target is an experimental Arrhenius slope. The manuscript should name both and score only against the experimental one.

**Paste:** Dembitskiy et al. benchmarked machine-learning models for predicting lithium-ion migration barriers, which is a different target from an activation energy fitted to pulsed-field-gradient NMR or to impedance.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s41524-025-01571-z`. Type `journal-article`. Container: npj Computational Materials. Volume 11, issue 1, pages 131. Issued date-parts [2025, 5, 13]. Authors on the record: 6.

```bibtex
@article{dembitskiy2025benchmarking,
  author = {Artem D. Dembitskiy and Innokentiy S. Humonen and Roman A. Eremin and Dmitry A. Aksyonov and Stanislav S. Fedotov and Semen A. Budennyy},
  title = {{Benchmarking machine learning models for predicting lithium ion migration}},
  journal = {npj Comput. Mater.},
  year = {2025},
  volume = {11},
  number = {1},
  pages = {131},
  doi = {10.1038/s41524-025-01571-z},
}
```

## Pillar 3. Solid-state ion transport, NMR, and impedance

### 19. Famprikis review

**Cite in:** NMR, impedance, and the families.

**Why this belongs:** One review has to carry LLZO, NASICON, argyrodites, LGPS, and the distinction between a lattice hop and a pellet. Famprikis et al. are that review for the inorganic side. IONexp's family strings are too messy to substitute for it.

**Paste:** Famprikis et al. review the inorganic solid-electrolyte families and the gap between bulk lattice transport and the conductivity measured on a polycrystalline pellet.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s41563-019-0431-3`. Type `journal-article`. Container: Nature Materials. Volume 18, issue 12, pages 1278-1291. Issued date-parts [2019, 8, 19]. Authors on the record: 5.

```bibtex
@article{famprikis2019fundamentals,
  author = {Theodosios Famprikis and Pieremanuele Canepa and James A. Dawson and M. Saiful Islam and Christian Masquelier},
  title = {{Fundamentals of inorganic solid-state electrolytes for batteries}},
  journal = {Nat. Mater.},
  year = {2019},
  volume = {18},
  number = {12},
  pages = {1278--1291},
  doi = {10.1038/s41563-019-0431-3},
}
```

### 20. Bachman review

**Cite in:** NMR, impedance, and the families.

**Why this belongs:** Bachman et al. are the mechanisms citation: mobile-ion concentration, bottleneck geometry, and correlated hops, written before the halide boom and still the Chemical Reviews paper readers expect next to Famprikis. Use it for mechanism language. Use the gold file, after the sulfate labels are fixed, for the numbers.

**Paste:** Bachman et al. survey the mechanisms and structural features that govern lithium conduction in inorganic solid electrolytes.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1021/acs.chemrev.5b00563`. Type `journal-article`. Container: Chemical Reviews. Volume 116, issue 1, pages 140-162. `issued` and `published-online` are 29 December 2015. `published-print` is 13 January 2016. The bibliographic year below follows the print date. Authors on the record: 12.

```bibtex
@article{bachman2016inorganic,
  author = {John Christopher Bachman and Sokseiha Muy and Alexis Grimaud and Hao-Hsun Chang and Nir Pour and Simon F. Lux and Odysseas Paschos and Filippo Maglia and Saskia Lupart and Peter Lamp and Livia Giordano and Yang Shao-Horn},
  title = {{Inorganic Solid-State Electrolytes for Lithium Batteries: Mechanisms and Properties Governing Ion Conduction}},
  journal = {Chem. Rev.},
  year = {2016},
  volume = {116},
  number = {1},
  pages = {140--162},
  doi = {10.1021/acs.chemrev.5b00563},
  note = {Published online 29 December 2015. Print date 13 January 2016.},
}
```

### 21. Kamaya LGPS

**Cite in:** Introduction.

**Why this belongs:** LGPS is a score target and a Gurwell MD target. The discovery paper is absent from both IONexp tables (zero rows for this DOI). Cite Kamaya et al. in the introduction, and cite the absence as evidence that a CC BY harvest misses the papers the field treats as canonical.

**Paste:** Kamaya et al. reported the lithium superionic conductor Li10GeP2S12.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/nmat3066`. Type `journal-article`. Container: Nature Materials. Volume 10, issue 9, pages 682-686. Issued date-parts [2011, 7, 31]. Authors on the record: 11.

```bibtex
@article{kamaya2011lithium,
  author = {Noriaki Kamaya and Kenji Homma and Yuichiro Yamakawa and Masaaki Hirayama and Ryoji Kanno and Masao Yonemura and Takashi Kamiyama and Yuki Kato and Shigenori Hama and Koji Kawamoto and Akio Mitsui},
  title = {{A lithium superionic conductor}},
  journal = {Nat. Mater.},
  year = {2011},
  volume = {10},
  number = {9},
  pages = {682--686},
  doi = {10.1038/nmat3066},
}
```

### 22. Murugan LLZO

**Cite in:** Introduction.

**Why this belongs:** Undoped Li7La3Zr2O12 is the phase_mismatch row in gold_targets.csv, and the garnet family is one of the two widest cross-paper conductivity scatters in the reproducibility file. The discovery paper is the right citation, and its DOI is absent from both tables.

**Paste:** Murugan, Thangadurai, and Weppner reported fast lithium-ion conduction in garnet-type Li7La3Zr2O12.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1002/anie.200701144`. Type `journal-article`. Container: Angewandte Chemie International Edition. Volume 46, issue 41, pages 7778-7781. Issued date-parts [2007, 10, 4]. Authors on the record: 3.

```bibtex
@article{murugan2007llzo,
  author = {Ramaswamy Murugan and Venkataraman Thangadurai and Werner Weppner},
  title = {{Fast Lithium Ion Conduction in Garnet-Type Li$_{7}$La$_{3}$Zr$_{2}$O$_{12}$}},
  journal = {Angew. Chem., Int. Ed.},
  year = {2007},
  volume = {46},
  number = {41},
  pages = {7778--7781},
  doi = {10.1002/anie.200701144},
}
```

### 23. Deiseroth argyrodites

**Cite in:** Introduction.

**Why this belongs:** The argyrodites are where IONexp already shows an NMR-versus-EIS activation-energy gap, and they are the family Ou et al. and Du et al. both simulate. Deiseroth et al. defined Li6PS5X. The DOI has zero rows in the open file and zero rows in the facts file.

**Paste:** Deiseroth et al. reported the Li6PS5X argyrodites as a class of crystalline lithium-rich solids with high lithium mobility.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1002/anie.200703900`. Type `journal-article`. Container: Angewandte Chemie International Edition. Volume 47, issue 4, pages 755-758. Issued date-parts [2008, 1, 8]. Authors on the record: 7.

```bibtex
@article{deiseroth2008argyrodite,
  author = {Hans-J{\"o}rg Deiseroth and Shiao-Tong Kong and Hellmut Eckert and Julia Vannahme and Christof Reiner and Torsten Zai{\ss} and Marc Schlosser},
  title = {{Li$_{6}$PS$_{5}$X: A Class of Crystalline Li-Rich Solids With an Unusually High Li$^{+}$ Mobility}},
  journal = {Angew. Chem., Int. Ed.},
  year = {2008},
  volume = {47},
  number = {4},
  pages = {755--758},
  doi = {10.1002/anie.200703900},
}
```

### 24. He, Zhu, and Mo concerted diffusion

**Cite in:** NMR, impedance, and correlated hopping.

**Why this belongs:** A single-ion barrier is the wrong picture for LGPS-type conductors. He, Zhu, and Mo are the citation for that, and they are already inside the open file as six computed rows, all tier B. The manuscript can use the paper for the mechanism and use those six rows as the example of a computed-value flag that held.

**Paste:** He, Zhu, and Mo traced fast diffusion in superionic conductors to concerted hopping, which a single-ion migration barrier does not capture.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/ncomms15893`. Type `journal-article`. Container: Nature Communications. Volume 8, issue 1, pages 15893. Issued date-parts [2017, 6, 21]. Authors on the record: 3.

```bibtex
@article{he2017origin,
  author = {Xingfeng He and Yizhou Zhu and Yifei Mo},
  title = {{Origin of fast ion diffusion in super-ionic conductors}},
  journal = {Nat. Commun.},
  year = {2017},
  volume = {8},
  number = {1},
  pages = {15893},
  doi = {10.1038/ncomms15893},
}
```

### 25. Marcolongo and Marzari, Nernst-Einstein

**Cite in:** NMR, impedance, and correlated hopping.

**Why this belongs:** IONexp stores D and sigma in the same file, which invites a Haven-ratio conversion. Marcolongo and Marzari show that ionic correlations break the Nernst-Einstein relation in solid electrolytes. The benchmark should score D against D and Ea against Ea, and refuse the conversion.

**Paste:** Marcolongo and Marzari showed that ionic correlations cause the Nernst-Einstein relation to fail in solid-state electrolytes, so a diffusivity is not a conductivity divided by a Haven ratio of one.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1103/physrevmaterials.1.025402`. Type `journal-article`. Container: Physical Review Materials. Volume 1, issue 2, pages 025402. Issued date-parts [2017, 7, 5]. Authors on the record: 2.

```bibtex
@article{marcolongo2017ionic,
  author = {Aris Marcolongo and Nicola Marzari},
  title = {{Ionic correlations and failure of Nernst-Einstein relation in solid-state electrolytes}},
  journal = {Phys. Rev. Mater.},
  year = {2017},
  volume = {1},
  number = {2},
  pages = {025402},
  doi = {10.1103/physrevmaterials.1.025402},
}
```

### 26. Indris single-crystal NMR and conductivity

**Cite in:** NMR, impedance, and correlated hopping.

**Why this belongs:** This is the clean methods paper: 7Li NMR and conductivity on the same LiAlO2 single crystal, so grain boundaries are not an excuse for a mismatch. IONexp has 33 single_crystal tags in the open file and an LiAlO2 row in the gold file marked no_long_range_target. Cite Indris et al. when the manuscript explains why NMR and EIS are different columns.

**Paste:** Indris, Heitjans, Uecker, and Roling measured 7Li NMR dynamics and conductivity on one LiAlO2 single crystal, where a grain-boundary path is absent.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1021/jp3042928`. Type `journal-article`. Container: The Journal of Physical Chemistry C. Volume 116, issue 27, pages 14243-14247. Issued date-parts [2012, 6, 28]. Authors on the record: 4.

```bibtex
@article{indris2012lialo2,
  author = {Sylvio Indris and Paul Heitjans and Reinhard Uecker and Bernhard Roling},
  title = {{Li Ion Dynamics in a LiAlO$_{2}$ Single Crystal Studied by $^{7}$Li NMR Spectroscopy and Conductivity Measurements}},
  journal = {J. Phys. Chem. C},
  year = {2012},
  volume = {116},
  number = {27},
  pages = {14243--14247},
  doi = {10.1021/jp3042928},
}
```

### 27. Ou grain boundaries in Li6PS5Cl

**Cite in:** uMLIP transport benchmarks.

**Why this belongs:** Li6PS5Cl is a score row, an argyrodite with both NMR and EIS activation energies in the measured view, and the composition Ou et al. used to put grain-boundary diffusion between anion-ordered and anion-disordered bulk, with published NMR as the comparison. sigma_gb has only 33 rows in the whole lithium and sodium slice. This paper is how the manuscript talks about grain boundaries without pretending the column is populated.

**Paste:** Ou et al. used machine-learning potentials to compute bulk and grain-boundary lithium diffusion in Li6PS5Cl and placed published NMR diffusivities between the ordered-bulk and disordered-bulk limits.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1103/physrevmaterials.8.115407`. Type `journal-article`. Container: Physical Review Materials. Volume 8, issue 11, pages 115407. Issued date-parts [2024, 11, 21]. Authors on the record: 6.

```bibtex
@article{ou2024lipsc,
  author = {Yongliang Ou and Yuji Ikeda and Lena Scholz and Sergiy Divinski and Felix Fritzen and Blazej Grabowski},
  title = {{Atomistic modeling of bulk and grain boundary diffusion in solid electrolyte Li$_{6}$PS$_{5}$Cl using machine-learning interatomic potentials}},
  journal = {Phys. Rev. Mater.},
  year = {2024},
  volume = {8},
  number = {11},
  pages = {115407},
  doi = {10.1103/physrevmaterials.8.115407},
}
```

## Pillar 4. Dataset curation, FAIR practice, and statistical validation

### 28. FAIR principles

**Cite in:** Curation, licence, and validation.

**Why this belongs:** The open file already has a licence, a DOI on most rows, and a public schema. It does not have a versioned Tier A predicate, a persistent identifier for the release, or a human changelog for curated_gold. Wilkinson et al. are the standard citation for that gap, used specifically, not as a slogan.

**Paste:** Wilkinson et al. set out the FAIR principles for data that are findable, accessible, interoperable, and reusable, which here means a stable release, a licence on each file, and a Tier A rule a second group can rerun.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/sdata.2016.18`. Type `journal-article`. Container: Scientific Data. Volume 3, issue 1, pages 160018. Issued date-parts [2016, 3, 15]. Authors on the record: 53.

```bibtex
@article{wilkinson2016fair,
  author = {Mark D. Wilkinson and Michel Dumontier and IJsbrand Jan Aalbersberg and Gabrielle Appleton and Myles Axton and Arie Baak and Niklas Blomberg and Jan-Willem Boiten and Luiz Bonino da Silva Santos and Philip E. Bourne and Jildau Bouwman and Anthony J. Brookes and Tim Clark and Merc{\`e} Crosas and Ingrid Dillo and Olivier Dumon and Scott Edmunds and Chris T. Evelo and Richard Finkers and Alejandra Gonzalez-Beltran and Alasdair J.G. Gray and Paul Groth and Carole Goble and Jeffrey S. Grethe and Jaap Heringa and Peter A.C 't Hoen and Rob Hooft and Tobias Kuhn and Ruben Kok and Joost Kok and Scott J. Lusher and Maryann E. Martone and Albert Mons and Abel L. Packer and Bengt Persson and Philippe Rocca-Serra and Marco Roos and Rene van Schaik and Susanna-Assunta Sansone and Erik Schultes and Thierry Sengstag and Ted Slater and George Strawn and Morris A. Swertz and Mark Thompson and Johan van der Lei and Erik van Mulligen and Jan Velterop and Andra Waagmeester and Peter Wittenburg and Katherine Wolstencroft and Jun Zhao and Barend Mons},
  title = {{The FAIR Guiding Principles for scientific data management and stewardship}},
  journal = {Sci. Data},
  year = {2016},
  volume = {3},
  number = {1},
  pages = {160018},
  doi = {10.1038/sdata.2016.18},
}
```

### 29. ChemDataExtractor

**Cite in:** Curation, licence, and validation.

**Why this belongs:** The harvest is an extraction pipeline, even if the current code is not in this repository. Swain and Cole are the reference toolkit the methods section should acknowledge when it reports precision against source tables. An agent label is not a substitute for that measurement.

**Paste:** Swain and Cole released ChemDataExtractor for automated extraction of chemical information from the scientific literature.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1021/acs.jcim.6b00207`. Type `journal-article`. Container: Journal of Chemical Information and Modeling. Volume 56, issue 10, pages 1894-1904. Issued date-parts [2016, 10, 6]. Authors on the record: 2.

```bibtex
@article{swain2016chemdataextractor,
  author = {Matthew C. Swain and Jacqueline M. Cole},
  title = {{ChemDataExtractor: A Toolkit for Automated Extraction of Chemical Information from the Scientific Literature}},
  journal = {J. Chem. Inf. Model.},
  year = {2016},
  volume = {56},
  number = {10},
  pages = {1894--1904},
  doi = {10.1021/acs.jcim.6b00207},
}
```

### 30. Polak and Morgan extraction accuracy

**Cite in:** Curation, licence, and validation.

**Why this belongs:** curated_gold is an agent check on 2,402 rows. Polak and Morgan measured how accurate conversational extraction of materials numbers actually is. That paper is the right citation when the manuscript reports a human re-read of the 21 score rows and states an error rate, instead of treating the agent bit as truth.

**Paste:** Polak and Morgan measured the accuracy of materials data extracted from papers with conversational language models and prompt engineering.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.1038/s41467-024-45914-8`. Type `journal-article`. Container: Nature Communications. Volume 15, issue 1, pages 1569. Issued date-parts [2024, 2, 21]. Authors on the record: 2.

```bibtex
@article{polak2024extracting,
  author = {Maciej P. Polak and Dane Morgan},
  title = {{Extracting accurate materials data from research papers with conversational language models and prompt engineering}},
  journal = {Nat. Commun.},
  year = {2024},
  volume = {15},
  number = {1},
  pages = {1569},
  doi = {10.1038/s41467-024-45914-8},
}
```

### 31. Vakal and Laar dataset audit

**Cite in:** Curation, licence, and validation.

**Why this belongs:** This preprint is the audit of the neighboring lithium-conductivity tables: duplication, a paper-level offset that dominates the spread, and model errors that get much worse under a time split or a family holdout. It is not peer reviewed, and it did not include IONexp. It is still the sharpest published argument that a random split on a concatenated conductivity table is leakage. Cite it as a preprint, and quote its numbers as its numbers.

**Paste:** Vakal and Laar audited public lithium-conductivity datasets and reported that, after composition normalization, four curated collections shrink from 3,336 nominal entries to 1,481 unique compositions, and that a random-split error is much smaller than a time-split or family-holdout error.

**Verification:** Crossref works API, retrieved 18 December 2026, HTTP 200. Registered DOI `10.26434/chemrxiv.15012245/v1`. Type `posted-content`. Container: (none). Volume None, issue None, pages None. Issued date-parts [2026, 11, 16]. Authors on the record: 2.

```bibtex
@misc{vakal2026audit,
  author = {Serhii Vakal and Henrik Laar},
  title = {{What we know and what we don't: an audit of experimental solid-electrolyte data, and the patent literature as an untapped source}},
  publisher = {ChemRxiv},
  year = {2026},
  month = {nov},
  doi = {10.26434/chemrxiv.15012245/v1},
  note = {Preprint, 16 November 2026. Not peer reviewed.},
}
```
