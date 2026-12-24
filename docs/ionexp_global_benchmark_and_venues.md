# IONexp: global experimental dataset benchmark and journal-target analysis

**Snapshot date:** 18 December 2026.  
**Repository counted:** `IlkhamFY/ion-transport` at commit `24932c0` (`data/ion_transport_open.csv`, `data/ion_transport_LiNa_open.csv`, `data/ion_transport_facts.csv`).  
**Written for:** Ilkham Yabbarov and Cameron Gurwell, as a publishability memo. The repository README does not itself name the authors. Cameron A. Gurwell is the first author of the uMLIP–NMR benchmark cited below.  
**What this file is:** a census and a venue judgment. It does not change the tables, and it does not add model scores. The README states that model scores are absent and that the potential runs are still going.

Every count below is either recomputed from those three CSV files on 18 December 2026, or taken from a paper, dataset record, publisher metrics page, Crossref, or OpenAlex response retrieved the same day. Cells that were not in the source are written as “not stated”. No impact factor and no row count in this memo was filled from memory.

---

## How a size claim has to be read

Solid-electrolyte “datasets” are counted in at least five different units. A title that says “10,000+” without naming the unit will not survive review.

| Unit | What one row is | Who looks large |
|---|---|---|
| Room-temperature conductivity, one value per material | OBELiX style | OBELiX, 599 |
| Every reported conductivity, including other temperatures | Liverpool, DigBat | DigBat, 27,645 entries |
| Unique compositions | The number a materials model can actually learn | Liverpool near room temperature, 403; DigBat inorganic materials, 2,902 |
| Unique papers | Coverage of the literature | Wu and Li, 4,060 papers in the ScienceDB record |
| Text-mined strings | Often electrodes, liquids, and electronic conductivity mixed in | Huang battery database, 292,313 records, of which conductivity is a small and dirty slice |

IONexp’s public files mix several of these units in one folder. The honest comparison uses the unit named in the sentence, and it keeps polymers, proton conductors, cited values, and computed values out of a sentence about measured crystalline Li/Na electrolytes.

---

## 1. What the repository contains today

The release note and the CSV recount agree.

| Slice | Rows | Papers (DOIs) | Formulas | What the slice actually is |
|---|---:|---:|---:|---|
| CC BY open file | 13,466 | 1,888 papers, 1,880 DOIs | 1,651 | Every CC BY row. Ions are not only Li and Na. |
| Public Li/Na file | 7,078 | 1,044 | 1,052 | Li 6,019, Na 1,059. Off-scope papers removed. All rows `cc by`. |
| Measured Li/Na view | 4,320 | 723 | 743 | `measured_only` true. Schema: false when every in-scope row of the paper is a citation. |
| Tier A | 1,407 | 286 (release note) | — | All 1,407 sit inside the measured view. |
| Curated gold | 2,402 | — | — | 2,398 of them are in the measured view. |
| Facts file | 1,355 | 265 | 242 | Not added to the 13,466. Overlap with the open file on DOI + property + value rounded to 6 decimals: **0 rows**. |

Years in the open file run from 2009 to 2026. The Li/Na file runs from 2012 to 2026. The facts file is released CC BY 4.0 and keeps the source-article licence on each row: 544 CC BY-NC, 535 CC BY-NC-ND, 276 all rights reserved. 231 facts rows pass the mechanical Tier A gate (`would_be_tier_a`) and stay out of Tier A.

### 1.1 The 13,466 is not a Li/Na solid-electrolyte count

Ion labels in the open file:

| Ion label | Rows |
|---|---:|
| Li | 6,024 |
| H | 2,569 |
| Na | 1,109 |
| K | 877 |
| H/OH (paper) | 692 |
| empty | 618 |
| OH | 317 |
| Zn | 290 |
| Mg | 274 |
| F | 203 |
| NH4 | 176 |
| Ca | 164 |
| Cu, Al, Ag and the rest | 153 |

Proton-related labels (H, H/OH, OH) are 3,578 rows, 26.6% of the open file. Li and Na together are 7,133 rows in the open file and 7,078 in the public Li/Na file. The release note is the right citation for the public number.

Property counts in the open file: `sigma_total` 10,191, `Ea` 2,788, `D_other` 308, `D_NMR` 70, `sigma_bulk` 67, `sigma_gb` 33, `D_tracer` 9. Context role: `this_work` 6,917, `cited` 6,346, `computed` 203.

### 1.2 The measured Li/Na view is 4,320 rows, and almost half the class labels are soft matter

`material_class` is a heuristic label. The schema says so. On the 4,320 measured Li/Na rows, a case-insensitive substring match on `polymer`, `gel`, `gpe`, `liquid`, `ionic_liquid`, `ionogel`, `pil`, `biopolymer`, `elastomer`, `quasi-solid`, or `mof` marks **1,990 rows (46.1%)**. The other 2,330 include 344 `unknown` and 76 `other`. The abbreviation `SPE` is not in that token list, so `PVA-chitosan SPE` (8 rows) stays on the crystalline side of this particular filter. The filter is a reproducibility note, not a phase assignment.

Unambiguous inorganic family labels inside the measured view, which do not depend on that filter:

| Class label | Measured Li/Na rows |
|---|---:|
| sulfide | 265 |
| NASICON | 235 |
| halide | 213 |
| argyrodite | 195 |
| garnet | 168 |
| oxide | 100 |
| **These six** | **1,176** |

A 10,000-row claim that still uses the current measured-view definition would be a mixed polymer–ceramic–cited–computed table. A 10,000-row claim about crystalline solid Li/Na electrolytes requires a new denominator. That denominator is not in the repository today. The six families above are 1,176 rows.

### 1.3 “Measured” still contains cited and computed rows

On the 4,320-row measured view:

| `context_role` | Rows |
|---|---:|
| this_work | 3,669 |
| cited | 531 |
| computed | 120 |

`measured_only` marks the paper, not the row. A paper that reports its own pellet and also quotes a literature value contributes both. One hundred and twenty computed rows sit in the view that a reader will call experimental. Any sentence about “measured rows” has to say `context_role = this_work` if that is what is meant. That cut is 3,669 Li/Na rows, polymers included.

### 1.4 NMR and EIS are separate fields. The values are not balanced.

The columns exist: `method`, `ea_type`, `ea_method_class`, and properties `sigma_bulk`, `sigma_gb`, `D_NMR`. On the measured Li/Na view the method string is EIS for 3,917 of 4,320 rows. A bucket that treats any NMR, PFG, SLR, or T1ρ marker as NMR-family, and EIS or EIS-Arrhenius as EIS-family, gives:

| Bucket | Measured Li/Na rows |
|---|---:|
| EIS-family | 4,009 |
| NMR-family | 125 (2.9%) |
| VTF | 39 |
| other or unlabeled | 147 |

Activation-energy method classes on the same view: EIS Arrhenius 645, unknown 84, VTF 61, NMR spin-lattice 58, two-region 44, PFG 29, NMR T1ρ 10, and 3,389 non-Ea rows with the class empty. Bulk and grain-boundary conductivities are 67 and 33 rows in the whole Li/Na file. The separation is real and citable. It is not yet a balanced NMR-versus-EIS study.

Temperature is the other hole. Of measured Li/Na conductivity rows, 1,998 have `T_K`, in 1,255 material–paper–property groups, and **290 groups have two or more temperatures**. Of 931 measured Li/Na activation energies, **zero have `T_K`**. DigBat and DDSE are built as temperature series. This release is mostly single reported values plus an Ea with no temperature attached.

### 1.5 Structures are links, not a CIF collection

Measured Li/Na rows with `structure_id`: **919 / 4,320 (21.3%)**. The same rows joined back to the open file have a space group on **493 / 4,320 (11.4%)**. Identifiers are Materials Project (`mp-`, 1,505 of 1,541 Li/Na links) or COD (`cod-`, 36). An MP identifier is a computed or standardized crystal, not a certificate that the measured pellet has those atomic positions. The repository does not ship a CIF per row.

OBELiX ships composition, space group, and lattice parameters for all 599 entries, and a crystallographic description for 321. On CIF coverage, OBELiX is ahead of this release, and a jump from 4,320 rows to 10,000 rows does not close that gap unless the new rows bring structures.

### 1.6 There is no human audit and no Wilson number

`curated_gold` is defined in the schema as an agent check against the source. The schema text is: “Not a human audit.” The README repeats it: a person has not checked those 2,402 rows. Tier A is a mechanical cut (1,407 rows), and every Tier A row is also gold. Gold is not a precision estimate.

A Wilson lower 95% bound on precision of at least 0.95 is a statement about a sample of rows a person has scored, not about an agent flag. For a sample with *k* confirmed-correct rows out of *n*, with *p* = *k*/*n* and *z* = 1.96, the lower bound is

L = [p + z²/(2n) − z √(p(1−p)/n + z²/(4n²))] / (1 + z²/n).

Computed from that formula:

| Audited rows | Errors | Observed precision | Wilson lower bound |
|---:|---:|---:|---:|
| 73 | 0 | 1.000 | 0.950 |
| 100 | 1 | 0.990 | 0.946 |
| 200 | 4 | 0.980 | 0.950 |
| 250 | 5 | 0.980 | 0.954 |
| 500 | 25 | 0.950 | 0.927 |
| 1,000 | 50 | 0.950 | 0.935 |

Two consequences. A perfect sample needs 73 rows before the lower bound reaches 0.95, and 73 rows is a statistical minimum, not a serious audit of 10,000. A sample whose observed precision is 0.95 never has a lower bound of 0.95, because the bound sits below the point estimate. One error in a 100-row sample already fails. Clearing the bar at a 2% error rate takes on the order of 250 audited rows (5 errors in 250: lower bound 0.954). The audit has to be a pre-registered random sample, stratified by ion, property, method, and licence tier, with disagreements adjudicated by a person. Agent gold does not qualify.

### 1.7 What “10,000+ measured solid-state Li/Na rows” would have to mean

The phrase in the brief is not met by the current files.

| Reading of “10,000” | Count today | Gap |
|---|---:|---|
| Open CC BY rows, all ions | 13,466 | Already above 10,000, and the wrong population |
| Public Li/Na rows, including citations | 7,078 | 2,922 short, and includes cited and computed rows |
| Measured-view Li/Na, current definition | 4,320 | 5,680 short; 46% carry a polymer, gel, liquid, or MOF class token |
| `this_work` inside that view | 3,669 | Further short |
| Six named inorganic families | 1,176 | An order of magnitude short |

The rest of this memo treats 10,000 as a **conditional** future cut: `ion` in {Li, Na}, `context_role = this_work`, experimental rather than computed, crystalline or glass solid rather than polymer, gel, or liquid, with the Wilson audit and the method split actually done. That cut does not exist yet. Judging venues as if it did is a planning exercise. Judging the files on disk as if it did would be false.

The same-formula room-temperature conductivity check already in `docs/DATA.md` is small and should be quoted as small: 11 formulas, median standard deviation 0.360 decades (interval 0.127 to 0.474), pooled 0.571 decades. EIS Arrhenius activation energies: median material standard deviation 0.080 eV across 16 materials and 43 papers. That is an experimental floor for later model papers. It is not a global error bar.

---

## 2. Census of experimental solid-state ion-transport datasets

Primary counts are the authors’ counts. A non-peer-reviewed ChemRxiv audit is reported separately and is not used to overwrite them.

### 2.1 Curated crystalline lithium sets

**Liverpool Ionics Dataset (Hargreaves et al.).** Often the set meant by “LISD”. *npj Computational Materials* **9**, 9 (2023), DOI [10.1038/s41524-022-00951-z](https://doi.org/10.1038/s41524-022-00951-z). OpenAlex: 2023, gold CC BY, 132 citations on 18 December 2026. Author counts: **820 entries from 214 sources**, conductivity from 5 to 873 °C, **403 unique compositions with a conductivity at 15–35 °C**. AC impedance only. Bulk and total are mixed because papers often do not separate them. Activation energies were tabulated and then **excluded** from the released database. No CIFs. Postgraduate and postdoctoral researchers with more than two years of battery work checked entries against the sources. No numeric precision is stated. The project page restricts commercial extraction and re-use to a University of Liverpool licence ([pcwww.liv.ac.uk/~msd30/lmds/LiIonDatabase.html](https://pcwww.liv.ac.uk/~msd30/lmds/LiIonDatabase.html), read 18 December 2026). One row (ID 703) was corrected on 18 October 2024. This is an academic-licence dataset, not a CC BY dataset. No separate public resource larger than this one was found under the name LISD.

**Laskowski, McHaffie, and See.** *Energy & Environmental Science* **16**, 1264–1276 (2023), DOI [10.1039/d2ee03499a](https://doi.org/10.1039/d2ee03499a). OpenAlex: bronze open access, licence field empty, 51 citations. The paper’s count is **1,346 compounds digitized from over 300 publications**. DC conductivities were excluded because they do not separate ionic and electronic transport. The paper is a discovery paper: semi-supervised labels, then synthesis of a thioborate conductor. The table lives in the supporting information. A data licence is not stated in the Crossref/OpenAlex record. OBELiX later used this table as a parent set. Space-group coverage is partial; the ChemRxiv re-parse below is the only public attempt to count it, and it is not peer reviewed.

**McHaffie, Laskowski, Iton, Bienz, and See.** *Digital Discovery* **4**, 1518–1533 (2025), first published 1 May 2025, DOI [10.1039/d5dd00052a](https://doi.org/10.1039/d5dd00052a). Crossref licence: CC BY-NC 3.0. OpenAlex agrees (cc-by-nc). Dataset: CaltechDATA, DOI [10.22002/23mvv-6gk43](https://doi.org/10.22002/23mvv-6gk43). Table 1 of the paper: **571 experimental conductivities with a crystal structure, 548 unique structures, 72 space groups, 112 ordered, 436 disordered, 211 with σ ≥ 10⁻⁴ S cm⁻¹, 337 below that threshold**. All values are EIS. Some room-temperature numbers are Arrhenius extrapolations from higher temperature, and the lowest measured temperature is stored. Structures are ICSD collection codes. CIFs are not redistributed; the code repository says users need their own ICSD access. The database was built by one author and checked by the others, with a third author on disagreements. No numeric error rate. This is the strongest public structure–conductivity pair for lithium. It is not CC BY, and it is not 10,000 rows.

**OBELiX (NRC / Mila).** *Digital Discovery* **5**, 910–918 (2026), received 1 October 2025, accepted 23 December 2025, first published 16 January 2026, DOI [10.1039/d5dd00441a](https://doi.org/10.1039/d5dd00441a). Article CC BY 4.0. Data on GitHub (`NRC-Mila/OBELiX`) and Kaggle, CC BY 4.0. **599 entries, all with room-temperature total ionic conductivity, composition, space group, and lattice parameters. 321 have a crystallographic file** (234 exact ICSD matches, 27 entered by hand, 60 close matches within 0.05 in composition and 3% in lattice parameters). Because ICSD is proprietary, 292 of those files are released only after a symmetry-preserving coordinate noise of standard deviation 0.01. Bulk and total conductivity are both stored when the paper reports both. The set was built from Liverpool and Laskowski, plus 15 further entries. OBELiX shares 256 entries with McHaffie, 238 of those also in Laskowski. Lithium only. No activation-energy column as the dataset’s purpose, no NMR column, no sodium. 245 of the 321 crystallographic entries are partially occupied. The paper gives a paper-and-composition leakage split. This is the quality bar for a crystalline Li conductivity benchmark, and 599 entries is more than an order of magnitude below a 10,000-row table.

### 2.2 The large platforms: DDSE and DigBat

**DDSE v1.** Yang, Li, and co-workers, *Nano Materials Science* **6**, 256–262 (2024; online 2023), DOI [10.1016/j.nanoms.2023.08.002](https://doi.org/10.1016/j.nanoms.2023.08.002). OpenAlex licence cc-by-nc-nd. As of May 2023: **678 materials, 5,430 performance records, 291 sources**, temperature 132.40–1261.60 K, cations Li⁺, Na⁺, K⁺, Ag⁺, Ca²⁺, Mg²⁺, Zn²⁺, activation energies fit from ln(σT) versus 1/T. Inorganic. OBELiX, writing later, said conductivity values were available on request and that the live site then showed performance data for 2,448 materials.

**DDSE 2.0.** Yang, Wang, Cheng, Zhang, and Li, *Computers, Materials & Continua* (2024), DOI [10.32604/cmc.2024.060288](https://doi.org/10.32604/cmc.2024.060288). As of 23 November 2024: **2,349 experimental materials, 18,309 performance records, 601 computational materials, 802 computational records, more than 748 publications**. Polymers and MOFs added. Properties include σ, Ea, and phase transitions. This snapshot was already above 10,000 experimental performance records, across more ions than Li and Na, before DigBat.

**DigBat.** Wang, Liu, Jang, Zhang, Sato, Kisu, Hashimoto, Cheng, Orimo, and Li, *Nano Materials Science*, published 1 July 2026, DOI [10.1016/j.nanoms.2026.07.001](https://doi.org/10.1016/j.nanoms.2026.07.001). OpenAlex: 2026, licence cc-by, 4 citations on 18 December 2026. As of June 2026:

| Module | Materials | Performance / conductivity entries |
|---|---:|---:|
| Inorganic solid electrolytes | 2,902 | 22,116 |
| Solid polymer electrolytes | 528 | 3,631 |
| Gel polymer electrolytes | 386 | 1,898 |
| **Experimental total** | **3,816** | **27,645** |
| Computational | 852 | (separate module) |

2,902 + 528 + 386 = 3,816 and 22,116 + 3,631 + 1,898 = 27,645. The arithmetic in the paper is consistent. Entries are temperature-resolved: a conductivity at another temperature is another record. Ea is stored when the paper gives it, and otherwise fit. Conducting ions named in the computational module include Li⁺, Na⁺, K⁺, Ag⁺, Mg²⁺, Ca²⁺, and Zn²⁺. The inorganic figure caption says monovalent electrolytes, in particular Li and Na, account for the majority of entries. The paper does **not** publish a Li-only or Na-only count, so this memo does not invent one. Structure type is recorded for inorganic entries. Full CIFs for every experimental row are not claimed; the computational module holds relaxed structures and migration barriers. Curation statement: manually extracted and cross-checked by researchers familiar with solid electrolytes, duplicates removed, units standardized. No sampling fraction and no Wilson number. The paper describes a website (`www.digbat.org`), filters, and an upload form. It does not, in the text read on 18 December 2026, state a data licence for bulk re-use or point to a public bulk file. A licence for the article (CC BY in OpenAlex) is not a licence for a database download that the article does not offer.

No public database with the exact title “SSEC” or “Li-SSE”, and a reported size above DigBat, appeared in the Crossref, OpenAlex, and web checks on 18 December 2026. DigBat is the current end of the DDSE line, and it is the largest experimental solid-electrolyte collection documented in this census.

### 2.3 Polymers, text mining, and LLM extraction

**Bradford, Lopez, Ruza, Stolberg, Osterude, Johnson, Gómez-Bombarelli, and Shao-Horn.** *ACS Central Science* **9**, 206–216 (2023), DOI [10.1021/acscentsci.2c01123](https://doi.org/10.1021/acscentsci.2c01123). OpenAlex cc-by, 189 citations. **12,383 ionic-conductivity points, 3,195 unique formulations** (polymer, salt, concentration, molecular weight, additives), 247 polymers, 81 salts, 90 single-ion conductors. The abstract says the set comes from **217 publications**. The methods describe a manual extract from 135 publications (7,133 points) plus 6,250 points from two earlier sets, then a methods screen; Table 1 is the resulting 12,383, so those intermediate extracts are not a second total. Solid polymer electrolytes, lithium salts, multi-temperature. CC BY 4.0 via the ACS Central Science article. This is already a >10,000-point experimental solid-state Li-ion conductivity dataset. It is not a crystalline inorganic dataset, and the paper does not split NMR from EIS.

**Shon and Min.** *ACS Omega* **8**, 18122–18127 (2023), DOI [10.1021/acsomega.3c01424](https://doi.org/10.1021/acsomega.3c01424). OpenAlex cc-by-nc-nd. They reprocessed the Huang battery corpus: 223,877 papers, 292,313 records, of which **7,168 were conductivity records and 93% did not distinguish ionic from electronic conductivity**. After their parser, the undistinguished fraction of that pool is reported as 24.3%, and the results text discusses **4,924 records**, with structure-type tags for a subset (NASICON-like, garnet, and six other bins). Temperature is not part of the extracted record, as OBELiX also notes. OBELiX describes the set as more than 4,000 ionic-conductivity measurements from 1,457 papers. This memo does not promote the ChemRxiv re-parse (4,032 SI rows, 174 Li compositions) over those author-level statements. The set is text-mined, CC BY-NC-ND, and not an audited crystalline benchmark.

**Huang and Cole, ChemDataExtractor battery database.** *Scientific Data* **7**, 260 (2020), DOI [10.1038/s41597-020-00602-2](https://doi.org/10.1038/s41597-020-00602-2). CC BY. **292,313 records, 214,617 unique chemical–property relations, 17,354 chemicals**, properties capacity, voltage, conductivity, Coulombic efficiency, and energy, mined from 229,061 papers in the paper’s own earlier description and 223,877 in Shon’s recount. Conductivity here is not ionic solid-electrolyte conductivity. Shon’s 93% ionic/electronic confusion is the reason this database cannot be entered in the SSE ranking as 292,313 transport rows.

**Wu and Li, Inorganic Solid Electrolyte Materials Database.** ScienceDB, DOI [10.57760/sciencedb.j00213.00172](https://doi.org/10.57760/sciencedb.j00213.00172), published 15 June 2025, record page stating an update on 17 November 2025. Companion paper: *Acta Physica Sinica* **74**, 160701 (2025), DOI [10.7498/aps.74.20250572](https://doi.org/10.7498/aps.74.20250572), OpenAlex cc-by. ScienceDB abstract: **4,060 papers, 5,970 ionic-conductivity entries, 387 diffusion-coefficient entries, 3,094 migration-barrier entries**, plus more than 1,000 other property entries, extracted with DeepSeek V3-0324 from a screen of battery papers. The barriers are not identified as experimental measurements; in this literature most migration barriers are calculated, so they are not added to the experimental tally. The paper reports a manual check of the first 750 of 4,298 conductivity-related extractions from a DeepSeek-R1 formula pass: **692/750 correct (0.923)**. The Wilson lower bound on that sample is **0.901**. The sample is the first 750, not a random draw from the released 5,970, and 0.901 is not 0.95. The authors also note occasional numerical hallucinations. Dataset licence: not stated on the ScienceDB abstract read for this memo. This is the largest **LLM-extracted inorganic** conductivity file with a DOI. It is smaller than a future 10,000-row audited set, and it is less verified than the bar in the brief.

**BatteryDataExtractor** (Huang and Cole, *Chemical Science*, 2022, and the software paper) is a tool. It is not entered as a dataset.

### 2.4 Sodium, oxygen, and the sets that are easy to mis-count

**Zhang et al., Na NASICON.** *ChemSusChem* **17**, e202301284 (2024; online 2023), DOI [10.1002/cssc.202301284](https://doi.org/10.1002/cssc.202301284). **211 experimental records, 160 NASICON compositions**, EIS, synthesis and pellet metadata. Sodium only, one structure family. Bronze open access; data licence not in the OpenAlex licence field. Data in the supplementary information.

**Text-mined NASICON conductivities used for design rules.** *Nature Communications* **14**, 5210 (2023), DOI [10.1038/s41467-023-40669-0](https://doi.org/10.1038/s41467-023-40669-0). CC BY. **475 experimentally measured NASICON conductivities**, text-mined, plus new synthesis. A family-specific extract inside a materials paper, not a general SSE database. It is the existence proof that a few hundred well-used Na conductivities can sit in *Nature Communications* when the paper also makes new conductors and states a design rule.

**Na-ion superionic conductors, minimal descriptors.** *Advanced Energy and Sustainability Research* **5**, 2400158 (2024), DOI [10.1002/aesr.202400158](https://doi.org/10.1002/aesr.202400158). CC BY. **182 experimental points** in the supporting table. Small.

**Oxygen-ion conductors.** *Scientific Data* **13**, 778 (2026), DOI [10.1038/s41597-026-07100-x](https://doi.org/10.1038/s41597-026-07100-x). OpenAlex cc-by-nc-nd. **483 materials from 84 experimental reports**, Ea and prefactor, Arrhenius form corrected when the source used the wrong equation. Oxide-ion, not Li/Na. Included so a 2026 *Scientific Data* ion-transport paper is not missed. It is not a competitor for a Li/Na claim.

**CALiSol-23, liquid electrolytes, out of scope and easy to cite by mistake.** *Scientific Data* (2024), DOI [10.1038/s41597-024-03575-8](https://doi.org/10.1038/s41597-024-03575-8). **13,825 conductivity points from 27 articles, 38 solvents, 14 lithium salts.** Larger than 10,000, and not a solid electrolyte. Any related-work section that ranks “conductivity datasets” has to say so in the same sentence.

### 2.5 Computed resources and databases that do not have an SSE conductivity count

These were checked because they are often named next to the experimental sets. They are not experimental solid-electrolyte datasets.

| Resource | What was verified on 18 December 2026 | Why it is not in the ranking |
|---|---|---|
| Gurwell et al., *J. Mater. Chem. A*, DOI [10.1039/d6ta03615e](https://doi.org/10.1039/d6ta03615e) | First published 12 November 2026. Article CC BY-NC. 18 uMLIPs (CHGNet, M3GNet, MACE, ORB). 15 Li compounds: 6 ordered electrolytes, 3 disordered electrolytes, 6 cathodes. Full MD versus ⁷Li PFG-NMR on **3** electrolytes (LAGP, LGPS, LSnPS), 9 models taken forward from NEB screening. | A benchmark paper, not a literature database. The MD leg is 3 materials, not 40. No sodium. CC BY-NC, so the measured numbers cannot be copied into the CC BY core. |
| Kahle, Marcolongo, and Marzari, *Energy Environ. Sci.*, DOI [10.1039/c9ee02457c](https://doi.org/10.1039/c9ee02457c) (2020) | High-throughput **computational** screen. A 2025 user of the AIMD subset (DOI [10.1103/PhysRevResearch.7.023167](https://doi.org/10.1103/PhysRevResearch.7.023167)) describes 121 materials at 1000 K. | Computed diffusivities. |
| Sendek et al., as summarized by OBELiX | Screen of more than 12,000 Li-containing crystals; ionic conductivity **estimated theoretically** for 21. | Not an experimental table of thousands. |
| Materials Project, Matbench, Matbench Discovery | Matbench Discovery’s dataset index is computed structure sets for stability and energy tasks. No experimental ionic-conductivity task was listed on the data pages consulted. | Computed crystals. IONexp’s `structure_id` values point here; that is a link, not a measurement. |
| Starrydata2 (NIMS) | Manual, 2026: more than 194,000 curves, 82,000 samples, 13,000 papers. Free for commercial and non-commercial use. Documented domains are thermoelectric, magnetic, and battery **cell** data (electrodes, solvents, voltage windows). | No public count of a solid-electrolyte ionic-conductivity subset was found in the manual. |
| PoLyInfo (NIMS) | Public site, 30 September 2026: 357,812 datapoints, 15,365 references. | A general polymer property database. No ionic-conductivity subset count was published on the page read. |
| NIST | No NIST experimental solid-electrolyte conductivity compilation with a stated row count turned up in the title searches. ILThermo is ionic liquids. | Not entered. |
| ICSD | The structure backend for McHaffie and for 234 OBELiX matches. | Proprietary. Conductivity is not an ICSD field. |

### 2.6 A preprint audit of the four curated lithium sets

Vakal and Laar, ChemRxiv, 16 November 2026, DOI [10.26434/chemrxiv.15012245/v1](https://doi.org/10.26434/chemrxiv.15012245/v1). OpenAlex lists the work as a 2026 preprint. The PDF says it has not been peer reviewed. The numeric claims below are the preprint’s, from the abstract and from the tables, and they are **not** substitutes for the author counts above. The PDF text available on 18 December 2026 has broken subscripts in the prose; chemical formulas in that file were not used.

Their merge of Liverpool, Laskowski (re-extracted from the PDF), McHaffie, and OBELiX, files downloaded 7 November 2026: the four curated sets list 3,336 nominal entries and, after their composition key, **1,481 unique Li compositions from 540 papers**. Per-set parses they report: Liverpool 403 near-room-temperature compositions and 213 DOIs; Laskowski 1,332 readable entries, 1,059 compositions, 322 DOIs; McHaffie 569 usable records, 485 compositions, 283 DOIs; OBELiX 599 records, 500 compositions, 222 DOIs, and **86% of OBELiX records identical to a parent record**. Shon and Min, in their parse, contributed many rows and few compositions that match the curated union, with electrodes and liquid salts mixed in. They also report a median cross-paper spread of 3.4-fold on 194 repeated compositions, and a mean absolute deviation of 0.43 log₁₀ units from the composition median.

Use of this preprint in a paper: cite it as an unpublished audit that the public Li tables heavily overlap, and then publish IONexp’s own DOI-level overlap. Do not cite 1,481 as a peer-reviewed census. DigBat, Wu and Li, and Bradford were outside their merge because they could not download a file.

### 2.7 Master comparison

Author-reported counts. “Not stated” means the source consulted on 18 December 2026 does not give the number. IONexp “today” is the CSV recount. IONexp “if 10k” is the conditional cut in section 1.7 and is not a measured count.

**Table 1. Size**

| Dataset | Year | Venue | DOI | Rows (author or file) | Unique compositions | Papers |
|---|---:|---|---|---|---|---|
| IONexp open file, today | 2026 snapshot | This repository | not yet a paper | 13,466 CC BY rows, all ions | 1,651 formulas | 1,888 (1,880 DOIs) |
| IONexp measured Li/Na, today | 2026 snapshot | This repository | not yet a paper | 4,320 | 743 formulas | 723 |
| IONexp, conditional 10k cut | — | — | — | 10,000+ only if the cut in §1.7 is built | not known until it is built | not known |
| DigBat | 2026 (June snapshot) | *Nano Materials Science* | 10.1016/j.nanoms.2026.07.001 | 27,645 conductivity entries; 3,816 experimental materials | 2,902 inorganic materials; Li/Na split not stated | not stated for the June 2026 snapshot |
| DDSE 2.0 | 2024 (23 Nov) | *Comput. Mater. Contin.* | 10.32604/cmc.2024.060288 | 18,309 experimental performance records; 2,349 materials | 2,349 experimental materials | >748 |
| DDSE v1 | 2023 | *Nano Materials Science* | 10.1016/j.nanoms.2023.08.002 | 5,430 records; 678 materials | 678 materials | 291 sources |
| Bradford SPE | 2023 | *ACS Central Science* | 10.1021/acscentsci.2c01123 | 12,383 conductivity points | 3,195 formulations; 247 polymers | 217 |
| Wu and Li | 2025 | *Acta Phys. Sin.* + ScienceDB | 10.7498/aps.74.20250572; 10.57760/sciencedb.j00213.00172 | 5,970 conductivity; 387 diffusion; 3,094 barriers (barriers not counted as experimental) | not stated | 4,060 |
| Shon and Min | 2023 | *ACS Omega* | 10.1021/acsomega.3c01424 | 4,924 records discussed; OBELiX: >4,000 | not stated as a clean composition count | OBELiX cites 1,457 |
| Laskowski et al. | 2023 | *Energy Environ. Sci.* | 10.1039/d2ee03499a | 1,346 compounds | not stated by the authors (preprint parse 1,059) | over 300 |
| Liverpool / Hargreaves | 2023 | *npj Comput. Mater.* | 10.1038/s41524-022-00951-z | 820 entries | 403 near room temperature | 214 sources |
| OBELiX | 2026 | *Digital Discovery* | 10.1039/d5dd00441a | 599 | 599 entries; preprint parse 500 composition keys | preprint parse 222 DOIs; authors do not lead with a paper count |
| McHaffie et al. | 2025 | *Digital Discovery* | 10.1039/d5dd00052a | 571 with structure; 548 unique structures | 548 structures | preprint parse 283 DOIs |
| Huang battery DB | 2020 | *Scientific Data* | 10.1038/s41597-020-00602-2 | 292,313 battery records; 7,168 conductivity-related, mostly not ionic-resolved | 17,354 chemicals | ~2.2–2.3×10⁵ papers mined |
| Zhang NASICON | 2024 | *ChemSusChem* | 10.1002/cssc.202301284 | 211 | 160 NASICON materials | not stated |
| NASICON text mine | 2023 | *Nat. Commun.* | 10.1038/s41467-023-40669-0 | 475 conductivities | NASICON family only | not stated as a standalone count |
| Na-ion minimal set | 2024 | *Adv. Energy Sustain. Res.* | 10.1002/aesr.202400158 | 182 | not stated | not stated |
| Oxygen-ion set | 2026 | *Scientific Data* | 10.1038/s41597-026-07100-x | 483 materials | 483 | 84 reports |
| CALiSol-23 (liquid) | 2024 | *Scientific Data* | 10.1038/s41597-024-03575-8 | 13,825 | 38 solvents, 14 salts | 27 |
| Gurwell uMLIP benchmark | 2026 | *J. Mater. Chem. A* | 10.1039/d6ta03615e | 15 Li compounds screened; MD on 3 | 15 / 3 | one paper, not a literature extract |

**Table 2. Scope, validation, structure, licence**

| Dataset | Carriers | Properties | NMR vs EIS separated? | Structures | Human audit / stated precision | Licence of the data |
|---|---|---|---|---|---|---|
| IONexp today | Li/Na file is Li and Na; open file also H, K, Mg, Zn, and others | σ total, a little bulk and grain boundary, Ea, D | Columns yes. Measured view is 92.8% EIS-family, 2.9% NMR-family | MP or COD id on 21.3% of measured Li/Na rows. No CIF deposit. Space group on 11.4% | Agent gold, 2,402 rows. Schema: not a human audit. No Wilson number | Open file CC BY. Facts file CC BY 4.0 carrying NC, NC-ND, and all-rights-reserved sources |
| IONexp if the 10k cut is real | Li and Na, crystalline or glass, this_work | Same, if the columns stay filled | Only if NMR rows are actually present in proportion to the claim | Still behind OBELiX unless CIFs are added | Only if a person scores a stratified sample whose Wilson lower bound is ≥ 0.95 | Same two-tier licence, if it is preserved |
| DigBat | Li, Na, and also K, Ag, Mg, Ca, Zn; plus polymers and gels | σ(T), Ea | Method stored; no public NMR-versus-EIS split stated | Structure type on inorganic rows; CIFs not claimed per experimental row | Manual extract and cross-check. No sampling fraction | Article CC BY in OpenAlex. Bulk data licence not stated. No bulk file described |
| DDSE 2.0 | Li, Na, K, Ag, Mg, Ca, Zn; polymers and MOFs added | σ, Ea, phase transitions | not stated | not stated as CIFs | manual compilation, no precision stated | not stated in the instruction paper’s abstract |
| DDSE v1 | same inorganic cations | σ(T), fitted Ea | not stated | structure class | not stated as a numeric audit | article CC BY-NC-ND |
| Bradford | Li, solid polymers | σ(T) | not split | polymer fingerprints, not CIFs | screened against a methods checklist; no row-level precision | CC BY |
| Wu and Li | inorganic, ion not split in the abstract | σ, D, barriers, other properties | not stated | not stated | 692/750 on a convenience sample; Wilson lower bound 0.901 | dataset licence not stated |
| Shon and Min | mixed; ionic filter incomplete | σ, some structure-type tags | no | structure-type tags for a subset, no CIFs | 38-paper spot check in the paper; temperature missing | CC BY-NC-ND |
| Laskowski | Li | σ at or extrapolated to room temperature | EIS; DC excluded | partial ICSD / space group | expert digitizing; no numeric precision | not stated |
| Liverpool | Li | σ(T). Ea dropped from the release | AC impedance only. NMR excluded by construction | family label only | domain researchers checked entries; no numeric precision | academic use; commercial use needs a university licence |
| OBELiX | Li | room-temperature σ, total and bulk when both exist | no NMR column | 599/599 space group and lattice; 321/599 crystallographic files; 292 of those noisy because ICSD is closed | domain-expert curation; no numeric precision | CC BY 4.0 |
| McHaffie | Li | room-temperature σ, some extrapolated | EIS only | 548 unique structures via ICSD codes; CIFs not shipped | author cross-check; no numeric precision | article CC BY-NC. Dataset file on CaltechDATA; CIF rights stay with ICSD |
| Huang | battery chemicals, not SSE-specific | five properties, conductivity ambiguous | no | no | text-mining precision discussed by Shon, not as a 95% Wilson bound | CC BY |
| Zhang NASICON | Na | σ plus synthesis metadata | EIS | lattice parameters as descriptors | manual | not stated (bronze OA article) |
| Oxygen-ion set | O²⁻ | Ea, prefactor | method metadata | structure metadata | Arrhenius equation corrected by the compilers | CC BY-NC-ND |
| CALiSol-23 | Li, **liquids** | σ(T) | n/a | n/a | literature curation | not re-checked for this memo |
| Gurwell | Li, including 6 cathodes | Ea from PFG-NMR vs MD | The paper is an NMR paper. It does not audit the EIS literature | 15 structures, MD on 3 | new measurements on 3 powders, not a literature audit | CC BY-NC |

---

## 3. Is a 10,000-row IONexp the largest experimental solid-state ion-transport dataset?

**No.** Not on the June 2026 DigBat snapshot, and not against Bradford’s polymer file, if “dataset” means experimental conductivity records of solid electrolytes.

DigBat reports 27,645 experimental conductivity entries and 3,816 materials, of which the inorganic module alone is 22,116 entries and 2,902 materials. DDSE 2.0 already had 18,309 experimental performance records on 23 November 2024. Bradford reports 12,383 experimental solid-polymer Li conductivity points under CC BY. A future IONexp of 10,000 measured Li/Na rows is smaller than each of those three author-reported totals. Wu and Li’s 5,970 LLM-extracted conductivity entries are the closest inorganic text-mined file, and they are smaller than 10,000, with a documented sample precision whose Wilson lower bound is 0.90 rather than 0.95.

The current repository is also not that 10,000-row set. The measured Li/Na view is 4,320 rows. The number that is already above 10,000, the 13,466-row open file, includes 3,578 proton-related rows and thousands of non-Li/Na labels.

There are four narrower rankings in which a finished IONexp can be first. Each one has to be the sentence in the abstract, or a reviewer will answer with DigBat.

1. **Downloadable CC BY, row-level, Li and Na, method field filled, facts tier kept separate, human precision bound published.** None of DigBat (no stated bulk file), Liverpool (academic licence), McHaffie (CC BY-NC article, ICSD CIFs withheld), Laskowski (licence not stated), or Shon (CC BY-NC-ND) meet that whole list. Bradford is CC BY and larger, and it is polymers. On **crystalline** Li/Na under that licence-and-audit list, a real 10,000-row cut would be first. The files today are not that cut.

2. **Expert-curated crystalline Li room-temperature conductivity.** The public ceiling is Laskowski’s 1,346 entries and OBELiX’s 599 fully structured entries. A crystalline 10,000-row set clears that ceiling by a wide margin. DigBat’s 2,902 inorganic materials still win on **materials**, and DigBat’s 22,116 inorganic entries still win on **temperature-resolved rows**, unless the 10,000 IONexp rows are also more than 2,902 distinct inorganic compositions. Today’s measured Li/Na file has 743 formulas in 4,320 rows. Scaling rows without scaling compositions will not pass 2,902 materials.

3. **Sodium.** The curated Li sets are almost silent on sodium. The ChemRxiv audit found 35 usable Na room-temperature records in the four curated Li files. Zhang has 211 NASICON records. The *Nature Communications* NASICON extract has 475. DigBat includes sodium and does not say how many. IONexp today has 1,059 Na rows in the Li/Na file and 676 in the measured view, before the polymer filter. A Na-resolved CC BY table with an audit can be the best **open Na** file. It is not, by itself, the world’s largest SSE file.

4. **NMR versus EIS as stored labels.** Liverpool excluded non-impedance data. OBELiX and McHaffie are EIS or total-conductivity tables. Gurwell measured NMR on three compounds and did not compile the literature. IONexp is unusual in having the columns. The measured view contains 125 NMR-family rows. The feature is real. The count is not yet a second dataset.

### Where a 10,000-row IONexp would still lag

- **CIFs and matched experimental structures, versus OBELiX.** OBELiX is 321/599 (53.6%) with atomic positions, and 599/599 with space group and lattice parameters, including an explicit close-match flag. IONexp measured Li/Na is 21.3% with an MP or COD id and 11.4% with a space group. Many of those ids are Materials Project analogues. Extra rows do not fix this. A simulator cannot run the Gurwell protocol on a row that has no atomic positions.
- **Temperature series, versus DigBat and DDSE.** DigBat’s product is σ(T). IONexp’s measured Li/Na file has 290 multi-temperature conductivity groups and no temperature on any of the 931 activation energies.
- **Bulk versus grain boundary.** OBELiX stores both when both exist. IONexp has 67 bulk and 33 grain-boundary rows in the entire Li/Na file, against 5,521 total-conductivity rows.
- **Unique inorganic materials, versus DigBat’s 2,902.** Row inflation by citations, temperatures, and repeated papers is the failure mode the ChemRxiv audit documented for the older Li sets (86% of OBELiX identical to a parent). IONexp’s release note says Liverpool, Laskowski, McHaffie, DigBat/DDSE, and NIST were not copied in. That is a provenance statement, not a DOI-level overlap table. The overlap has not been recomputed in this memo.
- **A published human precision, versus the claim in the brief.** Liverpool, McHaffie, and DigBat describe expert checking and do not publish a Wilson bound either. IONexp is behind its own target, not behind a field that already publishes 95% bounds. Wu and Li are the only group in this census with a numeric sample precision, and that precision does not clear 95%.
- **Sodium balance and polymer leakage.** A title that says Li/Na solid-state, written on the current measured view, describes a table that is 46% polymer, gel, liquid, or MOF by the token filter, and about 6 Li rows per Na row (3,644 / 676 in the measured view).
- **Licence of the best NMR source.** Gurwell et al. 2026 is CC BY-NC. Those activation energies belong in the facts tier, not in the CC BY core.

The defensible sentence, today:

> The 18 December 2026 IONexp snapshot is a CC BY extract of literature transport numbers, 13,466 rows from 1,888 papers, with a public Li/Na table of 7,078 rows and a measured Li/Na view of 4,320 rows from 723 papers. It is larger than OBELiX (599), McHaffie (571), and the Liverpool near-room-temperature composition list (403). It is smaller than DigBat’s June 2026 inorganic module (22,116 entries, 2,902 materials) and smaller than Bradford’s CC BY polymer set (12,383 points). Curated gold is an agent flag. A person has not audited it.

The defensible sentence, if the conditional 10,000-row cut and the Wilson audit both exist:

> Largest public CC BY, row-level, method-resolved experimental Li/Na solid-electrolyte table with a published precision bound and a separate facts tier. Not the largest experimental solid-electrolyte collection: DigBat’s inorganic module is larger, is multi-ion, and is temperature-resolved. Not the most complete crystallographic benchmark: OBELiX still has a space group and lattice parameters on every entry and a crystallographic file on 321 of 599.

---

## 4. Journal impact factors

Clarivate’s Journal Citation Reports released in June 2026 are what publishers, in December 2026, label as the **2025 Journal Impact Factor** (citations in 2025 to items from 2023–2024). The previous column is the **2024 Journal Impact Factor**. This memo did not log in to `jcr.clarivate.com`. Figures come from the publisher page where one was open on 18 December 2026, and otherwise from a university JCR extract that matches those publisher pages.

The bins in the request are out of date. *Nature Chemistry* is not in the 35–50 band. *Nature Computational Science* is not in the 12–16 band. *Joule* sits above *Energy & Environmental Science*. *Matter* has fallen out of the high teens. *Scientific Data* is 7.2, not 5.8–6.9.

| Journal | 2025 JIF | 2024 JIF | Source checked 18 December 2026 |
|---|---:|---:|---|
| *Nature Energy* | 70.1 | 60.1 | Nature Portfolio journal metrics (2025 figure). 2024 figure from the POSTECH library JCR table updated 21 July 2026, same table whose 2025 column matches Nature |
| *Nature Materials* | 38.0 | 38.5 | nature.com/nmat journal metrics, labeled 2025. 5-year JIF 44.6. 2024 from the same POSTECH table |
| *Joule* | 37.1 | 35.4 | cell.com/metrics, column headed JCR (2025), value 37.1. 2024 from POSTECH |
| *Energy & Environmental Science* | 30.5 | 30.8 | RSC journal page, “30.5 (2025)”. 2024 from POSTECH |
| *Advanced Materials* | 29.1 | 26.8 | POSTECH JCR table only. Publisher page not opened |
| *Advanced Energy Materials* | 25.5 | 26.0 | POSTECH, and the same 25.5 on the CSMU library JCR list. Publisher page not opened |
| *Nature Chemistry* | 24.5 | 20.2 | Nature Portfolio journal metrics. 2024 from POSTECH |
| *Nature Computational Science* | 20.3 | — | Nature Portfolio journal metrics, 2025 JIF 20.3, 5-year 21.9. A 2024 figure is not quoted here because it was not on that page |
| *Nature Communications* | 18.1 | 15.7 | Nature Portfolio journal metrics. 2024 from POSTECH |
| *ACS Energy Letters* | 17.5 | 18.2 | POSTECH, matched by an x-mol JCR summary dated 17 June 2026. ACS page not opened |
| *JACS* | 16.6 | 15.6 | POSTECH and the same x-mol summary. ACS page not opened |
| *Matter* | 15.7 | 17.5 | cell.com/metrics, JCR (2025) column. 2024 from POSTECH |
| *Science Advances* | 13.9 | 12.5 | POSTECH 2025 column. A secondary write-up of the AAAS metrics page (June 2026) gives the same 13.9 and a 5-year JIF of 14.8. science.org was not loaded directly |
| *npj Computational Materials* | 13.1 | — | Nature Portfolio journal metrics, 2025 JIF 13.1, 5-year 13.7 |
| *Journal of Materials Chemistry A* | 9.2 | 9.5 | RSC journal page, “9.2 (2025)”. 2024 from POSTECH |
| *Chemical Science* | 8.1 | 7.4 | RSC journal page, “8.1 (2025)”. 2024 from POSTECH |
| *Scientific Data* | 7.2 | — | nature.com/sdata journal metrics, 2025 JIF 7.2, 5-year 9.3 |
| *Chemistry of Materials* | 7.1 | 7.0 | POSTECH and the 17 June 2026 x-mol summary. ACS page not opened |
| *Digital Discovery* | 7.1 | 5.6 | RSC journal page, “7.1 (2025)”. RSC news, 17 June 2026: the 2026 JCR update moved *Digital Discovery* from 5.6 to 7.1 |
| *JCIM* | 6.4 | 5.3 | x-mol summary, 17 June 2026, and the newest column of a second public JCR compilation. ACS page not opened |

*ACS Central Science*, for context on where the 12,383-point polymer set actually landed: 2025 JIF 11.1 and 2024 JIF 10.4 in the POSTECH table. *Nano Materials Science*, where DigBat landed, has no publisher-stated JIF in the pages opened for this memo, so none is quoted.

Nature’s own metrics page warns that a 2-year impact factor is moved by a small number of papers. *Nature Energy* at 70.1 is that kind of number. It is a real Clarivate figure. It is a bad objective function for a dataset.

---

## 5. Package A and Package B, venue by venue

**Package A** is the conditional dataset: 10,000+ measured crystalline Li/Na rows, Wilson lower bound ≥ 0.95 on a human audit, CC BY core, facts-only tier, NMR and EIS stored as different labels, plus the diagnostic physics those columns support (cross-paper spread, NMR versus EIS offset, what is missing). No new multi-structure uMLIP molecular-dynamics campaign. The repository today has none of the model scores, and the measured crystalline count is far below 10,000. Package A judged below is the finished object, not the snapshot.

**Package B** adds a systematic uMLIP molecular-dynamics benchmark on 40 or more Li and Na crystalline structures, run so that it can be compared with Gurwell et al. 2026, and reports failure modes that the smaller paper could not: a bias between NMR and EIS targets, and a sodium transfer failure.

Gurwell et al. already did the following, in *Journal of Materials Chemistry A*, 12 November 2026, CC BY-NC: 18 potentials, structural and NEB screening on 15 Li compounds of which 6 are cathodes, and Arrhenius molecular dynamics against new ⁷Li PFG-NMR on **three** electrolytes. MACE and ORB did better than CHGNet and M3GNet. LAGP was poorly described by every model they took forward. They conclude that diffusion accuracy is system-dependent and that long trajectories are still expensive, which is why they screened with NEB before spending MD. Package B is therefore not “Cameron’s JMCA protocol applied to a few more compositions”. The protocol’s expensive leg was three materials. Forty crystals, with sodium, and with EIS targets kept in a separate column from NMR targets, is a new campaign. A rerun of ten sulfides will be reviewed as an incremental follow-up to a paper from the same group, five weeks old as of this memo.

Odds below are editorial judgments about article type and about where similar papers have actually landed. They are not acceptance rates. No journal in this list has published an acceptance rate that this memo could verify, so none is invented.

Scale used: **home** (the article type matches and similar papers live here), **plausible** (a strong version is reviewed on the merits), **long shot** (the journal sometimes publishes adjacent work, and this package is missing the thing that got those papers in), **wrong journal** (the journal’s recent bar is a different kind of result).

### 5.1 Nature Energy (70.1), Nature Materials (38.0), Nature Chemistry (24.5)

Article type: research article, or a review/perspective that the editors asked for. These journals do not have a data-descriptor track.

Package A: **wrong journal.** A audited table, however large, is the kind of paper *Scientific Data* and *Digital Discovery* exist to publish. *Nature Energy* publishes work that changes devices, manufacturing, or the direction of an energy technology. *Nature Materials* publishes a materials mechanism or a class-defining result. *Nature Chemistry* publishes chemistry. Dataset size has not been the ticket: the largest collection in this census, DigBat, is in *Nano Materials Science*.

Package B: **wrong journal** for a benchmark that reports universal potential failure, and **long shot** only if the failure mode is tied to a false materials choice that experimental groups are currently making, with a demonstration that changes a device-relevant conclusion. Gurwell’s own result, that uMLIPs are system-dependent on three electrolytes, went to *Journal of Materials Chemistry A*. Multiplying the sample by ten does not move the venue to *Nature Energy* unless the scientific claim changes. *Nature Chemistry* is the wrong desk for a force-field benchmark.

### 5.2 Energy & Environmental Science (30.5)

Article type: Paper. The stated bar on the RSC page is agenda-setting energy research. First decision time listed on the journal page: 8 days to a first decision, 40 days when the paper is reviewed. Most of the filter is editorial.

Package A: **wrong journal.** The precedent people will cite is Laskowski et al., *Energy & Environmental Science* 2023, which included a 1,346-compound table. That paper identified a candidate and made a superionic thioborate. The table was the label set, not the paper. A 10,000-row compilation with no new conductor and no new design rule does not meet the bar that paper met.

Package B: **long shot.** EES will look at a computational result that tells the field to stop trusting a screening method, because Laskowski shows the editors will publish data-driven SSE work. They will ask for the experimental consequence. “Forty potentials miss sodium” is a *Nature Computational Science* sentence. “Here are the false positives your shortlist is full of, and here is the measurement that shows it” is an EES sentence. Package B as specified does not include a new synthesis. Without that, or without a result of equal practical force, EES is a polite desk reject dressed up as a high-IF target. It is the highest IF with a real precedent, and the precedent is not the package that is being proposed.

### 5.3 Advanced Energy Materials (25.5), Advanced Materials (29.1), Matter (15.7), Joule (37.1)

Article types: research article. *Joule* also runs shorter Reports and commentary. *Matter* runs articles, perspectives, and previews. None of these is a data journal. *Joule*’s 2025 JIF (37.1) is higher than EES. *Matter*’s 2025 JIF (15.7) is lower than *Nature Communications*. The request’s “17–30” bin does not describe this row.

Package A: **wrong journal** for *Advanced Materials* and *Joule*, **long shot** for *Advanced Energy Materials* and *Matter*. AEM publishes a large SSE literature and will occasionally take a data-driven survey if the figure changes materials choice. A table with a careful audit is still a data paper. *Matter* has published resources when the resource changes how a materials problem is posed; the audit would have to be the result, and the CIF gap against OBELiX would be the first review comment.

Package B: **plausible** at *Advanced Energy Materials* and *Matter* if the failure mode is written as a materials result (which families, which ion, which measurement, what to do instead). **Long shot** at *Joule*, which has the impact factor people want and a bar closer to EES than to a methods journal. **Wrong journal** for *Advanced Materials* unless the paper is about a materials class, not about potentials. AEM at 25.5 is a higher IF than *Nature Computational Science* and a worse topical fit. Fit should win. A rejection from AEM costs a round trip and does not raise the paper.

### 5.4 Nature Communications (18.1), Nature Computational Science (20.3), Science Advances (13.9)

Article type: research article. *Nature Computational Science* also runs analysis and perspective. *Nature Communications* does not offer a *Scientific Data*-style data descriptor. A 10,000-row table has to be the evidence for a result, or it is an over-long article.

Package A: **long shot** at *Nature Communications*, **wrong journal** at *Nature Computational Science* until there is a computational result, **long shot** at *Science Advances*. The *Nature Communications* NASICON paper (475 conductivities, new compounds, a composition rule, 197 citations in OpenAlex) is the template. Package A has no new compound and no rule unless the NMR/EIS offset is large, pre-registered, and stable across families. The cross-paper floor already in the repository (0.36 decades, 11 formulas) is too thin to carry that claim alone. *Science Advances* asks for a result of broad significance. An audit of a specialist literature is broad only if the bias changes battery practice outside the SSE modeling community.

Package B: **plausible**, and this is the highest tier where the package is the kind of article the journal prints.

- *Nature Computational Science* (20.3) is the best match. The claim is a benchmark result: uMLIPs fail in a way that is systematic, the failure is worse for sodium, and NMR targets and EIS targets are not interchangeable labels. The journal’s bar is that the benchmark changes what computational groups do next, that the baselines include the models Gurwell already ranked, and that the split does not leak the same paper into train and test. OBELiX already showed that a random split on this literature is flattering. Vakal and Laar, unreplicated, report the same thing. A Package B paper that reports a random-split MAE will be rejected.
- *Nature Communications* (18.1) is equally plausible if the same result is written for experimental readers: how large the NMR–EIS offset is, which families, what it does to a shortlist. Slightly lower IF, broader readership, more likely to be read by the people who measure pellets.
- *Science Advances* (13.9) is a weaker target than both. The IF is lower and the computational-benchmark identity is less sharp.

*Nature Computational Science* at 20.3 is the highest **realistic** impact factor for Package B. It is not a safe home. Gurwell’s three-material MD paper just went to *Journal of Materials Chemistry A*. The step up has to be visible in the design: sodium included, 40 or more crystals actually run as molecular dynamics rather than as NEB proxies, NMR and EIS scored separately, and the error compared with the experimental floor rather than with zero.

### 5.5 JACS (16.6), ACS Energy Letters (17.5), Chemical Science (8.1), npj Computational Materials (13.1)

Package A:

- *npj Computational Materials* is **plausible**, and it is the highest venue where a dataset-plus-diagnostic paper has a direct precedent. Hargreaves et al. published 820 curated conductivities and a classifier here. The 2025 JIF is 13.1, above *Journal of Materials Chemistry A*. A Package A paper that stops at the table, with no baseline and no leakage-aware split, is thinner than Hargreaves and belongs one tier down. A Package A paper that reports the NMR/EIS offset and a honest baseline is a fair *npj* submission.
- *Chemical Science* (8.1) is **plausible** as an Edge Article if the chemistry of the bias is the story. The IF does not justify preferring it to *npj* or to *Digital Discovery*.
- *JACS* is the **wrong journal**. *JACS* publishes new chemistry. A compilation will be returned.
- *ACS Energy Letters* (17.5) is a **long shot** and a format problem. Letters are short. A data paper does not fit. One figure, the offset, with the table in the supporting information, can be a letter. The audit and the schema then have nowhere to live, which means the dataset still needs its own paper.

Package B:

- *npj Computational Materials*: **home**, if *Nature Computational Science* and *Nature Communications* decline. Appropriate, citable, and no longer the highest realistic IF once the MD campaign exists.
- *ACS Energy Letters*: **plausible** as a short letter on the failure mode, with the 40-structure table in the supporting information and the dataset paper elsewhere. Do not make the letter the only publication. The dataset will be unusable from a letter’s SI.
- *Chemical Science*: **plausible** and a step down in IF from *npj*. Worth it only if the NMR assignment chemistry needs the length of an Edge Article.
- *JACS*: still the **wrong journal**, unless a new compound is the result. Package B does not contain one.

### 5.6 Scientific Data (7.2), Journal of Materials Chemistry A (9.2), Chemistry of Materials (7.1), JCIM (6.4), Digital Discovery (7.1)

Package A:

- *Scientific Data* is the **home** for the dataset. Article type: Data Descriptor. The bar is reuse: stable files, a licence that a reader can apply, a limitations section, and technical validation. The journal has just published an oxygen-ion conductor set (483 materials, 2026) and previously published CALiSol-23 and the Huang battery database. IONexp’s two-licence design is the kind of thing this journal will ask about, and it is also a reason to choose it: the facts tier needs a careful data descriptor, not a sentence in a letter. The 2025 JIF is 7.2. That is higher than the “about 6” figure in the brief. It is still the right journal.
- *Digital Discovery* is the other **home**, and the right place if the paper wants to lead with the audit and a leakage-aware baseline rather than with the file. OBELiX and McHaffie both landed here in 2025–2026, with smaller and cleaner sets. A 10,000-row paper that is sloppier than OBELiX on structures will be compared with OBELiX in the same journal and will lose that comparison. IF 7.1, up from 5.6.
- *Journal of Materials Chemistry A* (9.2) is **plausible** for a diagnostic-physics paper and a poor place to hide a data release. Gurwell’s benchmark just occupied this journal. A second paper from the same effort that is “the dataset behind the benchmark” will be read as a companion, which is fine, and as a repeat, which is not, if it re-reports the three-electrolyte MD.
- *Chemistry of Materials* (7.1) is **plausible** and similar in IF to *Scientific Data* and *Digital Discovery*. Choose it when the chemical taxonomy (families, polymorphs, bulk versus grain boundary) is the result. Do not choose it to chase an impact factor; there is no impact-factor gain relative to *Scientific Data*.
- *JCIM* (6.4) is **plausible** only for a methods paper about the extraction, the licence split, and the audit statistics. The SSE physics will be peripheral for the readership. It is the lowest IF in the realistic set. It is not a consolation prize worth a rewrite.

Package B at this tier: **home** at *Digital Discovery* or *npj Computational Materials* (the latter is in the previous section), and **plausible** at *Journal of Materials Chemistry A* as an extension of Gurwell. Submitting Package B to *JMCA* after Gurwell is the safe, lower-IF outcome. It should be the fallback, not the plan, if the 40-structure campaign actually gets finished.

### 5.7 The ranking in one page

| Package | Highest realistic journal | 2025 JIF | What “realistic” assumes | Do not spend a submission on |
|---|---|---:|---|---|
| A, finished audit, honest scope | *npj Computational Materials* if a baseline and the NMR/EIS diagnostic are in the paper. Otherwise *Scientific Data* or *Digital Discovery* | 13.1, or 7.1–7.2 | The 10k rows are the crystalline `this_work` cut, the Wilson sample exists, and the abstract does not say “largest in the world” | *Nature Energy*, *Nature Materials*, *Nature Chemistry*, *Joule*, *EES*, *Advanced Materials*, *JACS* |
| B, 40+ structures actually run as MD, Na included, NMR and EIS scored apart | *Nature Computational Science*. *Nature Communications* is the same tier for a battery audience | 20.3, or 18.1 | The result is a failure mode Gurwell’s three electrolytes could not establish, compared with the experimental floor, with leakage-aware splits | *Nature Energy*, *Nature Materials*, *Nature Chemistry*. *EES* and *Joule* only if an experimental consequence is added; that is a different paper |

*ACS Energy Letters* (17.5) is a short satellite, not the data paper. *Advanced Energy Materials* (25.5) is a possible materials-audience version of Package B and a likely reject for Package A. Impact factor alone would pick AEM over *Nature Computational Science*. The article that gets reviewed is the second one.

---

## 6. The five deliverables that change the journal

These are the gaps between the files on disk and a paper that can sit in *Nature Communications*, *Nature Computational Science*, *Matter*, *ACS Energy Letters*, or *Energy & Environmental Science*. Three of them are also required for a strong *Scientific Data* paper. Two of them are the high-IF increment. None of them is “add more rows until the title says 10,000”.

**1. Freeze the denominator, in the file, before writing the abstract.**  
Add an explicit scope flag and publish the counts: crystalline or glass Li/Na, `this_work`, experimental, with polymers, gels, liquids, proton conductors, cited values, and computed values in named side tables. Today a reader can construct several different “sizes” from 1,176 to 13,466. A *Scientific Data* reviewer will do exactly that. A *Nature* reviewer will stop at the first inconsistent number. This deliverable is required at every journal on the list. It is not optional polish.

**2. A human audit with a pre-registered Wilson bound.**  
Cameron Gurwell, or another experimentalist who can read an impedance plot and an NMR section, scores a stratified random sample. Report *n*, the error taxonomy (wrong phase, bulk taken as total, citation entered as this_work, unit error, NMR entered as EIS), and the Wilson lower bound. Agent gold can stay as a column named for what it is. It cannot be the audit. Clearing a lower bound of 0.95 at a 2% error rate takes on the order of 250 scored rows; scoring 73 perfect rows meets the formula and will not persuade a referee that 10,000 rows were checked. Publish the sample identifiers so the bound can be recomputed. This deliverable is what turns the brief’s “≥95% verified” sentence from a wish into a result. *Scientific Data* will require some version of it. High-IF journals will require it the moment the abstract says “verified”.

**3. Make the method split and the temperature split usable.**  
Every conductivity row needs bulk, total, or grain-boundary, or an explicit “authors did not say”. Every Ea needs the method class and the temperature window of the fit. Today 931 measured Ea rows have no temperature, and 3,917 of 4,320 measured rows are labeled EIS, which is only informative if the unlabeled and the NMR rows are a deliberate residue rather than a default. The diagnostic paper is the distribution of Ea(NMR) − Ea(EIS) on materials where both exist, set next to the 0.08 eV cross-paper EIS floor already computed for 16 materials. If that paired subset is a few dozen materials, say so and stop. Do not call a 125-row NMR bucket a universal bias. This deliverable is the difference between a file and a physics result. It is the piece that makes Package A plausible at *npj Computational Materials* and, if the offset is large and stable, a long-shot *Nature Communications* paper without any molecular dynamics.

**4. A structure column a simulator can trust, with missingness kept honest.**  
For each crystalline row: experimental space group and lattice parameters when the paper reports them; a CIF or an ICSD/COD identifier when the atomic positions belong to that sample; and a flag when the only available crystal is a Materials Project analogue. OBELiX’s 321 files, 292 of them deliberately noisy because ICSD forbids redistribution, are the comparison a referee will make. Matching OBELiX on every one of 10,000 rows is not realistic and is not required for *Scientific Data*. It is required for Package B, because a molecular-dynamics benchmark on an unmatched structure is a different material from the experiment. Shipping Package B on the current 21% link rate would repeat the known failure mode of this literature: conductivity from one sample, geometry from another.

**5. The molecular-dynamics campaign, designed as a test rather than as a leaderboard.**  
Forty or more Li and Na crystals, both ions in numbers large enough to support a transfer claim, full Arrhenius molecular dynamics on the models that survive a Gurwell-style NEB screen, NMR targets and EIS targets scored in separate columns, error reported against the experimental floor (0.36 decades, 0.08 eV) rather than against zero, and splits that keep a paper and a composition on one side. Include the three Gurwell electrolytes as a sanity check, and do not let them dominate the mean. Pre-register the failure tests: sodium versus lithium, oxide versus sulfide, disordered versus ordered, NMR target versus EIS target. A mean absolute error table is what *Journal of Materials Chemistry A* already printed. A pre-registered failure mode is what *Nature Computational Science* can print.

Deliverables 1–3 are the *Scientific Data* / *Digital Discovery* / *npj* paper. Deliverable 4 at partial coverage belongs in that same paper, as a missingness table. Deliverables 4 (on the benchmark subset) and 5 are the high-IF paper. They should be a second manuscript. Putting both in one file makes a data descriptor too speculative and a computational paper too long.

### Is the extra work worth it?

Ship Package A. Do not hold it for Package B.

The dataset paper is late relative to the platforms that already exist, and it is early relative to a 40-structure MD campaign that has not been run. DigBat already occupies “largest collection”. OBELiX already occupies “best crystalline Li benchmark with structures”. Gurwell already occupies “uMLIPs versus ⁷Li PFG-NMR”, as of 12 November 2026, in *Journal of Materials Chemistry A*. Waiting to attach an unfinished MD campaign to the data release gives those papers more time and does not move IONexp into *Nature Energy*. *Nature Energy* is the wrong journal for both packages.

Package B is worth doing as a **second** paper if, and only if, the campaign will actually be finished: sodium included, molecular dynamics on the 40 structures rather than NEB on 40 and MD on 3, and the tests pre-registered. That paper’s honest ceiling is *Nature Computational Science* (2025 JIF 20.3) or *Nature Communications* (18.1). The step up from *Scientific Data* (7.2) is real. The step from there to EES (30.5) or *Nature Energy* (70.1) is a different project, one that needs an experimental consequence these two packages do not contain.

If the MD work is likely to stop at another ten lithium sulfides, it will not clear the journal Gurwell has not already cleared. In that case the months are better spent on the audit, the denominator, and the NMR/EIS pairing, which are what make the data paper citeable. A citeable CC BY file at *Scientific Data* or *Digital Discovery* beats a rejected high-IF draft that still has no public audit.

Practical order:

1. Lock the scope flag and the public counts (deliverable 1).  
2. Run the human audit and publish the bound (deliverable 2).  
3. Submit the data descriptor to *Scientific Data*, or the audit-and-baseline paper to *Digital Discovery*. Name the comparisons in section 3 so a reviewer does not have to.  
4. Start Package B only against a written protocol. Submit that paper to *Nature Computational Science* or *Nature Communications* when deliverables 4 and 5 exist. Keep *npj Computational Materials* as the fallback. Keep *ACS Energy Letters* as a short companion if a single failure-mode figure is sharp enough, not as the data release.  
5. Do not submit either package to *Nature Energy*, *Nature Materials*, *Nature Chemistry*, or *JACS*.

---

## 7. Sources and limits

**Repository recount, 18 December 2026.** Python `csv` reads of the three files named at the top. Facts-file overlap: DOI, lower-cased, plus property, plus value rounded to six decimal places, intersected with the open file, result 0. Polymer token filter and Wilson arithmetic are defined in sections 1.2 and 1.6 so they can be repeated. `material_class` is a heuristic. Family totals are exact string matches on that column, not a crystallographic classification.

**Papers and records opened or resolved the same day.** OpenAlex works API for every DOI in Table 1 (year, venue, licence string, citation count). Crossref returned the McHaffie record, including the CC BY-NC 3.0 licence, before the API rate-limited further requests; the remaining bibliographic fields were taken from OpenAlex and from the publisher HTML. Full text or landing-page text was read for OBELiX, McHaffie, Hargreaves, Laskowski (landing text), DigBat, DDSE v1, DDSE 2.0, Bradford, Shon and Min, Huang, Wu and Li (ScienceDB record, institute database page, and the *Acta Physica Sinica* HTML), Gurwell (article HTML and the stated dates), the oxygen-ion *Scientific Data* abstract, the NASICON *Nature Communications* article, Zhang et al. *ChemSusChem*, the 182-point Na paper, CALiSol-23 via the OpenAlex abstract, and the Vakal and Laar ChemRxiv PDF. Starrydata and PoLyInfo counts come from their public manuals and the PoLyInfo datapoint page.

**Impact factors.** Publisher pages: Nature Portfolio journal metrics; *Nature Materials* and *Scientific Data* journal-metrics pages; Cell Press metrics for *Joule* and *Matter*; RSC journal pages for *Energy & Environmental Science* (30.5), *Journal of Materials Chemistry A* (9.2), *Chemical Science* (8.1), and *Digital Discovery* (7.1); RSC news, 17 June 2026, for the *Digital Discovery* move from 5.6 to 7.1. Secondary JCR tables, used where a publisher page was not opened and only when the 2025 column agrees across at least two compilations or with a publisher page for the same release: POSTECH library list updated 21 July 2026; x-mol chemistry list dated 17 June 2026; CSMU library list for the energy-and-fuels category. *Science Advances* 13.9 is the POSTECH 2025 column, consistent with a secondary account of the AAAS metrics page. No figure was taken from an unlabeled search snippet.

**Not done, and not guessed.** A live login to Clarivate. A bulk download of DigBat, which the paper does not offer, so DigBat’s Li/Na split and its row-level NMR fraction remain “not stated”. A recomputation of DOI overlap between IONexp and Liverpool, Laskowski, OBELiX, McHaffie, or Shon. A CIF-by-CIF check of the 919 structure links. A human re-score of any IONexp row. Confirmation of the CaltechDATA licence badge beyond the paper’s CC BY-NC licence and the data record’s existence. A publisher-stated impact factor for *Nano Materials Science*.

**Preprint hygiene.** Vakal and Laar are cited only for their own parses and are marked as not peer reviewed. Their collapsed total of 1,481 compositions is not used as the denominator anywhere in the ranking. Author counts are.

The ranking can move. DigBat is a living website, and the paper’s own June 2026 snapshot is the number used here. A later DigBat release with a public bulk file and a licence would close the one ranking IONexp can still win, the downloadable CC BY ranking, if that file is CC BY and larger. Anyone resubmitting this comparison should replace the June 2026 DigBat line with the snapshot date they can actually download.
