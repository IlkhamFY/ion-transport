# IONexp landscape and strategy

Counts below were computed from the tables in this checkout on 18 December 2026 (`data/ion_transport_open.csv`, `data/ion_transport_LiNa_open.csv`, `data/ion_transport_facts.csv`, `data/gold_targets.csv`, `data/validation_cross_paper.csv`, `docs/data/repro/stats.json`). Literature facts are limited to the works verified in `docs/ionexp_additional_references.md`. This note is a strategy document for the manuscript. It is not a data release, and it does not change the tables.

## 1. Position

IONexp is a literature table of experimental ion transport, with the model scores still empty on purpose. The open CC BY file holds 13,466 rows from 1,888 papers (1,880 with a DOI) and 1,651 formulas. The lithium and sodium slice holds 7,078 rows, 1,044 papers, and 1,052 formulas. Of those, 4,320 rows are the measured view (723 papers, 743 formulas). Tier A is 1,407 rows from 286 papers. Curated gold is 2,402 rows. An agent checked those rows. A person has not. `data/gold_targets.csv` lists 33 materials and marks 21 for scoring. `docs/data/leaderboard/README.md` says the potential runs are still going, and that fixture numbers do not belong there.

The number 13,466 is the wrong headline. It mixes every stored ion (Li 6,024, Na 1,109, and large blocks of H, K, Mg, and others in the open file), polymers, cited values, and 203 computed rows. The manuscript that can stand next to OBELiX, the McHaffie structure-conductivity table, the Liverpool ionics set, and Gurwell et al. is narrower: lithium and sodium, a recorded measurement method, and a crystalline subset whose activation energy is labeled as EIS Arrhenius or as an NMR experiment.

That narrower object is also the one Gurwell et al. can actually score. Their J. Mater. Chem. A paper (preprint DOI `10.26434/chemrxiv.15002480/v1`, version of record `10.1039/d6ta03615e`) runs 18 universal machine-learning interatomic potentials from four families (CHGNet, M3GNet, MACE, ORB) and compares Arrhenius activation energies from nanosecond molecular dynamics with their own 7Li pulsed-field-gradient NMR on LAGP, LGPS, and the tin analogue LSnPS. IONexp is the literature side of that comparison, extended past three lithium compositions, with sodium included and with EIS kept in a separate column from NMR. OBELiX, McHaffie, and Liverpool do not provide that column.

## 2. Comparison matrix

| Project | What it is | Ions | Scale (as published) | Properties | NMR vs EIS | Structure | Licence and access |
|---|---|---|---|---|---|---|---|
| IONexp open file | Literature harvest, CC BY articles only | Li, Na, and other ions in the 65-column file. The 22-column public slice is Li/Na | 13,466 rows / 1,888 papers. Li/Na slice 7,078 / 1,044. Measured Li/Na view 4,320 | `sigma_total`, `sigma_bulk`, `sigma_gb`, `Ea`, `D_NMR`, `D_other`. `D_tracer` exists only outside the Li/Na slice (9 open rows, 8 of them Mg) | `ea_method_class` stores EIS Arrhenius, VTF, NMR spin-lattice, NMR T1rho, PFG, two-region, unknown | `structure_id` on 1,541 Li/Na rows (1,505 `mp-`, 36 `cod`). No CIF in the repository | Open file CC BY 4.0 (`LICENSE`). Row licence is `cc by` |
| IONexp facts file | Numeric facts from articles that are not CC BY. Kept out of the 13,466 | Li 1,063, Na 292 | 1,355 rows, 265 articles. Overlap with the open file on DOI + property + value rounded to 6 decimals: 0 | Mostly `sigma_total` (1,041) and `Ea` (304). Diffusivity: 2 | `method` empty on 1,183 rows. No `ea_method_class` column | `structure_id` empty on all 1,355 rows | File released CC BY 4.0. Source articles: CC BY-NC 544, CC BY-NC-ND 535, all rights reserved 276. 231 rows would pass a mechanical Tier A gate and are not promoted |
| OBELiX (Therrien et al., Digital Discovery 2026) | Expert-curated lithium SSE table aimed at conductivity prediction | Li | 599 entries in the paper; CIF for 321 | Room-temperature ionic conductivity. Total, and bulk when both were reported | Not a method-resolved Ea table | Composition, space group, lattice parameters, Z. CIF when atomic positions existed. Built from Liverpool and the Laskowski compilation; 256 entries also sit in McHaffie, 238 of those also in Laskowski | GitHub `NRC-Mila/OBELiX` is CC BY 4.0 (GitHub license API, 18 December 2026). Paper also points at a Kaggle mirror |
| McHaffie et al., Digital Discovery 2025 | Largest structure-paired experimental Li conductivity table they claim, used to classify superionic conductors | Li | 548 distinct Li compounds in the paper. Conductivities from text and from digitized Arrhenius plots, extrapolated to room temperature when needed | Ionic conductivity from EIS. One value per collapsed structure (median when duplicates remain) | EIS only, by construction | ICSD structure matched on article DOI where possible, else manual match on stoichiometry, space group, and lattice parameters. Non-crystalline compositions excluded | Paper is the citable record. A CaltechDATA deposit is described in the paper. This note does not treat that dataset DOI as Crossref-verified |
| Laskowski, McHaffie, and See, Energy Environ. Sci. 2023 | Semi-supervised screen of Li-containing structures, with experimental conductivities as labels | Li | The paper screens on the order of 26,000 structures and discusses an experimental label set used to score clusters. OBELiX treats a Laskowski compilation as a parent of its own table. This repository does not contain that compilation, and this note does not assign it a row count | Experimental conductivity labels for learning. Activation energies appear in the experimental follow-up on Li3BS3, not as a public NMR/EIS resource | Not a method-resolved transport table | Descriptor clustering over crystal structures, then bond-valence and NEB screens | Journal article. The release checklist names the Laskowski compilation as something this pack did not copy |
| Liverpool ionics (Hargreaves et al., npj Comput. Mater. 2023) | Expert-curated Li solid-electrolyte conductivities | Li | 820 entries, 214 sources. 403 unique compositions with a conductivity near room temperature (15 to 35 C). Temperature span of the whole set: 5 to 873 C | Ionic conductivity by a.c. impedance. Bulk and total are mixed because papers often fail to say which | Impedance. No NMR column | Composition plus an expert structural family. Placed against ICSD with the element movers distance. No per-row CIF in the paper's description of the csv | Academic use from the Liverpool page. Commercial use needs a University of Liverpool licence. The paper says the same thing in its data-availability statement |
| Gurwell et al., J. Mater. Chem. A 2026, and `Camgur/uMLIPs-Li-SSE` | uMLIP benchmark against 7Li PFG-NMR and DFT, not a literature database | Li | 15 compounds: 6 ordered electrolytes, 3 disordered electrolytes, 6 cathodes. Full diffusion Arrhenius fits on LAGP, LGPS, and LSnPS. 18 potentials | MD diffusivity and Ea. Also relaxation error, DOS, intercalation voltages, NEB barriers | The experimental target is PFG-NMR on powders the authors measured or purchased. EIS is discussed as the grain-boundary-sensitive observable they are trying not to use as the target | Structures from the ICSD. Partial occupancies ordered with the Supercell program before MD. 2x2x2 cells, 50 ps Berendsen equilibration, 1 ns NVT Nose-Hoover, 1 fs step, 300 to 1200 K in 50 K steps. MSD fits with R-squared below 0.99 dropped | ChemRxiv preprint states CC BY 4.0. GitHub `Camgur/uMLIPs-Li-SSE` has no licence detected by the GitHub API. Cite the J. Mater. Chem. A version of record |
| Vakal and Laar, ChemRxiv, 16 November 2026 | Audit of public Li conductivity datasets, plus a patent extraction trial. Preprint, not peer reviewed | Li, in the datasets they could download | They report merging Liverpool, Laskowski, McHaffie, OBELiX, and a text-mined Shon and Min set. After their normalization, four curated sets shrink from 3,336 nominal entries to 1,481 unique compositions from 540 papers. 86% of OBELiX records are copies of parent records, on their accounting | Conductivity. They also compare activation-energy spread with a laboratory round-robin | Their point is duplication, paper-level offsets, and leakage under random splits | They re-extract and normalize compositions. They are not a new structure resource | Preprint. Use their numbers as their numbers. IONexp was not one of the five sets in that merge |

`docs/RELEASE_CHECKLIST.md` also names DigBat / DDSE and NIST as compilations that were not copied. This repository does not contain their files, schemas, or DOIs. They stay out of the matrix until someone verifies a primary record.

### Where IONexp is actually different

OBELiX wins on crystallography: a CIF, a space group, and a conductivity that a person tried to attach to that same sample. McHaffie wins on the same axis inside ICSD, and is explicit that every conductivity is EIS, including values digitized from Arrhenius plots and extrapolated to room temperature. Liverpool wins on expert family labels and on stating the temperature of each conductivity, at the cost of mixing bulk and total and of a non-commercial licence. Gurwell wins on protocol: one NMR method, one MD setup, error bars from GEMDAT, and a public statement that LAGP is missed by every potential they tried while LGPS and LSnPS are not.

IONexp is the table that can ask the question those projects leave split across papers. It stores lithium and sodium. It stores total, bulk, and grain-boundary conductivity as different properties. It stores an activation energy with `ea_method_class` left in the class the paper used, rather than shifted onto a common scale (`data/schema.json`). It stores diffusivities. It separates CC BY rows from rows whose source article is NC, NC-ND, or all rights reserved. None of the neighbors do all of that at once.

The differentiation collapses if the manuscript treats 7,078 lithium and sodium rows as a benchmark set. On the lithium and sodium slice, 3,967 formulas are empty (56.0%). `material_class` has 152 distinct strings. A regex over polymer, gel, liquid, ionic-liquid, ionogel, and MOF labels matches 3,407 of 7,078 rows. Five journal strings alone, `Materials (Basel, Switzerland)`, `Polymers`, `Nanomaterials (Basel, Switzerland)`, `Molecules (Basel, Switzerland)`, and `Membranes`, account for 2,523 rows. The top eight journals account for 3,870 rows (54.7%). That is what a CC BY harvest looks like. The canonical discovery papers are the complement: `10.1038/nmat3066` (Kamaya, LGPS), `10.1002/anie.200701144` (Murugan, LLZO), and `10.1002/anie.200703900` (Deiseroth, Li6PS5X) occur in zero rows of the open file and zero rows of the facts file.

Use the open file to study the open literature. Use a crystalline, method-resolved subset to score potentials. Say which one the sentence is about.

## 3. Blind spots in this repository

`scripts/` and `tests/` are absent. The only code is `code/loader.py`, which reads `data/ion_transport_open.parquet` and can filter `tier`, `property`, `ion`, `linked_only`, and `measured_only`. There is no test that the Tier A flag matches a written predicate, and no test that `docs/data/` matches `data/`. The csv, parquet-adjacent csv, schema, counts, and gold file under `docs/data/` do match `data/` by SHA-256 today. That is a fact about this checkout, not a check that will keep them matched.

### 3.1 The schema describes a projection, and it names the wrong dropped fields

`data/schema.json` documents 22 fields. Those 22 fields are exactly the header of `data/ion_transport_LiNa_open.csv`. `data/ion_transport_open.csv` has 65 columns and 13,466 rows. `docs/DATA.md` says the public tables drop `snippet`, `curation_reason`, and `curation_batch`. Those three names do not occur as columns. The columns a benchmark needs, and that the schema does not define, include:

`paper_off_scope`, `formula_parsed`, `sample_form`, `value_raw`, `header_raw`, `source`, `location`, `approximate`, `confidence`, `qc_reasons`, `linked`, `structure_source`, `mp_ehull_eV`, `cod_spacegroup`, `vol_per_fu_A3`, `pmcid`, `licence_split`, `link_type`, `parent_formula`, `parent_distance`, `flag_review_table`, `flag_not_cation_or_not_transport`, `arrhenius_inconsistent`, `gel_flag`, `paper_computed_class`, `legacy_record_id`, `formula_raw`, `material_key_type`, `dopants`, `formula_quarantine`, `is_cited_value`, `group_id`, `group_n`, `group_weight`, `measured_group_n`, `measured_group_weight`, `spacegroup`, `crystal_system`, `polymorph_conflict`, `cross_paper_copy`, `link_relabelled_exact`, `structure_link_cleared`, `licence_tier`.

`arrhenius_inconsistent` is false on all 13,466 rows. It should be deleted or defined. `confidence` runs from 0.5 to 1.0 on the open file and is invisible in the 22-column slice and on the site.

The lithium and sodium slice is the open file restricted to `ion` in {Li, Na} and `paper_off_scope` false: 7,078 rows. The open file has 55 further Li/Na rows with `paper_off_scope` true (7,133 Li/Na rows in total). Anyone who filters the 65-column file on ion alone will silently add those 55.

### 3.2 Tier A is not a predicate you can recompute

Every Tier A row in the open file has `context_role = this_work`, `measured_only = true`, `approximate = false`, `paper_off_scope = false`, `curated_gold = true`, and `is_cited_value = false`. Those flags are necessary. They are not sufficient. The same five flags (`this_work`, measured, not approximate, on scope, curated gold) are true on 2,366 rows, of which 1,407 are Tier A and 959 are Tier B. Tier A also contains confidence values other than 1.0 (1,264 at 1.0, 108 at 0.75, 34 at 0.6, 1 at 0.9), 497 empty formulas, 1,088 empty structure ids, and 2 rows with `formula_quarantine` true. `paper_computed_class` on Tier A is `experimental` (1,073) or `mixed` (334). Source is `table` on 1,381 and `text` on 26.

`docs/DATA.md` calls Tier A the stricter cut and does not give the rule. Until the rule is code, with a test, Tier A is a label. The manuscript should not describe it as a reproducible gate.

`measured_only` is also easy to misuse. `data/schema.json` says the value is false when every in-scope row of the paper is a citation, and that the measured view is the complement. In the lithium and sodium slice that complement is 4,320 true versus 2,758 false. Inside the measured view, `context_role` is still `cited` on 531 rows and `computed` on 120 rows. "Measured view" means "the paper is not citation-only." It does not mean "this row is a measurement from this paper."

### 3.3 Formulas, keys, and family labels

`formula` is empty on 3,967 of 7,078 lithium and sodium rows. `schema.json` says the formula is empty when `formula_quarantine` is true. Quarantine is true on 128 open rows and on 60 lithium and sodium rows. The empty formulas are mostly something else: among lithium and sodium rows with an empty formula, `material_key_type` is `name` on 3,857, `rejected` on 60, `dopant_unresolved` on 49, and `acronym` on 1. The key is often a name string (`material_key_type = name` on 4,736 of 7,078). Joins on `formula` drop more than half the slice. Joins on `material_key` mix stoichiometry keys with names.

`material_class` is a heuristic, and the file says so. The long tail is one paper, one label: `chitosan-g-PEG gel`, `PVDF-HFP GPE`, `high-entropy garnet`, `Li-Zr-O ALD film`. A closed family axis has to be imposed. It is not in the file.

The gold file's `family` column is unsafe as it stands. Eight of 33 targets are labeled `sulfate`. One of those is Na2SO4. The other seven are Li10Si(PS6)2, Na3SbS4, Li3PS4, Li4SnS4, Li4GeS4, Na3PS4, and Li7P3S11. Those are sulfides or thiophosphates. A family-colored figure that trusts `gold_targets.csv` will plot LGPS-adjacent and argyrodite-adjacent chemistries as sulfates.

Reduced keys and conventional formulas are stored as if they were the same string. `data/validation_cross_paper.csv` uses `Li6.4La3Zr1.4Ta0.6O12` and `Li1.3Al0.3Ti1.7(PO4)3`. `docs/data/repro/stats.json` stores the same standard deviations under `Li32La15Zr7Ta3O60` and `Li13Ti17Al3(PO4)30`. The reproducibility file also pairs material key `Na2PS3` with formula `Na4P2S6`, which is the same composition written two ways, and it lists `LiBH4` and `Li(BH)6` as separate hydride materials. A naive string join between the validation csv and the reproducibility json fails. The standard deviations match. The names do not.

`dopants` is non-null on 609 open rows and often unparsed (`Ta:unknown` 62, `Al:unknown` 27). Doped LLZO and doped NASICON are the compositions where a 0.1 eV error actually matters, and the dopant column is not a composition.

### 3.4 Temperature, method, and the activation energy

On the measured lithium and sodium view, every one of the 931 activation-energy rows has an empty `T_K`. Conductivity is in better shape and still incomplete: `sigma_total` has a temperature on 1,959 of 3,160 measured rows, 1,176 of those in 290 to 310 K, and 834 exactly 298.15 K. The temperature window of an Arrhenius fit is not stored anywhere. Gurwell et al. need that window. Their NMR fits are near ambient. Their MD fits run from 300 to 1200 K. An Ea with no temperature range cannot be scored against either fit without going back to the PDF.

`sample_form` lives only on the 65-column file and is empty on 8,853 of 13,466 rows. Where it is filled, films and membranes dominate (2,129), then pellets (619) and pellet/ceramic (278). `single_crystal` occurs 33 times in the open file. The clean NMR-versus-conductivity comparison is a single crystal. The table almost never knows that it has one.

Property and method disagree on diffusivity. The lithium and sodium slice has 35 `D_NMR` rows. The method string is `PFG-NMR 7Li` on 16, `PFG` on 5, `7Li PFG NMR` on 2, empty on 4, `EIS` on 5, `tracer` on 1, `SLR` on 1, and `EXSY` on 1. Five rows labeled NMR diffusivity are tagged as impedance. `D_other` (118 Li/Na rows) is a remainder bucket, not a method.

Grain boundaries are a column with almost no mass. `sigma_gb` is 33 rows, all lithium. Sodium `sigma_gb` is 0. `sigma_bulk` is 67 lithium and sodium rows against 5,521 `sigma_total`. Any sentence about grain-boundary impedance in this release is a sentence about 33 rows.

Activation-energy class, measured lithium and sodium view (931 rows): EIS Arrhenius 645, unknown 84, VTF 61, NMR spin-lattice 58, two-region 44, PFG 29, NMR T1rho 10. VTF, two-region, and unknown rows are not Arrhenius slopes. Scoring them against one MD slope will manufacture family-level failures in polymers and glasses.

Twelve `material_key` values in the measured view have both an EIS Arrhenius Ea and an NMR-class Ea (spin-lattice, T1rho, or PFG). The argyrodites are the signal. Median NMR minus median EIS is -0.286 eV for Li6PS5Br (EIS n=6, NMR n=2), -0.140 eV for Li6PS5I (3 and 5), and -0.112 eV for Li6PS5Cl (8 and 1). Several other keys are one row against one row, including Li5NCl2 at -0.221 eV. Two name keys, `name:emibf4` and `name:npe2`, are liquids or molecular systems with empty formulas. They do not belong on a crystal plot. The argyrodite gap is large enough to be the point of a figure, and too thin, paper by paper, to call a law.

### 3.5 Structures

Linked lithium and sodium rows: 1,541 of 7,078. Measured view: 919 of 4,320. Tier A: 319 of 1,407. Among open-file links, `link_type` is `exact` on 1,488 and `parent` on 855. On the 7,078-row lithium and sodium slice, `link_type` is `exact` on 885 rows and `parent` on 656 rows, which is 42.6% of the 1,541 links. A parent link is not a claim that the measured sample has that cell. `polymorph_conflict` is true on 20 open rows. That flag is too rare to carry disorder.

`spacegroup` is filled on 847 of 2,343 linked open rows. `crystal_system` is filled on 788. There is no occupancy, no CIF, no ICSD collection code, and no experimental lattice parameter. Gurwell et al. start from ICSD and then explicitly order partial sites. A parent `mp-` id does not survive that step. `code/loader.py` treats any non-null `structure_id` as linked. Callers who pass `linked_only=True` will train on parent links.

### 3.6 The gold file needs a person

`data/gold_targets.csv` has 33 rows: `score` 21, `score_with_caveat` 4, `no_long_range_target` 7, `phase_mismatch` 1. `primary_Ea_eV` is empty on 9 rows. One of those is `mp-532695`, Na3Zr2Si2PO12, marked `score_with_caveat`. A scoring flag with an empty target will be read as a number by the next script that fills downward. `mp-942733`, undoped Li7La3Zr2O12, is `phase_mismatch`, with an EIS value 0.504 eV stored and `primary_Ea_eV` empty. That is the right instinct for undoped LLZO, and the DOI attached to it does not match the formula. Crossref title for `10.3390/molecules30092028` is a Co-doped LLZO paper.

Two other score rows fail the same title check. `mp-1210931` is stored as LiFeCl4 with Ea 0.74 eV and DOI `10.1021/acs.chemmater.4c01385`. The registered title is about Li2.9Fe0.9Zr0.1Cl6 as a redox-active catholyte. `mp-28782` is stored as tetragonal Na3PS4 with Ea 0.317 eV and DOI `10.1038/srep33733`. The registered title is a Cl-doped Na3PS4 battery paper. All 23 primary DOIs in the gold file resolve at Crossref, including the short Wiley keys `10.1002/advs.75364` and the in-table `10.1002/smll.74170`. Resolving is not the same as matching the formula. Clear all 33 against the PDF before any of the 21 `score` rows is used as a published error.

`docs/data/nmr_targets.csv` repeats the 33 materials with method text and drops the numeric targets. It can drift from `gold_targets.csv`. There is no check that it does not.

### 3.7 The reproducibility numbers are real, and they are small

`docs/data/repro/stats.json` reports a median per-material standard deviation of 0.360 decades for room-temperature conductivity, across 11 materials and 32 papers, and calls [0.127, 0.474] a 95% interval. Those endpoints are the 3rd and 9th order statistics of the 11 standard deviations. The two largest, Ta-substituted LLZO at 1.36 decades and Na3Zr2Si2PO12 at 1.04 decades, sit outside the interval. The pooled standard deviation is 0.571 decades, pulled up by those two, which the data note already says. For EIS Arrhenius activation energies the median material standard deviation is 0.080 eV across 16 materials and 43 papers, stored interval [0.053, 0.100], pooled 0.101 eV. Li3YCl6 at 0.289 eV sits outside that interval.

Eleven materials is enough to stop a claim that models have beaten experiment. It is not a universal noise floor for every family. Half a decade, the threshold used in `docs/DATA.md` (9 of 11 formulas inside it), is a reporting choice. Quote the per-material values in the json, not a single decade, when the figure is about garnets or NASICONs.

`group_n` exceeds 1 on 5,841 open rows and reaches 83. `group_weight` is present, undocumented, and looks like an inverse-frequency weight (minimum about 0.012, median 1). An unweighted error on `sigma_total` will be a polymer-and-MDPI error. Weight by paper, or use `group_weight` once someone writes down what it is.

### 3.8 Corpus bias is the licence, working as designed

The facts file is the acknowledgement that the best-known SSE papers are often not CC BY. It is also, today, not a benchmark table: journal empty on 1,078 of 1,355 rows, method empty on 1,183, structure id empty on all of them, `origin` values `corpus_table`, `corpus_text_verified`, `pr8_cc_by_nc_nd`, `pr8_text_verified`, and `kato_2016_si`. Keep the file. Do not promote the 231 `would_be_tier_a` rows by editing a boolean. A compilation can still carry a database right even when the file licence is CC BY 4.0. `docs/DATA.md` already says this. The manuscript should repeat it in the data-availability section and cite the source DOI on every row it actually quotes, which the README already asks for.

He, Zhu, and Mo, Nat. Commun. 2017, is a useful control on the computed-value flag. DOI `10.1038/ncomms15893` contributes 6 open rows, all `context_role = computed`, all tier B (LATP, Li5La3Ta2O12, LiTi2(PO4)3, and a row whose name is `SICs`). The flag did the right thing. The rows are still in the 13,466. Filters that ignore `context_role` will treat a theory paper as a measurement.

## 4. Bridging the table to the Gurwell protocol

Gurwell et al. already made the design choices a follow-on benchmark should inherit, and they already showed where universal potentials break.

Inherit these choices.

1. Score activation energies from an Arrhenius fit to self-diffusivity, against an experimental activation energy whose method is NMR, and report EIS as a second column. Their experimental targets for the three disordered electrolytes are PFG-NMR. They say, and Indris et al. showed on a single crystal of LiAlO2, that impedance on a pellet folds in grain boundaries. IONexp's `ea_method_class` is the column that makes the split. Do not average it away.
2. Keep the MD protocol fixed across potentials: ordered cell from a declared partial-occupancy model, 2x2x2, 1 fs, 1 ns production, the same thermostat, the same temperature grid, the same MSD quality cut. Their grid is 300 to 1200 K. Changing the grid per family will imitate a family effect.
3. Treat each checkpoint as a bundle of architecture, training set, and DFT functional. They say the comparison is not an architecture ablation. OMat24 (Barros-Luque et al.) is in several of those bundles. UMA (Wood et al.) is not in their set and is the obvious extra checkpoint, run under their protocol rather than under a new one.
4. Publish per-material errors. They report that MACE and ORB track LGPS and LSnPS, that MACE-MPA is the strongest of the three on their MS-3 set, and that every potential misses LAGP. A mean absolute error over the three compositions hides the only result that changes the conclusion.

Change these choices, because the literature table is not three powders.

1. Split the experimental target by `ea_method_class` before any fit. Eligible classes for a single-slope comparison: `EIS Arrhenius`, `NMR spin-lattice`, `NMR T1rho`, `PFG`. Ineligible: `VTF`, `two-region`, `unknown`, and empty. On the measured view that removes 84 unknown, 61 VTF, and 44 two-region rows from the 931 activation energies, and it leaves 645 EIS and 97 NMR-class rows (58 + 29 + 10).
2. Require a formula, a crystalline family from a closed list, and an `mp-` id with `link_type = exact` (65-column file) before the row can support a structure. Using the stored `material_class` values in this closed list: garnet, argyrodite, LGPS-type, NASICON, halide, sulfide, thiophosphate, oxide, nitride, hydride, perovskite, LISICON, antiperovskite, antiperovskite/oxyhalide, halospinel, phosphate, beta-alumina, borohydride, thioantimonate. Measured rows in that list with a non-empty formula and an `mp-` id: 795 rows, 232 material keys, 228 papers, 274 of them Tier A. Named-class activation energies inside that cut: 167 rows, 91 keys, 82 papers, 97 Tier A, of which 135 are lithium and 32 are sodium. The method mix of those 167 is EIS Arrhenius 133, NMR spin-lattice 29, NMR T1rho 4, PFG 1. The NMR arm of a literature benchmark is 34 rows until more are curated. Say so.
3. Do not convert D to sigma. Marcolongo and Marzari showed that correlations break the Nernst-Einstein relation in solid electrolytes. He, Zhu, and Mo showed that the fast conductors are often concerted, so a single-ion NEB barrier is a different observable from a nanosecond diffusivity. Ou et al. put grain-boundary, anion-ordered, and anion-disordered diffusivities of Li6PS5Cl on one axis and compared them with published NMR. IONexp can host that axis (`sigma_bulk`, `sigma_gb`, `D_NMR`, EIS Ea, NMR Ea) for Li6PS5Cl, which is one of the 21 score rows. It cannot host it for a typical row.
4. Put sodium in a locked test split. Gurwell et al. have no sodium. The gold file already names Na3HfZrSi2PO12 (EIS 0.302 eV), Na3SbS4 (0.25 eV), Na3YBr6 (0.15 eV), Na3SbSe4 (0.193 eV), Na3PS4 (0.317 eV), Na3YCl6 (0.9 eV), and Na4P2S6 (0.56 eV, caveat). Na3Zr2Si2PO12 is the NASICON everyone will ask about and it has no primary Ea in the gold file. Fill that target from the measured rows, with the paper DOIs attached, or drop the material from the score set. Do not quote the 1,059 sodium rows as the size of the sodium benchmark. Tier A sodium is 193 rows, and 40 of those are `polymer`.
5. Map family-level failure with the same families Gurwell already split. Oxide NASICON (LAGP, and in this table LATP and Na3Zr2Si2PO12) is the likely failure. LGPS-type and the argyrodites are the likely partial success, with the NMR-versus-EIS gap inside the argyrodites larger than the cross-paper EIS scatter of Li6PS5Cl (0.080 eV in the reproducibility file). Halides are the Du et al. stress test: they rank potentials by diffusivity against a DeepMD reference on Li3YCl6 and Li6PS5Cl, and they find MatterSim closest to that reference at low temperature. That ranking is not an experimental ranking. Run it beside Gurwell's NMR ranking on the same two formulas. If the rankings disagree, the manuscript should show the disagreement rather than pick the flattering one.
6. Store the experimental temperature window before fitting. This table does not have it for any measured Ea. Blocking the fit is cheaper than explaining a 0.2 eV miss that was a 200 K window mismatch.
7. Order disorder explicitly, in a file, per `mp-` id. Parent links, `polymorph_conflict`, and `dopants` do not specify site occupancies. Argyrodites and NASICONs are where Gurwell had to build an ordered cell. Copy that step and save the ordered structure. A potential cannot be blamed for a disorder model nobody wrote down.
8. Score papers, not rows. Vakal and Laar, on other people's tables, report a median 3.4-fold spread across 194 multi-paper compositions, a 0.43 log10-unit typical deviation from the composition median, and a gradient-boosting MAE that moves from 0.90 log units under random cross-validation to 1.89 on a time split and 2.24 when a structure family is held out. Their preprint is not peer reviewed, and IONexp was not in their merge. The design consequence still applies here. Random splits on 7,078 rows will leak citations of the same compound across folds. Group on DOI, then on `material_key`. The 2026 slice alone is 1,240 of the lithium and sodium rows, so a time split has a large test year and should be reported next to the random split, not instead of a paper-grouped split.
9. Compare any model MAE to the per-material experimental standard deviation, and refuse a claim that sits inside it. For the 11 multi-paper conductivities the median experimental standard deviation is 0.36 decades and the two worst materials are past a decade. For 16 EIS activation energies the median experimental standard deviation is 0.08 eV. A model that lands 0.05 eV from one NMR number on LGPS has not, by that fact, beaten experiment on garnets.

The crystalline inorganic gold set, defined so a third person can rebuild it, is: lithium or sodium, `measured_only` true, `context_role = this_work`, `approximate` false, formula present, `material_class` in the closed list above, `structure_id` starting with `mp-`, `link_type = exact`, `ea_method_class` in the eligible list, and a human flag that replaces `curated_gold`. `curated_gold` stays in the file as the agent bit. It should not be the bit the paper calls ground truth. Today that human flag does not exist. The 21 `score` rows are a prototype of it, and section 3.6 is why they are still a prototype.

## 5. Figures and claims

Five figures are enough. Each one is a claim a reader can falsify with the tables plus one MD campaign. Panel lettering is a suggestion for a Nature-style layout, not a design that already exists.

### Figure 1. The funnel, and the sentence it forbids

Panels: (a) open file by ion; (b) lithium and sodium by property; (c) measured view by `ea_method_class` for Ea and by property otherwise; (d) the same rows restricted to the closed family list, non-empty formula, and exact `mp-` link; (e) journal and licence, open file versus facts file.

Claim: the benchmark set is the last panel, on the order of 10^2 activation energies and about 90 material keys, not 13,466 conductivities. Falsify it by exhibiting a larger set that still has a formula, an exact structure link, a non-polymer class, and an Ea class a single Arrhenius slope can absorb. If that set is much larger, the funnel was drawn too tightly and the paper should say so. If it is smaller once `link_type = exact` and `context_role = this_work` are both required, the abstract uses the smaller number.

### Figure 2. NMR minus EIS, argyrodites first

Panels: (a) for each of the 12 keys with both classes, median EIS Ea, median NMR Ea, and the number of papers; (b) argyrodites only, with the cross-paper EIS standard deviation of Li6PS5Cl drawn as an error bar; (c) the same keys after a human has dropped name keys and one-row accidents.

Claim: on Li6PS5Cl, Li6PS5Br, and Li6PS5I, the NMR-class median lies below the EIS median by more than the 0.080 eV cross-paper EIS standard deviation stored for Li6PS5Cl. Falsify it by a human re-extraction in which the gap moves inside that bar, or by showing that the NMR rows are a low-temperature flank and the EIS rows are a high-temperature flank of one Arrhenius curve. That second outcome is still a result. It means `two-region` has been mis-filed as two methods, and the column has to be fixed before any potential is blamed.

### Figure 3. The Gurwell map, extended to families

Panels: (a) reprint, with permission or a redraw, the LGPS / LSnPS / LAGP ordering from Gurwell et al.; (b) IONexp experimental Ea for LGPS-type, argyrodite, NASICON, garnet, and halide, split by NMR versus EIS; (c) the same five families after one fixed MD protocol, one point per potential per material; (d) rank correlation of potentials on sulfides versus oxide NASICONs.

Claim: the potential that minimizes NMR Ea error on LGPS-type sulfides does not minimize EIS Ea error on oxide NASICONs, and the gap between those two errors exceeds the within-family experimental standard deviation. Falsify it by a protocol-matched run in which one checkpoint leads both families by more than the experimental bar. Gurwell's LAGP miss makes the claim plausible. It does not prove it on LATP, LLZO, or Na3Zr2Si2PO12. Those have to be run.

### Figure 4. Experimental scatter as the error bar

Panels: (a) the 11 conductivity standard deviations, named, with the median and the pooled value marked, Ta-LLZO and Na3Zr2Si2PO12 called out; (b) the 16 EIS Ea standard deviations, Li3YCl6 called out; (c) a dummy model that predicts the cross-paper median, so its MAE is the experimental scatter by construction.

Claim: on these multi-paper materials, a model MAE below the median experimental standard deviation is indistinguishable from predicting the median of the literature. Falsify it by a larger multi-paper set, built with the same formula resolution, whose median standard deviation is far below 0.36 decades or far below 0.08 eV. Vakal and Laar's 0.43 log10 figure, on a different merge, is the external check. If IONexp's expanded multi-paper set lands far from both numbers, report the new number and retire 0.36.

### Figure 5. Sodium is a test, not a footnote

Panels: (a) Li versus Na Ea distributions inside NASICON, sulfide/thiophosphate, and halide, measured view, EIS Arrhenius only; (b) the sodium gold targets with a DOI and a non-empty Ea; (c) potentials trained and ranked on the lithium families, scored on the sodium targets with no further selection.

Claim: a ranking of universal potentials fitted on lithium NMR error does not predict the ranking on Na3YCl6, Na3YBr6, and the sodium NASICONs. Falsify it by a transfer test in which the lithium NMR ranking is preserved on those sodium EIS targets within the experimental standard deviation. A negative result is the paper. Sodium "coverage" of 1,059 rows is not.

A sixth figure is tempting and should be resisted until the gold DOIs are cleaned: a structure-link audit, exact versus parent, with the three mismatched gold titles as callouts. That figure belongs in the supplementary information of the data paper. It should not lead the benchmark paper.

## 6. What has to be true before a leaderboard number

The leaderboard page should stay empty until these are true.

The Tier A predicate is a function in `code/`, with a test against `data/ion_transport_open.parquet`. The 22-column schema and `docs/DATA.md` describe the 65-column file, or the 65-column file is what the benchmark reads and the paper says so.

`gold_targets.csv` has been read by a person against the PDFs. `family` is not `sulfate` unless the anion is sulfate. `primary_Ea_eV` is empty only when `v3_status` says the row is not a target. The Co-doped LLZO DOI, the LiFeCl4 DOI, and the Cl-doped Na3PS4 DOI have been confirmed or replaced.

Every scored activation energy has a temperature window, an `ea_method_class` in the eligible list, a formula, and an exact structure link. VTF and two-region rows are plotted with conductivity, not against a single MD slope.

Errors are reported per material and per method class, paper-weighted, next to the experimental standard deviation for that material when two papers exist. Sodium is a held-out panel. Model scores stay out of the CC BY table so the data release and the benchmark release can move on different days.

The facts file stays a separate file. The 231 rows that would pass a mechanical gate stay unlabeled as Tier A.

That is a smaller paper than a 13,466-row data dump, and it is the one that changes what a universal potential can be trusted to do.
