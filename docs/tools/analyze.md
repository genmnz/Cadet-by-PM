# 📊 Sequence analysis

_Everything else a bench scientist asks of a sequence._

90 tools. Generated from the live server by `scripts/catalogue.py`; do not edit by hand. How to call any of them: [protocol](../protocol.md). All sections: [index](README.md).

## Contents

| Tool | What it answers |
|---|---|
| [`analyze_flow_cytometry`](#analyze_flow_cytometry) | How many events fall in each gated population of this FCS file, and what are their per-channel intensities? |
| [`analyze_flow_cytometry_ploidy`](#analyze_flow_cytometry_ploidy) | What are the cell-cycle phases and DNA content in this DNA-stained sample? |
| [`analyze_rt_pcr`](#analyze_rt_pcr) | Does this primer pair span an exon junction, and would genomic DNA amplify too? |
| [`auto_gate_flow_cytometry`](#auto_gate_flow_cytometry) | Where would openCyto place its automated gates on these two channels, and how many events fall on each side? |
| [`batch_flow_cytometry`](#batch_flow_cytometry) | How does each population change across samples, and between groups of samples? |
| [`blast_project_sequences`](#blast_project_sequences) | Which of this project's own records carry this span, with what E-values? |
| [`blast_search`](#blast_search) | Which public sequences resemble this one, with what E-values? |
| [`build_blast_hit_network`](#build_blast_hit_network) | At this identity cut-off, how many groups do these hits fall into? |
| [`build_cgmlst_scheme`](#build_cgmlst_scheme) | Which loci do these genomes define, and which of them does nearly every genome carry? |
| [`calibrate_flow_cytometry_beads`](#calibrate_flow_cytometry_beads) | Which bead population is each event, and how does each channel map to MEF? |
| [`call_cgmlst_alleles`](#call_cgmlst_alleles) | Which allele does each strain carry at each locus of this scheme, and why has a locus none? |
| [`characterize_gate_response`](#characterize_gate_response) | What are this gate's ymin, ymax, K and n, measured rather than assumed? |
| [`check_assay_decay`](#check_assay_decay) | How often do a published assay's oligos mismatch the genomes circulating now, and where in each oligo do the mismatches sit? |
| [`check_flow_cytometry_quality`](#check_flow_cytometry_quality) | Which stretches of this acquisition were unstable, and which events should be removed? |
| [`check_primer_specificity`](#check_primer_specificity) | Do these primer pairs make products off their template, and which pair ranks best by it? |
| [`check_rows`](#check_rows) | Does every row of this table satisfy the rule, and which rows broke it? |
| [`classify_flow_cytometry_events`](#classify_flow_cytometry_events) | Which population would a model trained on the gated ones assign each event to, or where does the density put a 2-D gate? |
| [`cluster_flow_cytometry_events`](#cluster_flow_cytometry_events) | Which clusters do the events of this population form, and how large is each? |
| [`cluster_flow_cytometry_flowsom`](#cluster_flow_cytometry_flowsom) | Which cell populations does FlowSOM find in this file, and how large is each? |
| [`collect_ebi_job`](#collect_ebi_job) | What did this EMBL-EBI job find, or is it still running? |
| [`compare_antibodies`](#compare_antibodies) | How do these antibodies' heavy (or light) variable domains differ position by position, and how do their lengths, pI, charge, hydropathy, extinction and CDR charge compare? |
| [`compare_interfaces`](#compare_interfaces) | Does this model complex put its chains together the way the native complex does, interface by interface, and how good is it by the CAPRI criteria? |
| [`compare_strain_profiles`](#compare_strain_profiles) | How many loci separate these strains, and which strain is each one closest to? |
| [`compare_targets`](#compare_targets) | Of these genes, which is further along as a drug target, and on whose evidence? |
| [`compile_target_dossier`](#compile_target_dossier) | Is this gene worth pursuing as a drug target, and on whose evidence? |
| [`correct_flow_cytometry_batches_cycombine`](#correct_flow_cytometry_batches_cycombine) | Where must each cell move so that the batches agree within every group of similar cells, without a control sample? |
| [`enzyme_cut_counts`](#enzyme_cut_counts) | How many times does each enzyme cut this molecule? |
| [`estimate_cytof_spillover`](#estimate_cytof_spillover) | How much does each metal channel of this mass cytometry panel spill into the others? |
| [`estimate_detection_limits`](#estimate_detection_limits) | How few copies does this qPCR assay detect reliably, and how few can it still count? |
| [`estimate_dn_ds`](#estimate_dn_ds) | How fast have these coding sequences changed at amino-acid-altering sites relative to silent ones, pair by pair? |
| [`estimate_flow_cytometry_scale`](#estimate_flow_cytometry_scale) | Which transform parameters does this data itself support? |
| [`estimate_pool_pin_pis`](#estimate_pool_pin_pis) | Is each gene's within-sample diversity skewed toward amino-acid changes (πN/πS > 1) or away from them (purifying selection)? |
| [`estimate_spectra_from_controls`](#estimate_spectra_from_controls) | What spectral signatures do these single-stain controls imply? |
| [`estimate_spillover_from_controls`](#estimate_spillover_from_controls) | What spillover matrix do these compensation controls imply? |
| [`filter_items`](#filter_items) | Which rows of this table meet the condition, and how many were dropped? |
| [`find_common_substructure`](#find_common_substructure) | What is the largest substructure all of these molecules share? |
| [`find_genes`](#find_genes) | Where are the protein-coding, tRNA, tmRNA and other non-coding RNA genes on this unannotated prokaryotic sequence? |
| [`find_orfs`](#find_orfs) | Which open reading frames does this molecule carry, on both strands? |
| [`find_primer_snps`](#find_primer_snps) | Which known dbSNP variants sit under these primers, and how far is each from the 3' end? |
| [`find_repeats`](#find_repeats) | Where does this sequence repeat itself: which stems can fold back, which stretches are palindromic across a loop, which are tandem arrays of a period, which stretches occur again elsewhere in the same orientation, whe… |
| [`fit_flow_cytometry_cell_cycle`](#fit_flow_cytometry_cell_cycle) | What share of these DNA-stained cells is in G1, S and G2/M? |
| [`fit_flow_cytometry_compass`](#fit_flow_cytometry_compass) | Which cytokine combinations respond to stimulation in each subject, and how polyfunctional is the response? |
| [`fit_flow_cytometry_proliferation`](#fit_flow_cytometry_proliferation) | How many divisions have these dye-labeled cells gone through, and what share sits in each generation? |
| [`fit_flow_cytometry_trajectory`](#fit_flow_cytometry_trajectory) | Which developmental paths run through these clusters, and how far along each path is every event? |
| [`flow_cytometry_kinetics`](#flow_cytometry_kinetics) | How does this channel change over the acquisition, and what are its peak, slope and area in each time range? |
| [`fold_rna`](#fold_rna) | What is the minimum-free-energy secondary structure of this sequence, and its free energy? |
| [`fragment_ions`](#fragment_ions) | Which theoretical fragment ions does this peptide give, at each charge? |
| [`gc_content`](#gc_content) | What is this sequence's GC fraction, overall or along a sliding window? |
| [`genotype_pca`](#genotype_pca) | What population structure do these genotypes show in their principal components, and how many components stand above noise? |
| [`helm_oligo`](#helm_oligo) | What is this modified oligo, strand by strand, and how do its strands pair? |
| [`hmm_build`](#hmm_build) | What profile HMM does hmmbuild make of this alignment, and with what E-value statistics? |
| [`hmm_search`](#hmm_search) | How well does each sequence score against this profile HMM, where does the model match, and does it clear the family’s own gathering cutoff? |
| [`hmmscan`](#hmmscan) | Which of these profile HMMs does the protein carry, in which domains, with what E-values? |
| [`impute_flow_cytometry_infinity`](#impute_flow_cytometry_infinity) | What would every Infinity marker of the screen read on each cell, from the backbone alone? |
| [`infer_genetic_code`](#infer_genetic_code) | What does each of the 64 codons mean in this genome, which of them depart from the standard code, and which published translation table is it nearest? |
| [`isotope_envelope`](#isotope_envelope) | What coarse isotope pattern does this peptide or formula show: the heights and masses of M, M+1, M+2 and beyond? |
| [`isotopic_composition`](#isotopic_composition) | Which isotopic composition is this peptide most likely to carry, and how abundant is it? |
| [`jackhmmer`](#jackhmmer) | Which proteins in this database are homologs of the query, including the remote ones an iterated profile finds and a single search misses? |
| [`linkage_disequilibrium`](#linkage_disequilibrium) | How much linkage disequilibrium is there between each pair of biallelic sites, and which sites survive pruning? |
| [`load_trace`](#load_trace) | What bases, qualities and trim bounds does this Sanger trace carry? |
| [`mask_sequence`](#mask_sequence) | Which stretches of this sequence should a similarity search not seed on? |
| [`match_part_by_sequence`](#match_part_by_sequence) | Which published iGEM part carries exactly these bases? |
| [`mcdonald_kreitman_test`](#mcdonald_kreitman_test) | Is the ratio of amino-acid-changing to silent change the same within a species as between species, or has selection moved it? |
| [`miqe_checklist`](#miqe_checklist) | Which MIQE 2.0 items does a qPCR paper provide, and where, or why are they omitted? |
| [`normalize_across_runs`](#normalize_across_runs) | How much is each target changed against the controls, once several reference genes and the differences between plates are accounted for? |
| [`normalize_cytof_beads`](#normalize_cytof_beads) | How much did the instrument's sensitivity drift over these acquisitions, and what are the counts with that drift taken out? |
| [`normalize_flow_cytometry_batch`](#normalize_flow_cytometry_batch) | Do the same populations sit at the same place on each channel across these samples, and if not, by how much must each be moved? |
| [`normalize_flow_cytometry_cytonorm`](#normalize_flow_cytometry_cytonorm) | How must each batch be moved so that its control sample matches the others, and what does that do to the samples of that batch? |
| [`rank_reference_genes`](#rank_reference_genes) | Which candidate reference genes are most stable on this plate, by geNorm, NormFinder, BestKeeper, comparative delta-Ct and their consensus? |
| [`read_eds_run`](#read_eds_run) | What run, plate, dyes and amplification curves does this QuantStudio .eds hold? |
| [`read_mgf`](#read_mgf) | What spectra does this MGF file hold? |
| [`read_mzml`](#read_mzml) | What spectra, precursors and acquisition metadata does this mzML run hold? |
| [`read_structure`](#read_structure) | What is in this structure file: chains, sequences, ligands, solvent, disulfides, modified residues, B-factors, cell, resolution and experiment? |
| [`record_composition`](#record_composition) | What is this record made of: molecular weight under its own topology, GC and AT, how unpredictable its residues are, and the per-symbol census? |
| [`relative_expression`](#relative_expression) | How much does a gene's expression change between groups, by delta-delta-Ct, delta-Ct or the standard-curve model, with a significance test on request? |
| [`reverse_complement`](#reverse_complement) | What is the reverse complement of this sequence, with its annotations carried over? |
| [`scan_g_quadruplexes`](#scan_g_quadruplexes) | Where can one strand of this sequence fold into a G-quadruplex, how good is each candidate, and which gene does it sit by? |
| [`scan_intrinsic_terminators`](#scan_intrinsic_terminators) | Which rho-independent terminators does this bacterial sequence carry, and how good is each hairpin and tail? |
| [`scan_sigma70_promoters`](#scan_sigma70_promoters) | Which sigma70 promoters does this bacterial sequence carry, and how strong is each by the La Fleur-Hossain-Salis biophysical model? |
| [`scan_splice_sites`](#scan_splice_sites) | Which splice donors and acceptors does this sequence spell, by maximum-entropy strength and by typicality against measured Arabidopsis sites? |
| [`score_spectrum`](#score_spectrum) | How well does this MS/MS spectrum match this peptide, by X!Tandem HyperScore? |
| [`size_fragments`](#size_fragments) | What size in bases is each peak of this fragment run, against its own size standard? |
| [`summarize_rows`](#summarize_rows) | What is this table column's summary: its largest, smallest, median, mean or spread, overall or per group? |
| [`synthesize_flow_cytometry`](#synthesize_flow_cytometry) | What does this file support, read before any question is asked? |
| [`target_decoy_qvalues`](#target_decoy_qvalues) | What q-value does each peptide-spectrum match get by target-decoy competition, and how many pass a threshold? |
| [`test_against_shuffles`](#test_against_shuffles) | Is this motif, fold, reading frame or repeat more, or less, than this sequence's own composition gives by chance? |
| [`test_cytometry_spatial_interactions`](#test_cytometry_spatial_interactions) | Which cell types sit next to each other more, or less, often than a random arrangement of the same cells? |
| [`test_rna_covariation`](#test_rna_covariation) | Which column pairs of this RNA alignment covary beyond what the phylogeny explains, and which base pairs of its structure do they support? |
| [`test_stratified_counts`](#test_stratified_counts) | Do these two factors go together within groups, and not only because the groups differ in both? |
| [`translate_sequence`](#translate_sequence) | What protein does this DNA encode, under the genetic code chosen? |

---

### analyze_flow_cytometry

**Analyze flow cytometry**: _How many events fall in each gated population of this FCS file, and what are their per-channel intensities?_

An FCS 2.0/3.0/3.1 file from the project, end to end: read and linearize every event, compensate with the file's spillover, apply a Gating-ML 2.0 strategy from the project; every population's count, % of parent and % of all events, per-channel mean, median, SD and CV, a two-channel density for a plot, and a flowDensity deGate threshold on any channel, on the chosen display scale.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The file's $SPILLOVER describes how each dye spills into the other detectors on THIS acquisition.
- A gate's coordinates are in the transform its Gating-ML dimension names.

**Does not:**
- One file per call; batches, FlowJo workspaces (.wsp), spectral unmixing and clustering are not read.
- A strategy written for other channel names refuses by name rather than gating the wrong channel.

**Validated:** against the reference implementation by 5 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file, by name or id; may be left empty when the project holds exactly one. |
| `gating` | string |  | `""` |  | a Gating-ML 2.0 document or a FlowJo 10 workspace (.wsp) in the project, by name or id (from a workspace, the sample that is this file, matched by its $TOT, $BTIM, $ETIM and $DATE); empty for no gating (every statistic is then of all events). |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | `auto`: the file's own $SPILLOVER/$SPILL when it has one, else none; `file`: that, refusing a file without one; `none`: leave the values as acquired; `custom`: the matrix in `spillover`. Values: auto (automatic), file (file's own matrix), none (none), custom (custom matrix). |
| `spectral_matrix` | string |  |  |  | A spectral matrix in this project (CSV: a detector header, then one row per fluorochrome), by file name or id: every fluorochrome is unmixed from the raw detectors (by unmixing_method) and added as a channel of its own name, which plots, gates and statistics can then name. |
| `unmixing_method` | `"ols"` · `"wls"` · `"poisson"` |  | `"ols"` |  | `ols`: ordinary least squares (flowSpecs specUnmix); `wls`: detectors weighted 1 / max(\|mean\|, 125) (AutoSpectral unmix.wls); `poisson`: a per-cell identity-link Poisson fit started from WLS (AutoSpectral unmix.poisson). Values: ols (ordinary least squares), wls (weighted least squares), poisson (Poisson). |
| `spillover` | string |  |  |  | The `custom` compensation, a spillover matrix: an FCS $SPILLOVER value (n, the detectors, then the values row by row) or CSV/TSV with a detector header row. It must name exactly the file’s fluorescence detectors. Gates of the strategy keep the file’s own matrix. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | which published algorithm: FlowKit's solve(Sᵀ, Xᵀ) or flowCore's X · S⁻¹. They agree to ~1e-15 of full scale. Values: flowkit (solve(Sᵀ, Xᵀ) (FlowKit)), flowcore (X · S⁻¹ (flowCore)). Only applies when compensation is auto or file. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | the display scale of the fluorescence channels (scatter and time stay linear): used for the plot, the threshold and, with `stats_on: scaled`, the statistics. Values: logicle (Logicle (Gating-ML 2.0, Moore & Parks)), fasinh (ArcSinh (Gating-ML 2.0 fasinh)), arcsinh (ArcSinh with a cofactor (asinh(x / c), Cytobank and CyTOF)), hyperlog (Hyperlog (Gating-ML 2.0, Bagwell)), flowcore-logicle (Logicle on a 0–M axis (flowCore)), wsp-biex (Biex (FlowJo 10, channels 0–4096)), flin (Linear (Gating-ML flin)), flowcore-arcsinh (ArcSinh, asinh(a + b·x) + c (flowCore, flowTrans)), boxcox (Box-Cox (flowClust, flowTrans)), linlog (Linlog (flowTrans)), flowcore-biex (Biexponential (flowCore, flowTrans)). |
| `T` | number |  |  | ≥ 1 | top of scale; empty means the file's largest fluorescence $PnR. |
| `W` | number |  | `0.5` | 0–5 | linear width in decades. Only applies when scale is logicle or hyperlog or flowcore-logicle. |
| `M` | number |  | `4.5` | 0.5–10 | decades of the full scale. Only applies when scale is logicle or hyperlog or flowcore-logicle or fasinh. |
| `A` | number |  | `0` | -5–5 | additional negative decades. Only applies when scale is logicle or hyperlog or flowcore-logicle or fasinh. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c): 5 is the CyTOF convention, 150 a common one for fluorescence. Only applies when scale is arcsinh. |
| `biex_width` | number |  | `-10` | ≤ -1 | FlowJo biex width basis (negative; FlowJo's default -10). Only applies when scale is wsp-biex. |
| `biex_negative` | number |  | `0` | ≥ 0 | FlowJo biex extra negative decades. Only applies when scale is wsp-biex. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c (flowCore arcsinhTransform; flowTrans fits a and b). Only applies when scale is flowcore-arcsinh. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c; 1/b is a cofactor. Only applies when scale is flowcore-arcsinh. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c (flowTrans fixes it at 0). Only applies when scale is flowcore-arcsinh. |
| `lambda` | number |  | `1` |  | λ of Box-Cox ((sign(x)·\|x\|^λ − 1)/λ, flowClust box) or of linlog (log above λ, the tangent line below); estimate_flow_cytometry_scale's flowTrans fit gives it. Only applies when scale is boxcox or linlog. |
| `biexp_a` | number |  | `0.5` |  | the a of flowCore biexponentialTransform: y solves a·e^(b(y − w)) − c·e^(−d(y − w)) = x. Only applies when scale is flowcore-biex. |
| `biexp_b` | number |  | `1` |  | the b of flowCore biexponentialTransform. Only applies when scale is flowcore-biex. |
| `biexp_c` | number |  | `0.5` |  | the c of flowCore biexponentialTransform. Only applies when scale is flowcore-biex. |
| `biexp_d` | number |  | `1` |  | the d of flowCore biexponentialTransform. Only applies when scale is flowcore-biex. |
| `biexp_w` | number |  | `0` |  | the w of flowCore biexponentialTransform. Only applies when scale is flowcore-biex. |
| `stats_on` | `"linear"` · `"scaled"` |  | `"linear"` |  | statistics on linear compensated values (MFI) or on the display scale. Values: linear (linear values (MFI)), scaled (display scale). |
| `plot_x` | string |  |  |  | channel (PnN or PnS) on the density plot's x axis; empty for no plot. |
| `plot_y` | string |  |  |  | channel on the plot's y axis. |
| `plot_population` | string |  |  |  | the population plotted; empty for all events. |
| `bins` | number |  | `128` | 8–256 | bins per axis of the density. |
| `threshold_channel` | string |  |  |  | channel to find a density-valley threshold on (flowDensity deGate on the display scale); empty for none. |
| `threshold_population` | string |  |  |  | the population thresholded; empty for all events. |
| `derived` | string |  | `""` |  | derived parameters, `name = expression` separated by `;` (FlowJo's vocabulary: channels by name or [name], + − * / % ^, abs ceil floor neg round max min pow exp ln log sqrt and the trig functions); each becomes a channel of the run. |
| `clusters` | string |  | `""` |  | populations made of FlowSOM nodes, as a JSON array of {name, parent, seed, channels, xdim, ydim, rlen, nClus, scale, outlierMAD, nodes}: the map is rebuilt from those settings and the population holds the parent's events in those nodes (1-based). |
| `metrics` | string |  | `""` |  | population metrics separated by `;`: `name = A / B` for the ratio of two populations' event counts (CD4/CD8), `name = A % B` for A as a percentage of B; A and B are population names, `All events` included. |
| `embedding_method` | `""` · `"tsne"` · `"fitsne"` · `"umap"` · `"optsne"` · `"embedsom"` |  | `""` |  | embed one population in two dimensions and join the coordinates to the run as two channels (tSNE-1/tSNE-2, optSNE-1/optSNE-2, UMAP-1/UMAP-2 or EmbedSOM-1/EmbedSOM-2) that plots, gates and statistics can name; empty for none. Values:  (none), tsne (t-SNE (Barnes–Hut)), fitsne (t-SNE (FFT interpolation, FIt-SNE)), umap (UMAP), optsne (opt-SNE), embedsom (EmbedSOM). |
| `embedding_population` | string |  |  |  | the population embedded; empty for all events. Only applies when embedding_method is tsne or fitsne or umap or optsne or embedsom. |
| `embedding_channels` | string |  |  |  | channels the embedding reads, separated by `;` (fluorescence on the display scale, scatter linear); empty for the file's fluorescence channels. Only applies when embedding_method is tsne or fitsne or umap or optsne or embedsom. |
| `embedding_events` | number |  | `2000` | ≥ 0 | at most this many of the population's events, drawn without replacement by the seed (numpy choice); 0 for every event. Only applies when embedding_method is tsne or fitsne or umap or optsne or embedsom. |
| `embedding_seed` | number |  | `42` |  | the numpy seed of the sample, the initialization's jitter and the layout. Only applies when embedding_method is tsne or fitsne or umap or optsne or embedsom. |
| `perplexity` | number |  | `30` | ≥ 1 | t-SNE perplexity: the effective neighbors each event's affinities spread over (⌊3 × perplexity⌋ exact neighbors). Only applies when embedding_method is tsne or fitsne or optsne. |
| `early_exaggeration_iter` | number |  | `250` | ≥ 0 | t-SNE iterations with the affinities multiplied by 12. Only applies when embedding_method is tsne or fitsne. |
| `n_iter` | number |  | `500` | ≥ 1 | t-SNE iterations after early exaggeration. Only applies when embedding_method is tsne or fitsne. |
| `theta` | number |  | `0.5` | 0–1 | Barnes–Hut angle: larger is faster and coarser. Only applies when embedding_method is tsne or optsne. |
| `n_neighbors` | number |  | `15` | ≥ 2 | UMAP n_neighbors: larger keeps more global structure. Only applies when embedding_method is umap. |
| `min_dist` | number |  | `0.1` | ≥ 0 | UMAP min_dist: how tightly neighbors may pack (a and b are fitted to it and the spread). Only applies when embedding_method is umap. |
| `spread` | number |  | `1` | ≥ 0.01 | UMAP spread. Only applies when embedding_method is umap. |
| `n_epochs` | number |  | `0` | ≥ 0 | UMAP epochs; 0 for umap-learn's rule (500 up to 10,000 events, 200 above). Only applies when embedding_method is umap. |
| `optsne_max_iter` | number |  | `1000` | ≥ 1 | opt-SNE: the most iterations it may run (it usually stops well before). Only applies when embedding_method is optsne. |
| `optsne_end` | number |  | `5000` | ≥ 1 | opt-SNE stop: end once the KL divergence changes by less than KL / this per iteration (auto_iter_end). Only applies when embedding_method is optsne. |
| `som_xdim` | number |  | `10` | ≥ 1 | EmbedSOM: width of the self-organizing map's grid (FlowSOM SOM() xdim). Only applies when embedding_method is embedsom. |
| `som_ydim` | number |  | `10` | ≥ 1 | EmbedSOM: height of the map's grid (ydim); the grid needs at least xdim × ydim events. Only applies when embedding_method is embedsom. |
| `som_rlen` | number |  | `10` | ≥ 1 | EmbedSOM: the map's training passes over the events (rlen). Only applies when embedding_method is embedsom. |
| `embedsom_smooth` | number |  | `0` | ≥ -3 | EmbedSOM smooth: positive smoother, negative rougher (at least -3). Only applies when embedding_method is embedsom. |
| `embedsom_k` | number |  | `0` | ≥ 0 | EmbedSOM: neighboring codes per event; 0 for EmbedSOM's rule 1 + ⌊√codes⌋. Only applies when embedding_method is embedsom. |
| `embedsom_adjust` | number |  | `1` | ≥ 0 | EmbedSOM adjust: how much non-local pull between codes far apart on the grid is removed. Only applies when embedding_method is embedsom. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `populations` | any |  | every population: id, parent, event count, percent of parent and of all events |
| `stats` | any |  | per population and channel: count, mean, median, SD (n − 1), CV, min, max |
| `density` | object or null |  | the two-channel density, events per bin, rows from the top of the plot |
| `density.rows` | string[] |  |  |
| `density.cols` | string[] |  |  |
| `density.values` | ((number or null)[])[] |  |  |
| `density.label` | string |  |  |
| `density.title` | string |  |  |
| `threshold` | any |  | every density-valley cut on the display scale and as scale values, and how many events lie at or above |
| `metrics` | any |  | every asked-for metric: its two populations and their events, the value, and the arithmetic in words |
| `compensation` | any |  | the spillover matrix used, its detectors and the algorithm, or null when the file has none |
| `file` | any |  | version, event count, every channel with its role, range, gain and decades |
| `embedding` | any |  | the embedding, when asked for: method, population, channels, the two axis channels, events embedded of the population, seed, every parameter it ran with, KL divergence (t-SNE) and time |
| `events` | number |  | events in the file |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "analyze_flow_cytometry",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### analyze_flow_cytometry_ploidy

**Analyze flow cytometry ploidy**: _What are the cell-cycle phases and DNA content in this DNA-stained sample?_

flowPloidy's DNA-content (cell cycle, genome size) fit on one channel of a project FCS file, optionally one population: G1/G2 Gaussians per sample, broadened-rectangle S phase, debris and aggregates by bounded nlsLM; nuclei counts, G1 CVs, G2/G1 linearity, reduced chi-square; with a standard, the ratio and pg; without G2, the endoreduplication index. Or flowPloidy's refusal.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The channel is linear DNA content (area); nuclei of one sample sit in a G1 peak, a G2 peak near twice it, and S phase between.
- With a standard, the standard and the sample were stained and run together in one tube.

**Does not:**
- Up to six samples per histogram; peaks below the debris limit are not used to start the fit.
- The reduced chi-square is flowPloidy's goodness-of-fit guide (0.7–4 acceptable), not a test.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `channel` | string |  | `""` |  | the DNA-content channel (PnN or PnS). |
| `population` | string |  | `""` |  | a population of the strategy to analyze (flowPloidy gate); empty for every event. |
| `histogram_bins` | number |  | `256` | ≥ 16 | histogram bins. |
| `samples_in_tube` | number |  | `2` | 1–6 | how many samples (sets of G1/G2/S peaks) the model may hold. |
| `debris` | `"SC"` · `"MC"` |  | `"SC"` |  | the debris model. Values: SC (single cut), MC (multiple cut). |
| `linearity` | `"variable"` · `"fixed"` |  | `"variable"` |  | the G2/G1 ratio: fitted between 1.5 and 2.5, or held at 2. Values: variable (fitted), fixed (fixed at 2). |
| `g2` | boolean |  | `true` |  | model G2 peaks; off for endopolyploid tissue (then the endoreduplication index is reported). |
| `debris_limit` | number |  | `40` | ≥ 0 | peaks below this bin are not used as starting peaks. |
| `trim_raw` | number |  | `0` | ≥ 0 | drop channel values at or above this (0 keeps every value). |
| `standard` | `""` · `"a"` · `"b"` |  | `""` |  | which sample's G1 is the internal standard (a: lower G1, b: higher); empty for none. |
| `standard_size` | number |  | `0` | ≥ 0 | the standard's DNA content in pg (0 for none). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `fit` | any |  | the fitted parameters by name, stop code, iterations, nuclei counts per component, G1 CVs and the reduced chi-square; null when refused |
| `summary` | any |  | ratio to the standard, DNA content (pg) and endoreduplication index, each null when it does not apply |
| `histogram` | any |  | counts per bin, events outside the population, the fitted bins, and the starting peaks |
| `refused` | string or null |  | flowPloidy's refusal, or null |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "analyze_flow_cytometry_ploidy",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### analyze_rt_pcr

**Analyze rt PCR**: _Does this primer pair span an exon junction, and would genomic DNA amplify too?_

What a primer pair does on a SPLICED transcript versus genomic DNA: the products on each, whether a primer straddles an exon junction (so the assay cannot amplify gDNA at all), whether genomic DNA would still give a band, and by how many bases the two products differ on a gel. Takes the exon structure from a joined mRNA/CDS annotation on the open record, splices it, and runs the same pydna annealing on both templates.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The transcript is the exons of the named annotation, in the order the location writes them.
- Annealing is pydna's, run identically on both templates.

**Does not:**
- Answers for the ONE transcript named: another isoform of the same gene can behave differently.
- A junction-spanning primer is blind to gDNA by construction, not by efficiency: this does not model partial priming.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `forward` | string | **yes** |  |  | forward primer 5'→ 3'. |
| `reverse` | string | **yes** |  |  | reverse primer 5'→ 3'. |
| `transcript` | string |  |  |  | the joined mRNA or CDS annotation to splice, by NAME. Left empty the record's only joined annotation is used, and several are refused with their names. |
| `limit` | number |  | `13` | 6–40 | min 3' footprint match length (pydna `limit`). In bp. Advanced. |
| `mismatches` | number |  | `0` | 0–5 | substitutions a primer may carry and still prime (QUEEN `{s<=N}`). 0 is pydna's exact search. Advanced. |
| `end_length` | number |  | `3` | 1–10 | 3'-most bases that must pair exactly whatever the mismatch budget. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `junctionSpanning` | boolean |  | a primer's own footprint straddles an exon junction, so this pair cannot prime on genomic DNA at all: the property an RT-PCR assay is designed for. Branch a workflow on this |
| `gdnaWouldAmplify` | boolean |  | the same pair also makes a product on genomic DNA, so a contaminated RNA prep gives a band |
| `products` | any |  | one row per product: its transcript interval, its genomic interval, the genomic PIECES a spliced product maps to (several when it spans a junction), and whether it forms on the transcript only, genomic only, or both |
| `intronBp` | number | bp | intron removed by splicing · the size difference between a genomic and a transcript product on the gel |
| `transcriptLengthBp` | number | bp | length of the spliced transcript |
| `placements` | any |  | per primer: where it binds on the transcript, and which junction offsets its footprint straddles |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "analyze_rt_pcr",
  "arguments": {
    "forward": "<string>",
    "reverse": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### auto_gate_flow_cytometry

**Auto Gate flow cytometry**: _Where would openCyto place its automated gates on these two channels, and how many events fall on each side?_

openCyto 2.24 automated gates on two channels: a cut per axis (gate_mindensity, gate_mindensity2, gate_quantile, gate_tail from cytoUtils, or gate_flowclust_1d on a flowClust t mixture), quadrants (gate_quad_sequential or the t-mixture gate_quad_tmix), the flowClust ellipse or transitional gate on the pair (gate_flowclust_2d), and the singlet gate on area × height (gate_singlet). On the plotted values: display scale, compensated as chosen.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The populations to separate form distinct peaks in each channel’s density.
- Singlets lie on a straight line of height against area.

**Does not:**
- One file and one pair per call; gates are not written back to a Gating-ML strategy.
- flowClust is fitted without Box-Cox estimation (trans = 0), as openCyto's gates call it, unless fc_trans asks for one λ on the cut; fc_select_k is ignored with fc_prior (the prior fixes K); with fc_prior the Bayesian prior is elicited by openCyto's prior_flowclust from every FCS file in the project, prepared as this one is.

**Validated:** against the reference implementation by 5 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `plot_x` | string |  |  |  | channel (PnN or PnS) on the density plot's x axis; empty for no plot. |
| `plot_y` | string |  |  |  | channel on the plot's y axis. |
| `plot_population` | string |  |  |  | the population plotted; empty for all events. |
| `cut` | `"none"` · `"mindensity"` · `"mindensity2"` · `"quantile"` · `"tail"` · `"otsu"` · `"flowclust"` |  | `"mindensity"` |  | the one-dimensional gate placed on each axis. Values: none (none), mindensity (minimum density), mindensity2 (spline features), quantile (quantile), tail (tail of a peak), otsu (Otsu's threshold), flowclust (t-mixture clusters). |
| `adjust` | number |  | `2` | ≥ 0.1 | KDE bandwidth multiplier (openCyto's adjust). |
| `positive` | boolean |  | `true` |  | mindensity and tail: keep the side above the cut. |
| `tail_side` | `"right"` · `"left"` |  | `"right"` |  | tail: the shoulder of the reference peak to cut. |
| `tail_method` | `"first_deriv"` · `"second_deriv"` |  | `"first_deriv"` |  | tail: first_deriv cuts where \|f'\| falls below the tolerance, second_deriv at a peak of f''. |
| `tail_tol` | number |  |  | ≥ 0 | tail, first derivative: the \|f'\| tolerance; empty for 1% of its maximum. |
| `tail_adjust` | number |  | `1` | ≥ 0.1 | tail: plug-in bandwidth multiplier. |
| `tail_peaks` | number |  | `1` | ≥ 1 | tail: peaks to find. |
| `tail_ref_peak` | number |  | `1` | ≥ 1 | tail: the reference peak, 1-based from the left. |
| `fc_k` | number |  | `2` | ≥ 2 | flowclust cut: t-mixture components fitted to each axis. |
| `fc_rule` | `"boundary"` · `"min_density"` · `"quantile"` · `"posterior_mean"` · `"prior_density"` |  | `"boundary"` |  | flowclust cut: boundary between two components, lowest mixture density between their means, a mixture quantile, the lower mean, or (with fc_prior) where the two prior densities cross. |
| `fc_neg_cluster` | number |  | `1` | ≥ 1 | flowclust cut: the component (by mean, 1-based) the cut sits above. |
| `fc_quantile` | number |  | `0.99` | 0–1 | flowclust quantile rule: the mixture quantile. |
| `fc_lower` | number |  | `0` |  | flowclust quantile rule: lower end of the search interval. |
| `fc_upper` | number |  | `10` |  | flowclust quantile rule: upper end of the search interval. |
| `fc_prior` | boolean |  | `false` |  | fit the flowclust cut and the flowClust ellipse with flowClust's Bayesian prior, elicited by openCyto's prior_flowclust from every FCS file in the project. |
| `fc_nu` | number |  | `4` | ≥ 1 | degrees of freedom of every flowClust t component. |
| `fc_gaussian` | boolean |  | `false` |  | fit the flowclust cut and the flowClust ellipse with Gaussian components (flowClust nu = Inf). |
| `fc_nu_est` | `0` · `1` · `2` · `-1` |  | `0` |  | flowClust nu.est for the cut and the ellipse: 0 keeps fc_nu, 1 one ν solved from its score, 2 one ν per component, -1 one ν maximizing the likelihood (fc_nu is the start). |
| `fc_trans` | `0` · `1` |  | `0` |  | flowclust cut: flowClust trans, 0 no Box-Cox or 1 one λ estimated with the mixture. |
| `fc_select_k` | `"fixed"` · `"BIC"` · `"ICL"` |  | `"fixed"` |  | flowclust cut: fit fc_k components, or fit K = 1 to fc_k and keep the best by BIC or ICL. |
| `fc_random_start` | number |  | `0` | ≥ 0 | flowClust randomStart for the cut and the ellipse: 0 starts from kmeans; n random partitions, the long EM run from the best short EM when n >= 2. |
| `otsu_bins` | number |  | `256` | ≥ 2 | otsu: histogram bins over the axis's range; the cut is the center of one. |
| `probs` | number |  | `0.999` | 0–1 | quantile: the quantile the cut sits at. |
| `quad` | boolean |  | `true` |  | also fit a quadrant gate. |
| `quad_method` | `"sequential"` · `"tmix"` |  | `"sequential"` |  | quadrants: sequential 1-D cuts or the t-mixture gate_quad_tmix. |
| `tmix_k` | number |  | `2` | ≥ 2 | gate_quad_tmix: t-mixture components. |
| `tmix_quantile1` | number |  | `0.8` | 0.01–0.999 | gate_quad_tmix: ellipse quantile of the top-left component. |
| `tmix_quantile3` | number |  | `0.8` | 0.01–0.999 | gate_quad_tmix: ellipse quantile of the bottom-right component. |
| `ellipse` | boolean |  | `false` |  | also fit the flowClust gate on the pair (gate_flowclust_2d). |
| `ellipse_k` | number |  | `2` | ≥ 1 | gate_flowclust_2d: t-mixture components. |
| `ellipse_quantile` | number |  | `0.9` | 0.01–0.999 | gate_flowclust_2d: quantile of the ellipse (or of the transitional χ² length). |
| `transitional` | boolean |  | `false` |  | gate_flowclust_2d: openCyto's transitional polygon instead of the ellipse. |
| `translation` | number |  | `0.25` |  | transitional gate: shift along the eigenvector, as a fraction of its half-length. |
| `singlet` | boolean |  | `true` |  | also fit the singlet gate. |
| `singlet_area` | string |  |  |  | area channel of the singlet gate; empty for FSC-A. |
| `singlet_height` | string |  |  |  | height channel of the singlet gate; empty for FSC-H. |
| `prediction_level` | number |  | `0.99` | 0.5–0.9999 | the prediction band level of the singlet polygon. |
| `wider_gate` | boolean |  | `false` |  | weight the band's ends by the extreme events' Huber weights. |
| `subsample_pct` | number |  |  | 0.01–1 | fit the singlet gate on this fraction of events; empty for every event. |
| `seed` | number |  | `42` |  | R set.seed for the singlet subsample and the kmeans start of a 2-D flowClust fit. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `cuts` | any |  | per axis: the cut, events at or above and at or below it, the rule that chose it, the KDE peaks and valleys |
| `quadrants` | any |  | sequential: the three cuts and which axis was cut first; tmix: the fit, the two ellipses and the corners the quadrants meet at; both: events per quadrant |
| `flowclust_gate` | any |  | gate_flowclust_2d: the fit (weights, means, BIC, outliers), the gated component, its ellipse or transitional polygon, and events inside |
| `singlet` | any |  | the singlet polygon in (area, height), its coefficients, residual scale, seed and events inside |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "auto_gate_flow_cytometry",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### batch_flow_cytometry

**Batch flow cytometry**: _How does each population change across samples, and between groups of samples?_

One strategy, compensation and scale over many project FCS files: each population's count and % per sample (samples it cannot gate listed with the reason); with a sample sheet column, populations compared between groups (Welch t, Kruskal-Wallis, Welch one-way ANOVA) or by two columns (two-way ANOVA, R aov).

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Each sample is one observation; repeated samples of one subject are not independent, which the tests assume.

**Does not:**
- Paired and mixed-effects designs are not modeled.

**Validated:** against the reference implementation by 4 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `samples` | string |  | `""` |  | the FCS files to run, by name or id, comma-separated; empty for every FCS file in the project. |
| `sample_sheet` | string |  | `""` |  | a CSV in the project whose first column, headed sample, names each FCS file; empty for no groups. |
| `group_by` | string |  | `""` |  | the sample sheet's column whose values are the groups to compare. |
| `measure` | `"percentOfParent"` · `"percentOfTotal"` |  | `"percentOfParent"` |  | which percentage is compared. Values: percentOfParent (% of parent), percentOfTotal (% of total). |
| `and_by` | string |  | `""` |  | a second sample-sheet column: each population's percentage by both columns at once, R summary(aov()) with sequential sums of squares (group_by first); empty for none. |
| `interaction` | boolean |  | `false` |  | with and_by, also fit the two columns' interaction (y ~ A * B). |
| `concordance` | string |  | `""` |  | a one-dimensional range gate of the strategy to compare, sample by sample, with openCyto's automated cut (gate_mindensity) on the same parent and channel, scored by Lin's concordance correlation; empty for none. |
| `cluster_channels` | string |  | `""` |  | channels to cut each sample into its own k-means clusters on (asinh), match each sample's clusters to the next's (flowMatch mixed edge cover) and place every pair of samples by earth mover's distance (emdist, at most 4 channels); comma-separated, empty for no cluster matching. |
| `cluster_k` | number |  | `5` |  | clusters per sample (R kmeans centers). |
| `cluster_cofactor` | number |  | `5` |  | each clustered channel is asinh(x / cofactor). |
| `cluster_seed` | number |  | `1` |  | R set.seed before each sample's kmeans. |
| `cluster_max_iter` | number |  | `10` |  | R kmeans iter.max. |
| `cluster_distance` | `"Mahalanobis"` · `"KL"` · `"Euclidean"` |  | `"Mahalanobis"` |  | the distance between two clusters the cover minimizes (flowMatch dist.type). |
| `cluster_penalty` | number |  | `999999` |  | the cost of leaving a cluster unmatched (flowMatch unmatch.penalty). |
| `frequency_channels` | string |  | `""` |  | channels to cluster every sample's events together on (diffcyt's pipeline: asinh, FlowSOM), then compare the samples by their cluster frequencies: Pearson cor(), cosine (lsa) and earth mover's distance (emdist, at most 4 channels); comma-separated, empty for none. |
| `frequency_cofactor` | number |  | `5` |  | each clustered channel is asinh(x / cofactor). |
| `frequency_xdim` | number |  | `10` |  | FlowSOM map columns. |
| `frequency_ydim` | number |  | `10` |  | FlowSOM map rows. |
| `frequency_meta_clustering` | boolean |  | `false` |  | group the map's nodes into metaclusters (ConsensusClusterPlus). |
| `frequency_meta_k` | number |  | `40` |  | metaclusters, with frequency_meta_clustering. |
| `frequency_seed` | number |  | `123` |  | R set.seed before the map is trained. |
| `frequency_ground` | `"euclidean"` · `"manhattan"` |  | `"euclidean"` |  | the earth mover's ground distance between cluster medians (emdist dist). Values: euclidean (Euclidean), manhattan (Manhattan). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `table` | any |  | populations × samples: counts, % of parent, % of total, the samples refused, and `medians` as [population][channel][sample] over `channels`: the reading a dose-response is built from, which a percentage cannot answer (IOP-26b) |
| `comparisons` | any |  | per population: the groups, their means and the tests |
| `two_way` | any |  | per population: the two-way ANOVA table (df, sum of squares, mean square, F, p per term and the residuals), or why none |
| `concordance` | any |  | per sample the manual and automated % of parent and the cut, and Lin's concordance correlation with its 95% interval, scale and location shifts and bias-correction factor |
| `cluster_match` | any |  | per sample its clusters (size, asinh center), each first-sample cluster's track through the samples, the covers between consecutive samples with their cost, and the samples × samples earth mover's distance (or why none) |
| `cluster_frequencies` | any |  | the shared clusters (count and % per sample, asinh medians) and the samples × samples Pearson correlation, cosine similarity and earth mover's distance (or why none) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "batch_flow_cytometry",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### blast_project_sequences

**BLAST project sequences**: _Which of this project's own records carry this span, with what E-values?_

Search a sequence against THIS PROJECT'S OWN records with blastn or blastp, on this machine: the local database is built from every project record of the program's alphabet, and every E-value is computed from that database's own size. Use it to ask which of my constructs, reads or proteins carry this span. Nothing leaves the machine; for public databases use blast_search.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- BLAST+ blastn/blastp scoring, with E-values from this project's database size.

**Does not:**
- Searches only this project's records.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `program` | `"blastn"` · `"blastp"` |  | `"blastn"` |  | blastn searches the nucleotide records, blastp the protein records. Values: blastn (blastn · nucleotide query), blastp (blastp · protein query). |
| `sequence` | string |  |  |  | the query. Wire a record or a sequence output, or paste raw/FASTA. Left empty, the region below is taken from the open record. |
| `region` | `"whole"` · `"selection"` · `"feature"` |  | `"whole"` |  | which part of the open record to search, when no sequence is wired in. Values: whole (the whole record), selection (the current selection), feature (a named feature). |
| `feature` | string |  |  |  | the feature's name, matched case-insensitively on the open record. Only applies when region is feature. |
| `maxExpect` | number |  | `10` | ≥ 0 | E-value cutoff (BLAST+'s -evalue); hits above it are not reported. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | every hit, with its HSPs, accession, organism and the links the service sent |
| `hitCount` | number |  | how many subjects matched |
| `topHit` | any |  | the best hit by E-value: what a "what is this?" step reads |
| `topExpect` | number or null |  | the best hit's E-value; wire into a $when to branch on significance |
| `topIdentity` | number | % | percent identity of the best hit's best HSP |
| `topCoverage` | number |  | what fraction of the query the best hit covers, 0–1 |
| `sequences` | string |  | the hit subjects as FASTA, ready to wire straight into an alignment or a tree |
| `tabular` | string |  | the hits as BLAST's own outfmt 6 table, for download or a downstream parser |
| `provenance` | any |  | the binary, the command line EBI ran, the databases as built, and the search space the E-values are relative to |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "blast_project_sequences",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### blast_search

**BLAST search**: _Which public sequences resemble this one, with what E-values?_

Search a sequence against NCBI BLAST+ at EMBL-EBI (blastn, blastp, blastx, tblastn or tblastx) over ENA, UniProtKB, PDB and the vector-screening sets. This is the similarity search a methods section cites: it turns an unnamed span into named homologues with E-values, and hands the hits, the tabular report and the job id downstream. The sequence LEAVES THE MACHINE.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network; the sequence leaves the machine.
- E-values are relative to the database searched.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `program` | `"blastn"` · `"blastp"` · `"blastx"` · `"tblastn"` · `"tblastx"` |  | `"blastn"` |  | which BLAST program. The QUERY alphabet is derived from it and never asked for: blastx takes DNA and searches protein, tblastn the reverse. Values: blastn (blastn · dna query), blastp (blastp · protein query), blastx (blastx · dna query), tblastn (tblastn · protein query), tblastx (tblastx · dna query). |
| `sequence` | string |  |  |  | the query. Wire a record or a sequence output, or paste raw/FASTA. Left empty, the region below is taken from the open record. |
| `region` | `"whole"` · `"selection"` · `"feature"` |  | `"whole"` |  | which part of the open record to search, when no sequence is wired in. Values: whole (the whole record), selection (the current selection), feature (a named feature). |
| `feature` | string |  |  |  | the feature's name, matched case-insensitively on the open record. Only applies when region is feature. |
| `databases` | string[] |  |  |  | database ids to search, as the service names them (em_rel, uniprotkb, pdb, emvec…). Several are searched together. Left empty, the service's OWN default for this program's context is used and reported back. |
| `parameters` | string |  |  |  | every other advertised parameter, one `id=value` per line, using the service's own ids (exp, matrix, filter, gapopen, gapext, wordsize, alignments, scores, taxids…). Left empty each keeps the service's default for this context. An id the service does not advertise is refused by name rather than dropped. |
| `email` | string |  |  |  | EBI requires a contact address on every submission (their abuse contact, not a login). Left empty, the one saved in any EMBL-EBI panel is used. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | every hit, with its HSPs, accession, organism and the links the service sent |
| `hitCount` | number |  | how many subjects matched |
| `topHit` | any |  | the best hit by E-value: what a "what is this?" step reads |
| `topExpect` | number or null |  | the best hit's E-value; wire into a $when to branch on significance |
| `topIdentity` | number | % | percent identity of the best hit's best HSP |
| `topCoverage` | number |  | what fraction of the query the best hit covers, 0–1 |
| `sequences` | string |  | the hit subjects as FASTA, ready to wire straight into an alignment or a tree |
| `tabular` | string |  | the hits as BLAST's own outfmt 6 table, for download or a downstream parser |
| `jobId` | string |  | the dispatcher job id: what a methods section cites and what re-fetches this exact result |
| `provenance` | any |  | the binary, the command line EBI ran, the databases as built, and the search space the E-values are relative to |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "blast_search",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### build_blast_hit_network

**Build BLAST hit network**: _At this identity cut-off, how many groups do these hits fall into?_

Build a similarity network of a BLAST search's own hits: every pair of subjects that reach a percent-identity cut-off is joined, the connected components are the groups, and the nodes are laid out either by a force simulation or on the first two principal coordinates of the distance matrix. This is the EFI-EST and CLANS reading of a hit table: it answers how many groups there are and which subjects are joined to nothing, which a tree's branch lengths bury.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed</sub>

**Assumes:**
- The HSPs are the alignment, projected onto the query as for the tree.
- Identity is 1 − distance under the chosen model; pairs the model cannot define are never joined.

**Does not:**
- Nucleotide programs only, as for the tree.
- The layout is a picture of the components; the counts are what to quote.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `hits` | object[] |  |  |  | the subjects to group · wire a BLAST node's `hits` output here. Each hit's own HSPs are the alignment the distances are measured over. |
| `program` | `"blastn"` · `"megablast"` · `"dc-megablast"` · `"blastp"` · `"blastx"` · `"tblastn"` · `"tblastx"` |  | `"blastn"` |  | the program that produced those hits, as the search reported it (`provenance.program`). Only the nucleotide programs can be grouped: every distance model in the phylogenetics engine is a nucleotide model, so blastp and the translated programs are refused with that reason rather than measured on protein. |
| `query_length` | number |  | `0` | ≥ 0 | the query's length in bases, as the search reported it (`provenance.queryLength`): the axis the hits are anchored to. |
| `min_column_share` | number |  | `0.5` | 0–1 | drop a subject that aligns to less than this share of the anchored axis. A hit covering a tenth of the query is a real hit and a misleading tip: its distance to everything else is mostly gaps. |
| `include_query` | boolean |  | `true` |  | put the query in the network as a node of its own. |
| `threshold` | number |  | `0.7` | 0–1 | join two subjects when they are at least this identical, 0 to 1. The cut-off IS the result: raise it and the groups split. |
| `method` | `"fr"` · `"pcoa"` |  | `"fr"` |  | the layout. `fr` is the Fruchterman-Reingold force simulation; `pcoa` places the nodes on the first two principal coordinates of the distance matrix, which is reproducible and carries a variance share. Values: fr (Force-directed (Fruchterman-Reingold)), pcoa (Principal coordinates). |
| `model` | `"raw"` · `"N"` · `"TS"` · `"TV"` · `"JC69"` · `"K80"` · `"F81"` · `"K81"` · `"F84"` · `"T92"` · `"TN93"` · `"logdet"` · `"indel"` · `"indelblock"` |  | `"raw"` |  | the nucleotide model the pairwise identities are measured under. |
| `iterations` | number |  | `50` | 1–1000 | force-layout iteration cap; the run reports whether it settled before it. Only applies when method is fr. |
| `spacing` | number |  | `1` | 0.1–10 | multiplier on the force layout's optimal distance. Above 1 the nodes spread, which is what makes a clique of near-identical subjects readable instead of one point. Only applies when method is fr. |
| `seed` | number |  | `1` | ≥ 0 | the layout's starting spiral, so a re-run is reproducible and a different seed is a real re-run. Only applies when method is fr. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `reading` | string |  | one paragraph, written from this run: how many groups at this cut-off, the largest, the unjoined, and how far to trust the layout |
| `components` | number |  | how many groups the subjects fall into at this cut-off: the reading |
| `singletons` | number |  | subjects joined to nothing at this cut-off, which is a finding of its own |
| `edges` | number |  | how many pairs reached the cut-off |
| `groups` | any |  | each group, by subject name |
| `report` | any |  | the whole network: nodes with their positions, edges with their identities, the dropped rows, the undefined pairs and the layout provenance |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "build_blast_hit_network",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### build_cgmlst_scheme

**Build cgMLST scheme**: _Which loci do these genomes define, and which of them does nearly every genome carry?_

Build a gene-by-gene (cgMLST) scheme from your OWN genomes, when no public scheme exists for the organism: chewBBACA's CreateSchema picks one representative coding sequence per locus, AlleleCall then adds every allele the genomes hold, and ExtractCgMLST keeps the loci nearly all of them carry. Returns the scheme as a FASTA in the `<locus>_<alleleId>` form call_cgmlst_alleles takes, both whole and cut to the core. Give the genomes as assembly contigs or as coding sequences, naming each record's strain in its header. Validated against chewBBACA 3.5.4 with BLAST+ 2.17.0.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- A locus is a cluster of proteins separated at the BLAST score ratio given; it is named after the coding sequence it was first seen as.
- chewBBACA's own fixed clustering constants (40 length groups, 0.2 to join a cluster, 0.9 to be the same sequence) are upstream's and are not options.

**Does not:**
- Locus names and allele numbers are this run's. They match no published scheme, and another build of the same genomes agrees with neither.
- A core genome is only as good as the genomes given: over a handful, nearly every locus looks core.
- A locus nothing in these genomes carries cannot be in the scheme, so a scheme built from one lineage does not describe the species.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `genomes` | string | **yes** |  |  | the genomes as a FASTA, naming each record's strain in its header: `>contig1 [strain=isolate-01]`. Records naming no strain fall to `strain`. |
| `strain` | string |  | `"strain"` |  | the name of the strain for records whose header names none. |
| `input_kind` | `"cds"` · `"genome"` |  | `"genome"` |  | whether the sequences are predicted coding sequences or assembly contigs, in which genes are predicted first. Values: cds (Coding sequences), genome (Assembly contigs). |
| `gene_model` | `"train"` · `"meta"` |  | `"train"` |  | how genes are found: trained on each strain (at least 20 kb each), or by the metagenomic models. Values: train (Trained on the strain), meta (Metagenomic models). Only applies when input_kind is genome. |
| `thresholds` | string |  | `"0.95,0.99,1"` |  | the shares of the genomes a locus must be present in to count as core, separated by commas. The strictest is the scheme returned as core_scheme. |
| `bsr` | number |  | `0.6` | 0–1 | at or above which two proteins are one locus. Advanced. |
| `min_length` | number |  | `201` | ≥ 0 | shortest coding sequence that can SEED a locus, in bases. It does not limit the alleles added to that locus later. In bp. Advanced. |
| `size_threshold` | number |  | `0.2` | 0–1 | how far from the locus's usual length a gene may be, as a fraction, before its call is withheld as ASM or ALM. Advanced. |
| `genetic_code` | number |  | `11` | ≥ 1 | NCBI genetic code number. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `scheme` | string or null |  | the whole scheme as a FASTA, every record `<locus>_<alleleId>` — wire into call_cgmlst_alleles' `scheme` |
| `core_scheme` | string or null |  | the same, cut to the loci present in at least the strictest share asked for |
| `core` | any |  | per threshold: the share, how many loci reach it, and their names |
| `loci` | any |  | per locus: its name, how many alleles the genomes hold, and how many genomes carry it |
| `curve` | any |  | genomes added from the most complete to the least, and the core size at each threshold so far — how far the core has settled |
| `profiles_table` | string or null |  | the genomes' own profiles against the new scheme, tab-separated, which compare_strain_profiles reads |
| `summary` | any |  | genomes, loci, alleles, core size and the coding sequences read |
| `reading` | string |  | one line: the loci built, the alleles they carry, and how many are core |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "build_cgmlst_scheme",
  "arguments": {
    "genomes": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### calibrate_flow_cytometry_beads

**Calibrate flow cytometry beads**: _Which bead population is each event, and how does each channel map to MEF?_

flowBeads gateBeads on a calibration-bead FCS tube in the project and its lot's MEF table: every bead population (flowCore's default logicle, quantile-seeded R k-means per channel, the median label per event), each population's count, mean, SD and CV per channel, and for every certified channel the least-squares line trans(MEF) = alpha + beta * trans(MFI) with its residual standard error.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The tube holds K bead populations, K the rows of the MEF table, the blank first.

**Does not:**
- flowBeads' scatter gate (norm2Filter) is a separate step and is not applied, as gateBeads does not.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `tube` | string | **yes** |  |  | the bead FCS file in the project, by name or id. |
| `mef` | string | **yes** |  |  | the lot's MEF table in the project (';'-separated, the blank row first), by name or id. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `mef` | any |  | per certified channel: alpha, beta and the residual standard error |
| `stats` | any |  | per channel, per bead population: count, mean, SD, CV |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "calibrate_flow_cytometry_beads",
  "arguments": {
    "tube": "<string>",
    "mef": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### call_cgmlst_alleles

**Call cgMLST alleles**: _Which allele does each strain carry at each locus of this scheme, and why has a locus none?_

Call the core-genome MLST allelic profile of one or more bacterial strains against a gene-by-gene scheme, with every class chewBBACA assigns: EXC (known allele), INF (new allele), NIPH and NIPHEM (paralogs), PLOT3, PLOT5 and LOTSC (cut by a contig end), ASM and ALM (unusual length), PAMA (one gene at several loci), LNF and PLNF (not found). `mode` picks how far it looks: exact DNA, exact protein, clustered proteins, or the full search. Give the scheme as a FASTA whose record ids are `<locus>_<alleleId>`, and the strains as coding sequences or as assembly contigs. Validated against chewBBACA 3.5.4 with BLAST+ 2.17.0 on twelve E. coli strains.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The scheme's record ids follow chewBBACA's `<locus>_<alleleId>` convention, so the locus and allele id are read from the header.
- The scheme's loci are whole coding sequences. The partial gene fragments of a classical seven-locus MLST scheme are not.

**Does not:**
- New alleles are numbered within the run. Only the scheme's curators can give a number other laboratories share.
- A locus absent from the scheme is not reported; the profile covers the scheme's loci only.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `scheme` | string | **yes** |  |  | the cgMLST scheme as a FASTA, every record id `<locus>_<alleleId>` (chewBBACA's per-locus files concatenated). |
| `cds` | string | **yes** |  |  | the strain's coding sequences or contigs as a FASTA. For several strains, name each record's strain in its header: `>contig1 [strain=isolate-01]`. |
| `strain` | string |  | `"strain"` |  | the name of the strain for records whose header names none. |
| `input_kind` | `"cds"` · `"genome"` |  | `"cds"` |  | whether the sequences are predicted coding sequences or assembly contigs, in which genes are predicted first. Values: cds (Coding sequences), genome (Assembly contigs). |
| `gene_model` | `"train"` · `"meta"` |  | `"train"` |  | how genes are found: trained on each strain (at least 20 kb each), or by the metagenomic models. Values: train (Trained on the strain), meta (Metagenomic models). Only applies when input_kind is genome. |
| `mode` | `"exact"` · `"protein"` · `"clustered"` · `"full"` |  | `"full"` |  | how far to look, each stage taking only what the one before left: exact DNA, exact protein, proteins clustered to a representative, everything. Values: exact (Exact DNA), protein (Exact protein), clustered (Clustered proteins), full (Full). |
| `bsr` | number |  | `0.6` | 0–1 | least ratio of the alignment score to the representative's self-score. Only applies when mode is clustered or full. Advanced. |
| `size_threshold` | number |  | `0.2` | 0–1 | how far from the locus's usual length a gene may be, as a fraction, before it is ASM or ALM. Only applies when mode is clustered or full. Advanced. |
| `min_length` | number |  | `201` | ≥ 0 | shortest coding sequence considered beyond exact DNA, in bases. Only applies when mode is protein or clustered or full. Advanced. |
| `genetic_code` | number |  | `11` | ≥ 1 | NCBI genetic code number. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `profile` | any |  | one row per strain and locus: strain, locus, value (allele id, INF-<id> for a new one, else the class), class, meaning, matched alleles, and `at` — where the called gene lies on its contig, for contig input |
| `gene_locations` | any |  | per called locus, where its gene lies: strain, locus, contig, begin, end and strand, 1-based inclusive. Empty when the input was coding sequences rather than contigs, because then no position was derived |
| `profiles_table` | string or null |  | the profiles as a tab-separated table, strains by loci, which compare_strain_profiles reads |
| `profile_record` | object or null |  | one strain's profile as a record; wire several calls into compare_strain_profiles' `records`. Empty when the run typed several strains: their profiles are in profiles_table |
| `novel_alleles` | string or null |  | the new alleles as a FASTA, ready to append to the scheme |
| `strains` | any |  | per strain: the number of loci in each class and the coding sequences given, classified and invalid |
| `counts` | any |  | how many calls fell in each class, over all strains |
| `summary` | any |  | strains, loci, coding sequences, calls given an allele, new alleles and the call rate |
| `reading` | string |  | one line: how many loci were given an allele, known and new |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_cgmlst_alleles",
  "arguments": {
    "scheme": "<string>",
    "cds": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### characterize_gate_response

**Characterize Gate response**: _What are this gate's ymin, ymax, K and n, measured rather than assumed?_

Fit a MEASURED titration to a gate's four response parameters (ymin, ymax, K and n): the same equation and the same units a Cello UCF carries, so a gate characterised at your bench can be read beside the published ones. Give it the input level of each point and what the gate put out; give it the autofluorescence and measurement-standard medians too and it converts raw fluorescence to RPU first, by the published ratio. This is the LEARN leg: every other circuit tool reads fitted parameters, and this is the one that produces them.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The response is the UCF's own equation, `ymin + (ymax - ymin) / (1.0 + (x / K)^n)`.
- A reading in RPU is relative to BBa_J23101 measured in the same run on the same instrument (Kelly et al. 2009, J Biol Eng 3:4 (doi:10.1186/1754-1611-3-4)).
- Residuals are minimised in log10 of the output, which no authority publishes: it is this engine's choice, so that the OFF state constrains the fit at all.

**Does not:**
- It fits the points it is given: a titration that never crosses the half-maximum places K by extrapolation, and the result says so.
- It does not judge whether the gate is usable in a circuit: that is the dynamic range `design_genetic_circuit` predicts from these parameters.
- RPU cancels instrument and condition, not host: parameters measured in your strain describe your strain.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `inputs` | number[] | **yes** |  |  | the input level at each titration point, in RPU, in the same order as `outputs`. |
| `outputs` | number[] | **yes** |  |  | what the gate produced at each point: already in RPU, or the raw median fluorescence when `autofluorescence` and `standard` are given. |
| `autofluorescence` | number |  |  | ≥ 0 | median fluorescence of the autofluorescence control: cells carrying no reporter. Given with `standard`, every output is converted to RPU before the fit. |
| `standard` | number |  |  | ≥ 0 | median fluorescence of the cells carrying the measurement standard (p15A plasmid, constitutive YFP from BBa_J23101), measured in the same run. |
| `output_unit` | `"rpu"` · `"instrument"` |  | `"rpu"` |  | what `outputs` are in: `rpu` when they are already relative promoter units (a published curve, or a conversion done upstream), `instrument` for raw medians, which are converted only if `autofluorescence` and `standard` are given, and otherwise fitted as given with the parameters left in the instrument's units. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `ymin` | number |  | minimal transcription: the gate's output when its input is saturating, in RPU: the leak that decides whether a circuit composes |
| `ymax` | number |  | maximal transcription, in RPU |
| `K` | number |  | the half-maximum: the input level at which the output is halfway between ymin and ymax, in RPU |
| `n` | number |  | cooperativity: how sharply the gate switches |
| `log_rmse` | number | log10 output | root mean squared residual in log10 of the output: the objective's own units, so 0.05 is about 12% off per point |
| `points` | number |  | how many usable points the fit stands on |
| `caveats` | any |  | what this fit does NOT establish, generated from the run: an extrapolated half-maximum, a span under one decade, points dropped as unusable |
| `equation` | string |  | the equation these parameters belong to, so a reader never has to assume which Hill form |
| `unit` | string |  | what the levels are relative to, or that they were taken as given |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "characterize_gate_response",
  "arguments": {
    "inputs": [],
    "outputs": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### check_assay_decay

**Check assay decay**: _How often do a published assay's oligos mismatch the genomes circulating now, and where in each oligo do the mismatches sit?_

Check a published PCR or sequencing assay against the sequences that are circulating now: for each oligo, where its best binding site is in each genome, how many positions mismatch, and whether a mismatch sits in the 3′ end a polymerase has to extend through. It answers the question an assay's age raises (the design was made against the genomes available on the day, and the target has drifted under it since) as a RATE per oligo with an exact binomial interval, plus the mismatch count at each position of the oligo, which is the shape a manufacturer's own in-silico inclusivity table takes. IUPAC codes in an oligo are read as the breadth its designers meant, so a position a code covers is never a mismatch; a site overlapping ambiguous bases in a submitted assembly is missing data and leaves that genome out of that oligo's denominator rather than counting as a match or a mismatch. A probe gets no 3′-end rate, because it is not extended. Graded against EMBOSS fuzznuc on every oligo of twelve published SARS-CoV-2 assays over 400 genomes.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Each oligo's best binding site in a genome is where it binds.
- IUPAC codes in an oligo mean the breadth its designers intended.

**Does not:**
- A mismatch count is not an amplification failure: its effect depends on chemistry, position and temperature.
- Genomes with ambiguous bases under a site leave that oligo's denominator rather than counting.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `assay` | string |  | `"assay"` |  | what the assay is called, for the result to name. |
| `primers` | string[] |  |  |  | the assay's primers, 5′→3′, IUPAC allowed. Written `name=SEQUENCE` to carry the published name. |
| `probes` | string[] |  |  |  | the assay's probes, 5′→3′. Scored the same way but with no 3′-end rule: a probe is not extended. |
| `sequences` | string[] | **yes** |  |  | the genomes to check against: wire upstream records here, or list library document names. |
| `include_subject` | boolean |  | `true` |  | also check the node's subject (the open or wired record). |
| `three_prime_window` | number |  | `5` | 1–10 | how many bases from a primer's 3′ end count as its 3′ end. 5 is the window Primer-BLAST's own specificity rule uses. In bp. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `oligos` | any |  | per oligo: genomes scored, genomes with a mismatch, the rate and its exact 95% interval, the 3′-end count, and the mismatch count at each position |
| `worst` | any |  | the oligo with the highest mismatch rate, which is the one that decides the assay |
| `worstRate` | number |  | that oligo's mismatch rate, for a threshold downstream |
| `threePrime` | number |  | how many (primer, genome) pairs carry a mismatch in the 3′-end window |
| `sites` | any |  | every (oligo, genome) site: strand, start, the mismatching positions and whether the genome could be scored |
| `result` | any |  | the full result |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "check_assay_decay",
  "arguments": {
    "sequences": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### check_flow_cytometry_quality

**Check flow cytometry quality**: _Which stretches of this acquisition were unstable, and which events should be removed?_

Acquisition quality over time by flowAI (flow rate, signal, dynamic range), PeacoQC (peak trajectories, isolation tree, MAD) or flowCut (deviant and low-density segments): events kept, removal per cause per time bin, and the tool’s own table, in raw $TIMESTEP ticks.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Events are stored in acquisition order with a time channel.

**Does not:**
- One file per call; flowAI’s outlier_binsFS and interactive modes are not implemented.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `tool` | `"flowai"` · `"peacoqc"` · `"flowcut"` |  | `"flowai"` |  | the method. Values: flowai (flowAI), peacoqc (PeacoQC), flowcut (flowCut). |
| `flowai_remove_from` | `"all"` · `"FR_FS"` · `"FR_FM"` · `"FS_FM"` · `"FR"` · `"FS"` · `"FM"` |  | `"all"` |  | flowAI: which checks remove events. Only applies when tool is flowai. |
| `flowai_decomp` | `"cffilter"` · `"loess"` |  | `"cffilter"` |  | flowAI decompFR: the flow rate's trend by the Christiano-Fitzgerald filter or loess. Values: cffilter (CF filter), loess (loess). Only applies when tool is flowai. |
| `flowai_mode_dev` | number |  | `0` | ≥ 0 | flowAI ModeDevFR: also flag rate bins whose trend lies this many SDs from its mode; 0 for none. Only applies when tool is flowai. |
| `flowai_outlier_bins` | boolean |  | `false` |  | flowAI outlier_binsFS: remove the signal check's outlier bins too. Only applies when tool is flowai. |
| `peaco_mad` | number |  | `6` | ≥ 1 | PeacoQC MAD. Only applies when tool is peacoqc. |
| `peaco_it_limit` | number |  | `0.6` | 0.1–1 | PeacoQC isolation tree limit. Only applies when tool is peacoqc. |
| `peaco_consecutive` | number |  | `5` | ≥ 1 | PeacoQC consecutive bins. Only applies when tool is peacoqc. |
| `flowcut_segment` | number |  | `500` | ≥ 50 | flowCut segment (events). Only applies when tool is flowcut. |
| `flowcut_max_perc_cut` | number |  | `0.3` | 0–1 | flowCut MaxPercCut. Only applies when tool is flowcut. |
| `flowcut_max_valley_hgt` | number |  | `0.1` | 0–1 | flowCut MaxValleyHgt. Only applies when tool is flowcut. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `kept` | number |  | events kept |
| `table` | any |  | the method's own result table |
| `causes` | any |  | per cause: events flagged, whether it removes, and flagged events per time bin |
| `channels` | any |  | the per-channel table (changepoints, MAD contribution, margins) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "check_flow_cytometry_quality",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### check_primer_specificity

**Check primer specificity**: _Do these primer pairs make products off their template, and which pair ranks best by it?_

Check primer pairs for products off their template, the way NCBI Primer-BLAST does, and rank them by it: each distinct primer is searched against a sequence database at EMBL-EBI with short-query BLAST, hits are paired into products by Primer-BLAST's own mismatch rule, and the template is searched too so the record identical to it is recognized as the intended target. Pairs with no product elsewhere rank first, in the order given, then pairs not checked, then pairs with a named unintended product. Primer sequences and the template LEAVE THE MACHINE; the database is a collection, not an assembled genome, and cannot be filtered by organism.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- Primer-BLAST's mismatch rule for pairing hits into products.
- The EMBL-EBI database searched is a collection, not an assembled genome.

**Does not:**
- Needs the network; cannot be filtered by organism.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `forward` | string |  |  |  | one pair's forward primer, 5'→3' (wire design_primers' `forward`). |
| `reverse` | string |  |  |  | that pair's reverse primer, 5'→3' (wire design_primers' `reverse`). |
| `pairs` | string |  |  |  | several pairs to rank, one per line as `forward reverse` (whitespace or a comma between), in their design order. Taken instead of forward/reverse when given. |
| `template` | string |  |  |  | the sequence the pairs were designed on. Searched too: the database record identical to it is where the intended product lives. Left empty, the open record is used; with neither, every product counts as unintended and the result says so. |
| `database` | string |  |  |  | the nucleotide database id, as the service names it (em_all, em_rel_hum…). Left empty, the service's OWN nucleotide default is used and reported back. |
| `top_n` | number |  | `5` | 1–14 | how many of the pairs, from the top, to search. The rest rank as unchecked. At most 14, so the batch stays inside EMBL-EBI's 30 searches. |
| `email` | string |  |  |  | EBI requires a contact address on every submission (their abuse contact, not a login). Left empty, the one saved in any EMBL-EBI panel is used. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `ranked` | any |  | every pair in ranked order: its design rank, standing (specific, unchecked, non-specific), intended products and unintended products with subject, span, length and mismatches |
| `forward` | string |  | the top-ranked pair's forward primer (wire into pcr_amplify) |
| `reverse` | string |  | the top-ranked pair's reverse primer |
| `specificCount` | number |  | pairs with no product off the template; wire into a $when to branch on "any specific pair" |
| `identical` | any |  | database records identical to the template, whose products are the intended ones |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "check_primer_specificity",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### check_rows

**Check rows**: _Does every row of this table satisfy the rule, and which rows broke it?_

A QC gate over a TABLE: assert something about every row at once (every band inside a size window, no guide above an off-target score, at least three assays under a penalty). Fails the pipeline (so everything downstream skips) and names the rows that broke the rule.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The rule given is the real acceptance criterion for every row.

**Does not:**
- Asserts the same thing of every row; a cross-row comparison needs summarize_rows first.

**No scientific claim:** Applies a rule to each row and stops the run; the science is in whatever produced the table.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `items` | string[] | **yes** |  |  | the rows to check. Wire a json/list output (bands, guides, assays, amplicons). |
| `field` | string |  |  |  | which field of each row to test (e.g. `size`, `score`). Leave empty when the rows are plain numbers. |
| `require` | `"all"` · `"any"` · `"none"` · `"at_least"` · `"at_most"` · `"exactly"` |  | `"all"` |  | what must hold across the table. Values: all (every row), any (at least one row), none (no row), at_least (at least N rows), at_most (at most N rows), exactly (exactly N rows). |
| `count` | number |  |  | ≥ 0 | N, for the counted requirements. Only applies when require is at_least or at_most or exactly. |
| `operator` | `"=="` · `"!="` · `">"` · `">="` · `"<"` · `"<="` · `"between"` · `"in"` · `"not_in"` · `"contains"` · `"is_true"` · `"not_empty"` |  | `">="` |  | how each row is compared. Values: == (equals), != (does not equal), > (greater than), >= (at least), < (less than), <= (at most), between (between (inclusive)), in (is one of), not_in (is none of), contains (contains text), is_true (is true), not_empty (is not empty). |
| `value` | number |  |  |  | the value to compare against. Only applies when operator is == or != or > or >= or < or <=. |
| `min` | number |  |  |  | lower bound, inclusive. Only applies when operator is between. |
| `max` | number |  |  |  | upper bound, inclusive. Only applies when operator is between. |
| `set` | string[] |  |  |  | the values the field must be one of (or none of). Only applies when operator is in or not_in. |
| `text` | string |  |  |  | the text the field must contain. Only applies when operator is contains. |
| `label` | string |  |  |  | what this gate is checking, in your words. It becomes the message when it fails. |
| `report_only` | boolean |  | `false` |  | report the verdict instead of stopping the run: wire `passed` (or `failed`) into another step's condition to choose a branch. |
| `record` | string |  |  |  | optional: the record this gate is guarding. It comes back out of `record` when the check passes, so the gate sits in the middle of a chain. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `passed` | boolean |  | whether the requirement held. As a gate this is true whenever it is read downstream; with `report_only` on it is the real verdict, for driving a branch |
| `failed` | boolean |  | the opposite verdict, so the ELSE arm of a branch needs no extra step. Only meaningful with `report_only` on |
| `record` | object or null |  | the guarded record, unchanged. Wire it into the next node's $subject to make that step conditional |
| `matched` | number |  | how many rows met the per-row condition |
| `offenders` | any |  | the rows that did NOT meet it: what to look at when the gate fails |
| `message` | string |  | what was checked, in words |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "check_rows",
  "arguments": {
    "items": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### classify_flow_cytometry_events

**Classify flow cytometry events**: _Which population would a model trained on the gated ones assign each event to, or where does the density put a 2-D gate?_

Supervised and density gating on a project FCS file: a random forest (R randomForest 4.7) or a C-classification SVM (e1071 / libsvm) trained on the events of two or more of the strategy's populations (each event in exactly one of them, at most N per class drawn by R's sample()) and applied to every event of the parent, with out-of-bag or training confusion and Gini importance; or flowDensity 1.46's 2-D density gate on a channel pair (deGate threshold per channel, kept side, convex hull). Values on the display scale, compensated as chosen.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The training populations are correct and representative of the events to be labeled; every event is forced into one class.

**Does not:**
- flowDensity's ellipse gate, control-file and margin options are not ported; nu-SVMs are not ported.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `classifier` | `"forest"` · `"svm"` · `"flowdensity"` |  | `"forest"` |  | random forest, support-vector machine, or flowDensity. |
| `classes` | string |  | `""` |  | comma-separated populations whose events are the classes (2 or more). |
| `channels` | string |  | `""` |  | comma-separated feature channels; empty for every channel but time. |
| `parent` | string |  | `""` |  | the population classified or density-gated; empty for all events. |
| `per_class` | number |  | `1000` | ≥ 0 | training events drawn per class (0 all). |
| `classify_seed` | number |  | `1` |  | the R seed. |
| `ntree` | number |  | `500` | ≥ 1 | trees. |
| `mtry` | number |  | `0` | ≥ 0 | channels tried per split; 0 for the square root of their count. |
| `nodesize` | number |  | `1` | ≥ 1 | minimum terminal node size. |
| `kernel` | `"radial"` · `"linear"` · `"polynomial"` · `"sigmoid"` |  | `"radial"` |  | the support-vector kernel. |
| `cost` | number |  | `1` |  | the support-vector cost. |
| `gamma` | number |  | `0` | ≥ 0 | the kernel gamma; 0 for 1 / the channel count. |
| `x` | string |  | `""` |  | flowDensity: the X channel. |
| `y` | string |  | `""` |  | flowDensity: the Y channel. |
| `side_x` | `"above"` · `"below"` · `"none"` |  | `"above"` |  | flowDensity: the side kept on X. |
| `side_y` | `"above"` · `"below"` · `"none"` |  | `"above"` |  | flowDensity: the side kept on Y. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `classes` | any |  | per class: events in it alone, trained on, predicted in the parent |
| `confusion` | any |  | observed × predicted over the training events, and the error |
| `gate` | any |  | flowDensity's thresholds, count, proportion and hull |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "classify_flow_cytometry_events",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### cluster_flow_cytometry_events

**Cluster flow cytometry events**: _Which clusters do the events of this population form, and how large is each?_

Clusters every event of an FCS file's population by k-means (R stats::kmeans: Hartigan-Wong, Lloyd, Forgy, MacQueen), DBSCAN, HDBSCAN or spectral clustering (scikit-learn, nearest-neighbor affinity, cluster_qr), PhenoGraph (Rphenograph's k-nearest-neighbor Jaccard graph, then R igraph cluster_louvain or cluster_leiden), flowPeaks or SamSPECTRAL (Bioconductor, on the plotted pair), a Gaussian mixture (R mclust Mclust: spherical EII/VII, diagonal EEI/VEI/EVI/VVI or ellipsoidal EEE/VEE/EVE/VVE/EEV/VEV/EVV/VVV covariance, or all of them compared, G and model chosen by BIC), or X-shift (VorteX: angular-distance kNN density gradient, roots merged by a density path and a Mahalanobis threshold). On the display scale; returns each cluster's events and channel medians, the per-event labels, and the method's own readouts.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Clusters are separable on the chosen channels after the display transform.

**Does not:**
- One file per call. flowPeaks and SamSPECTRAL cluster the plotted pair only (two channels).
- The Gaussian mixture offers all 14 of mclust's covariance models (no noise component, no prior).
- X-shift runs one K per call (VorteX sweeps a K range; call once per K to compare).

**Validated:** against the reference implementation by 10 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `plot_x` | string |  |  |  | channel (PnN or PnS) on the density plot's x axis; empty for no plot. |
| `plot_y` | string |  |  |  | channel on the plot's y axis. |
| `plot_population` | string |  |  |  | the population plotted; empty for all events. |
| `channels` | string |  |  |  | channels to cluster on, comma-separated; empty for every fluorescence channel (flowPeaks and SamSPECTRAL take plot_x and plot_y). |
| `downsample` | `"none"` · `"spade"` · `"random"` |  | `"none"` |  | downsample before clustering: none, spade (density-dependent) or random; the rest take their nearest clustered event’s label. |
| `downsample_percent` | number |  | `10` | 0.01–100 | percent of events kept (SPADE: of those left after exclusion). |
| `downsample_exclude_percent` | number |  | `1` | 0–99 | SPADE exclude_pctile, percent: the sparsest events dropped as noise. |
| `spade_kernel_mult` | number |  | `5` | ≥ 0 | SPADE kernel_mult: density radius in median nearest-neighbor distances. |
| `spade_apprx_mult` | number |  | `1.5` | ≥ 0 | SPADE apprx_mult: events this close share a density count. |
| `spade_med_samples` | number |  | `2000` | ≥ 1 | SPADE med_samples: events sampled for the median nearest-neighbor distance. |
| `cluster_method` | `"kmeans"` · `"dbscan"` · `"hdbscan"` · `"phenograph"` · `"flowpeaks"` · `"samspectral"` · `"spectral"` · `"mclust"` · `"xshift"` |  | `"phenograph"` |  | the clustering method. |
| `seed` | number |  | `42` |  | R set.seed (k-means, PhenoGraph, SamSPECTRAL, mclust subset). |
| `kmeans_centers` | number |  | `8` | ≥ 1 | k-means centers. |
| `kmeans_algorithm` | `"Hartigan-Wong"` · `"Lloyd"` · `"Forgy"` · `"MacQueen"` |  | `"Hartigan-Wong"` |  | k-means algorithm. |
| `kmeans_nstart` | number |  | `1` | ≥ 1 | k-means random starts (nstart). |
| `kmeans_max_iter` | number |  | `10` | ≥ 1 | k-means iter.max. |
| `dbscan_eps` | number |  | `0.05` | ≥ 0 | DBSCAN radius on the display scale. |
| `dbscan_min_samples` | number |  | `5` | ≥ 1 | DBSCAN core neighbors. |
| `hdbscan_min_cluster_size` | number |  | `50` | ≥ 2 | HDBSCAN min_cluster_size. |
| `hdbscan_min_samples` | number |  |  | ≥ 1 | HDBSCAN min_samples; empty means min_cluster_size. |
| `hdbscan_method` | `"eom"` · `"leaf"` |  | `"eom"` |  | HDBSCAN cluster_selection_method. |
| `hdbscan_allow_single` | boolean |  | `false` |  | HDBSCAN allow_single_cluster. |
| `pheno_k` | number |  | `30` | ≥ 2 | PhenoGraph nearest neighbors. |
| `pheno_community` | `"louvain"` · `"leiden"` |  | `"louvain"` |  | PhenoGraph community search. |
| `pheno_resolution` | number |  | `1` | ≥ 0 | PhenoGraph resolution. |
| `pheno_iterations` | number |  | `2` |  | Leiden n_iterations; negative iterates until stable. |
| `flow_peaks_tol` | number |  | `0.1` | 0–1 | flowPeaks tol. |
| `flow_peaks_h0` | number |  | `1` | ≥ 0 | flowPeaks h0. |
| `flow_peaks_h` | number |  | `1.5` | ≥ 0 | flowPeaks h. |
| `sam_sigma` | number |  | `200` | ≥ 1 | SamSPECTRAL normal.sigma. |
| `sam_separation` | number |  | `0.7` | 0–1 | SamSPECTRAL separation.factor. |
| `sam_m` | number |  | `500` | ≥ 10 | SamSPECTRAL representatives (m). |
| `spectral_clusters` | number |  | `8` | ≥ 2 | spectral clustering n_clusters. |
| `spectral_neighbors` | number |  | `10` | ≥ 2 | spectral clustering n_neighbors (the event itself counted). |
| `mclust_min_g` | number |  | `1` | ≥ 1 | mclust fewest components (G from). |
| `mclust_max_g` | number |  | `9` | ≥ 1 | mclust most components (G to). |
| `mclust_model` | `"all"` · `"EII"` · `"VII"` · `"EEI"` · `"VEI"` · `"EVI"` · `"VVI"` · `"EEE"` · `"VEE"` · `"EVE"` · `"VVE"` · `"EEV"` · `"VEV"` · `"EVV"` · `"VVV"` |  | `"VVI"` |  | mclust covariance model (modelNames): EII, VII spherical; EEI, VEI, EVI, VVI diagonal; EEE, VEE, EVE, VVE, EEV, VEV, EVV, VVV ellipsoidal; 'all' compares them by BIC. |
| `mclust_start` | `"VVV"` · `"EII"` |  | `"VVV"` |  | mclust initial hierarchy: 'VVV' is mclust's default (hcModelName VVV, hcUse SVD), 'EII' the spherical Ward start on the raw channels (hcModelName EII, hcUse VARS). |
| `xshift_k` | number |  | `30` | ≥ 3 | X-shift K (density neighbors). |
| `xshift_nsize` | number |  | `0` | ≥ 0 | X-shift neighbors searched for a denser parent; 0 is automatic. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `clusters` | any |  | per cluster: events, share of the clustered events, median per channel |
| `labels` | any |  | per event of the file, the 1-based cluster; 0 for unassigned or outside the population |
| `readouts` | any |  | the method's own readouts (tot.withinss, modularity, stability, …) |
| `unassigned` | number |  | events the method left unassigned (noise) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "cluster_flow_cytometry_events",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### cluster_flow_cytometry_flowsom

**Cluster flow cytometry FlowSOM**: _Which cell populations does FlowSOM find in this file, and how large is each?_

FlowSOM on an FCS file's population: a self-organizing map of the chosen channels (fluorescence on the display scale), its nodes joined by their minimum spanning tree, grouped into metaclusters by ConsensusClusterPlus, with per-node marker medians, shares of events and FlowSOM's TestOutliers report. The seed is an input and is returned.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Clusters are separable on the chosen channels after the display transform.

**Does not:**
- One file per call; the map is rebuilt each call (no FlowSOM model reuse across files).

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `seed` | number |  | `42` |  | R set.seed for the map and the metaclustering. |
| `xdim` | number |  | `10` | 2–30 | grid width. |
| `ydim` | number |  | `10` | 2–30 | grid height. |
| `rlen` | number |  | `10` | 1–100 | training passes over the data. |
| `n_clus` | number |  | `10` | ≥ 2 | metaclusters. |
| `channels` | string |  |  |  | channels to build the map on, comma-separated; empty for every fluorescence channel. |
| `standardize` | boolean |  | `false` |  | FlowSOM scale = TRUE: center and divide each channel by its SD first. |
| `outlier_mad` | number |  | `4` | ≥ 0.5 | TestOutliers madAllowed. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `metaclusters` | any |  | per metacluster: share of events |
| `nodes` | any |  | per node: metacluster, share of events, median per map channel |
| `mst` | any |  | the minimum spanning tree: node pairs and normalized weights |
| `outliers` | any |  | per node: events, outliers, distance threshold, maximum distance |
| `seed` | number |  | the seed the run consumed |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "cluster_flow_cytometry_flowsom",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### collect_ebi_job

**Collect EBI job**: _What did this EMBL-EBI job find, or is it still running?_

Read the result of a job that is already at EMBL-EBI, by its job id: a BLAST search, an InterProScan scan, or any alignment, HMMER, PSI-BLAST, Phobius, RADAR or Pratt run. EMBL-EBI keeps a result for some days, so a search submitted earlier, in another session or on its website is read rather than run again. Submits nothing, sends no sequence and needs no email. Turn `wait` off to ask only whether the job has finished.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.
- EMBL-EBI deletes a result after some days, and an expired id reads the same as a mistyped one.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `job_id` | string | **yes** |  |  | the EMBL-EBI job id. The tool that submitted it reports it as `jobId`, and the service is read from it. |
| `wait` | boolean |  | `true` |  | keep asking until the job finishes. Off asks once, and an unfinished job comes back with its status and no result. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `status` | string or null |  | what EMBL-EBI says about the job: FINISHED, RUNNING or QUEUED |
| `service` | string or null |  | the service that ran it, as EMBL-EBI names it |
| `query` | string |  | the sequence a BLAST search or an InterProScan scan was run with, as EMBL-EBI kept it |
| `matches` | any |  | the InterProScan matches with their residue spans |
| `jobId` | string or null |  | the job id that was read, which is what a methods section cites |
| `hits` | any |  | every hit, with its HSPs, accession, organism and the links the service sent |
| `hitCount` | number or null |  | how many subjects matched |
| `topHit` | any |  | the best hit by E-value: what a "what is this?" step reads |
| `topExpect` | number or null |  | the best hit's E-value; wire into a $when to branch on significance |
| `topIdentity` | number or null | % | percent identity of the best hit's best HSP |
| `topCoverage` | number or null |  | what fraction of the query the best hit covers, 0–1 |
| `sequences` | string or null |  | the hit subjects as FASTA, ready to wire straight into an alignment or a tree |
| `tabular` | string or null |  | the hits as BLAST's own outfmt 6 table, for download or a downstream parser |
| `provenance` | any |  | the binary, the command line EBI ran, the databases as built, and the search space the E-values are relative to |
| `alignment` | any |  | the aligned sequences (multiple-alignment services) |
| `rows` | any |  | the aligned rows as plain strings, ready to wire into build_tree or a scorer |
| `newick` | string |  | the service's own guide tree, ready for the Phylogenetics tool |
| `identity` | any |  | the percent-identity matrix the service computed |
| `pairwise` | any |  | the pairwise report (needle/water/matcher/stretcher) |
| `local` | any |  | LALIGN’s non-overlapping local alignments, each with its own score, E-value and spans |
| `profileHits` | any |  | the HMMER hits (phmmer, hmmscan) with their domains and inclusion thresholds |
| `topology` | any |  | the Phobius signal-peptide and transmembrane features, with their spans |
| `repeats` | any |  | RADAR’s internal repeat families, each copy with its residue span and its two scores |
| `patterns` | any |  | Pratt’s discovered patterns in PROSITE notation, each with where it matched in every sequence |
| `raw` | string |  | the native text the service returned, for download |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "collect_ebi_job",
  "arguments": {
    "job_id": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compare_antibodies

**Compare antibodies**: _How do these antibodies' heavy (or light) variable domains differ position by position, and how do their lengths, pI, charge, hydropathy, extinction and CDR charge compare?_

Several antibodies side by side: each record numbered by ANARCI, its heavy or its light variable domains aligned column by column by their numbering (a column is one scheme position, so nothing is re-aligned and an insertion is its own column), the CDR of every column under the chosen definition, how many columns agree, and the same properties read off each V domain: length, mass, isoelectric point, net charge, GRAVY, ε280 and the net charge of its CDRs. The alignment is abnumber's `Chain.align`, graded against it over every chain of ANARCI's PDB benchmark; the properties against Biopython ProtParam.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Columns are scheme positions: two chains share a column exactly when their numbering gives them the same position.
- Properties are of the numbered V domain, not the whole record, so constant regions do not enter the comparison.
- CDR charge sums the side-chain charges of the CDR residues at the pH (Bjellqvist pKs, as ProtParam), with no termini.

**Does not:**
- Heavy and light chains cannot share an alignment; kappa and lambda can, as both number on the light scale.
- A record with no domain of the chosen class is refused by name, as is a domain the scheme leaves un-numbered.
- Sequence-derived: no structure, so no surface patches or paratope.

**Not read from this result:** The answer is the numbered alignment and per-chain properties, which the outputs carry; the Antibody panel's Compare section shows them as a table and writes no reading over them.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `antibodies` | string[] |  |  |  | the antibody chains to compare: wire several upstream records here, or list library documents or protein sequences. |
| `include_subject` | boolean |  | `true` |  | also compare the open record. |
| `chain` | `"heavy"` · `"light"` |  | `"light"` |  | which variable domains to align: heavy, or light (kappa and lambda together). Values: heavy (Heavy), light (Light (kappa and lambda)). |
| `definition` | `"imgt"` · `"kabat"` · `"chothia"` · `"north"` |  | `"kabat"` |  | the CDR definition, numbered in its own scheme (North in Chothia's). Values: imgt (IMGT), kabat (Kabat), chothia (Chothia), north (North). |
| `pH` | number |  | `7.4` |  | the pH the net charge and the CDR charge are reported at. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `rows` | any |  | one gapped row per aligned chain, `{ name, aligned }`, the shape the alignment tools read |
| `positions` | any |  | the scheme position of each column (`82A`) |
| `regions` | any |  | the region of each column under the definition: FR1, CDR1 … FR4 |
| `chains` | any |  | per chain: name, record, chain type, and its V domain's length, molecularWeight (Da), isoelectricPoint, chargeAtPH, gravy, extinction (reduced and cystines) and cdrCharge |
| `mutations` | number |  | columns holding more than one residue (a gap counts as one) |
| `identical` | number |  | columns where every chain holds the same residue |
| `refused` | any |  | records that gave no chain of the class, each with its reason |
| `alignment` | string |  | the alignment as abnumber prints it: rows, identity lines, and the CDRs marked ^ (Vernier °, under Kabat) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compare_antibodies",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compare_interfaces

**Compare interfaces**: _Does this model complex put its chains together the way the native complex does, interface by interface, and how good is it by the CAPRI criteria?_

Score how closely a model complex reproduces the interfaces of a native (reference) complex, by DockQ v2: for every native chain pair in contact, the fraction of native residue contacts the model keeps (fnat), the fraction of its contacts that are not native (fnonnat), F1, the interface backbone RMSD (iRMSD), the ligand backbone RMSD after superposing the receptor (LRMSD), clashes, and DockQ in [0, 1] with its CAPRI-equivalent class (incorrect, acceptable, medium, high); identical chains are mapped by trying every assignment and keeping the best total. With small_molecule on, HETATM groups (ligands, cofactors) become chains of their own and each protein–ligand pair is scored by its symmetry-corrected ligand RMSD. Answers whether two complexes are bound the same way.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Model and native residues are paired by a global sequence alignment per chain pair; only identical aligned residues are compared, so the two must be the same proteins (or differ only where mismatches are allowed).
- Heavy atoms from ATOM records; hydrogens are dropped, HETATM records (ligands, waters, modified residues written as HETATM) are left out unless small_molecule is on; the highest-occupancy alternate location is used.
- With small_molecule on, a ligand pairs only with a ligand of the same residue name, and its pose is compared after superposing the backbone of the receptor residues within 10 Å of the native ligand; symmetric atoms may swap (every bond-graph isomorphism is tried).
- Interfaces are defined on the native: a native chain pair with no residue contact under 5 Å (4 Å for peptides) is not scored.
- Chains count as the same protein only when their aligned sequences have no more mismatches than allowed; among those, every mapping is tried and the highest summed DockQ kept.

**Does not:**
- Small-molecule mode reads ligand chains from PDBx/mmCIF (label_asym_id); in a PDB file a HETATM group shares its protein's chain id and takes that chain over, as in DockQ itself.
- A ligand interface's DockQ lies between 1/3 and 2/3 by construction (no contacts or interface RMSD exist for it), so it carries no CAPRI class: read its LRMSD.
- The receptor of each interface is the longer native chain; for two chains of equal length it is the second.
- DockQ reports quality of an interface, not of the chains' internal folds: compare chains with align_structures for that.
- Superposition is computed in double precision on the file's single-precision coordinates, so RMSDs agree with DockQ itself to about 1e-4 Å.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `model_structure` | string | **yes** |  |  | the model complex, as PDB or PDBx/mmCIF text. |
| `native_structure` | string | **yes** |  |  | the native (reference) complex, as PDB or PDBx/mmCIF text; its interfaces are the ones scored. |
| `model_label` | string |  |  |  | a name for the model in the result (a file name or accession). Advanced. |
| `native_label` | string |  |  |  | a name for the native in the result (a file name or accession). Advanced. |
| `mapping` | string |  |  |  | restrict the chain mapping as DockQ's --mapping MODELCHAINS:NATIVECHAINS: AB:BA fixes it, :ABC scores only native chains A, B and C, AB*:BA* fixes the first two and searches the rest. Advanced. |
| `capri_peptide` | boolean |  | `false` |  | CAPRI peptide criteria: contacts at 4 Å and the interface at 8 Å between CB atoms (for peptide-protein complexes). |
| `no_align` | boolean |  | `false` |  | pair model and native residues by residue number instead of by sequence alignment. Advanced. |
| `allowed_mismatches` | number |  | `0` | ≥ 0 | aligned positions two chains may differ at and still count as the same protein (mutants, constructs). Advanced. |
| `small_molecule` | boolean |  | `false` |  | score small-molecule ligands too: each HETATM group becomes a chain and each protein–ligand pair is scored by ligand RMSD (PDBx/mmCIF input). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `globalDockq` | number or null |  | DockQ averaged over the native interfaces under the best chain mapping |
| `totalDockq` | number or null |  | DockQ summed over the native interfaces: the score the mapping search maximises |
| `mapping` | any |  | native chain → model chain pairs of the best mapping |
| `interfaces` | any |  | per native interface: native and model chains, DockQ, class, fnat (kept/native contacts), fnonnat (non-native/model contacts), F1, iRMSD, LRMSD, clashes, receptor/ligand roles and each side's interface residues |
| `ligands` | any |  | per protein–ligand interface (small-molecule mode): native and model chains, ligand residue name, symmetry-corrected LRMSD, DockQ, the best atom matching, atoms compared, isomorphisms tried and the receptor residues superposed |
| `combinations` | number or null |  | how many chain mappings were scored |
| `nearIdentical` | any |  | chain pairs that differ at under ten aligned positions (candidates for allowed mismatches) |
| `explanation` | any |  | the derivation chain: conclusion, interpretation per interface, caveats earned by this run and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compare_interfaces",
  "arguments": {
    "model_structure": "<string>",
    "native_structure": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compare_strain_profiles

**Compare strain profiles**: _How many loci separate these strains, and which strain is each one closest to?_

Compare bacterial strains by their allelic profiles: the number of loci at which each pair differs, the minimum spanning tree between them (MSTreeV2, or the classic MSTree), and the clusters they form at each of a list of thresholds (the cluster address, single linkage). Reads a tab-separated table of strains by loci, as chewBBACA, PubMLST and EnteroBase write them, or call_cgmlst_alleles' own profiles_table. chewBBACA's non-allele classes are read as missing data and its new alleles by number. Validated against GrapeTree 3.0.0 and chewieSnake 5.0.1.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Every profile was called against the same scheme, so equal numbers mean the same allele.

**Does not:**
- A minimum spanning tree shows the closest links, not a dated ancestry, and equally short trees can exist.
- Clusters are given at every threshold asked for, and none is called an outbreak: how few differences mean one depends on the species and the scheme.
- Cluster numbers follow the order of the strains in this run and cannot be compared with another run's.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `profiles` | string |  |  |  | allelic profiles, tab-separated: a header naming the loci, then one row per strain. 0, N and - are missing. |
| `method` | `"MSTreeV2"` · `"MSTree"` |  | `"MSTreeV2"` |  | MSTreeV2 uses directional distances that tolerate missing loci; MSTree is the classic minimum spanning tree. |
| `tie_break` | `"eBurst"` · `"harmonic"` |  | `"eBurst"` |  | which strain is taken as the founder when distances tie: the one with most near neighbours (eBurst), or the most central (harmonic). Only applies when method is MSTree. |
| `missing` | `"pair_delete"` · `"complete_delete"` · `"as_allele"` · `"absolute_distance"` |  | `"pair_delete"` |  | what a missing locus does to a distance. Values: pair_delete (Skip per pair, scaled), complete_delete (Drop the locus), as_allele (Count as an allele), absolute_distance (Skip per pair, unscaled). |
| `thresholds` | string |  | `"1,5,10,20,50,100,200,1000"` |  | the numbers of differing loci at which strains are grouped by single linkage, separated by commas; together a strain's clusters are its cluster address. |
| `records` | object[] |  |  |  | profiles as records, one per strain: wire several `profile_record` outputs of call_cgmlst_alleles. They join the table when both are given. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `distances` | any |  | strains, the matrix of allelic distances, and the loci each pair shares |
| `edges` | any |  | the tree's branches: from, to, and the loci that differ |
| `distance_matrix` | object |  | the allelic distances as a labelled matrix, ready to draw |
| `distance_matrix.rows` | string[] |  |  |
| `distance_matrix.cols` | string[] |  |  |
| `distance_matrix.values` | ((number or null)[])[] |  |  |
| `distance_matrix.label` | string |  |  |
| `distance_matrix.title` | string |  |  |
| `addresses` | any |  | one row per strain: its cluster at each threshold (the cluster address) |
| `cluster_counts` | any |  | how many clusters each threshold gives |
| `newick` | string or null |  | the tree in Newick, branch lengths in loci |
| `groups` | any |  | strains with identical profiles, one list per node of the tree |
| `summary` | any |  | strains, distinct profiles, loci compared, the closest pair and the longest branch |
| `reading` | string |  | one line: strains, distinct profiles and the closest pair |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compare_strain_profiles",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compare_targets

**Compare targets**: _Of these genes, which is further along as a drug target, and on whose evidence?_

Several human genes side by side as drug targets, under one rubric: each target placed on the three readiness ladders (structure and pocket, chemical matter, clinical precedence), every band a criterion its own authority publishes, plus the evidence each section returned for each gene and where two authorities answered the same question differently. Groups the targets by the band each reached and never orders them, because no authority publishes a weight for trading one ladder against another. Says which band is a floor rather than a finding, because the authority that decides the bands above it did not answer.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- Each gene is a human gene HGNC names: its approved symbol, or a previous symbol or alias HGNC resolves to exactly one gene.
- A band means what the authority that published its criterion says it means; the comparison places targets on those bands and does not re-cut them.

**Does not:**
- No overall ranking, and there cannot be one: ordering targets by a single number would be the composite score the dossier refuses, under another name.
- Needs the network: one dossier per gene, so the comparison is as current as the authorities are. A gene asked twice within the hour is served from the same cache and asks nobody again.
- A ladder on which every target sits in the same band is reported as separating nothing, rather than as agreement.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `symbols` | string[] | **yes** |  |  | the genes to compare, as HGNC symbols (PCSK9), previous symbols or aliases. Two at least, six at most: each one is a full dossier of about twenty requests. |
| `figures` | boolean |  | `false` |  | draw the section grid, records per gene per section in one ramp. Off by default because every door that can draw sends the picture as well as its numbers, and the grid's numbers are already in `sections`. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string |  | the reading, written from this comparison: which ladders separate these targets and how, which bands are floors, and where authorities disagree. Generated from the run, so a set of targets that differ in nothing says so |
| `ladders` | any |  | per ladder, the targets grouped by the band each reached, highest first; each band nobody reached is left out; each target whose band is a floor named with the authority that was silent; and whether the ladder separates these targets at all |
| `sections` | any |  | per section, how many records each target returned, the sections the targets differ on most first. This is the evidence under the bands, and the grid figure is drawn from these same numbers |
| `targets` | any |  | each target as it was placed: HGNC id, how many of the ten sections carry evidence, the band it reached on each ladder with the record that put it there, its gnomAD loss-of-function constraint where gnomAD answered, every place its own authorities disagree, and the date it was retrieved |
| `sectionGrid` | object or null |  | records per gene per section, one unit across every cell. Drawn only when `figures` is on, and only for two or more targets |
| `sectionGrid.rows` | string[] |  |  |
| `sectionGrid.cols` | string[] |  |  |
| `sectionGrid.values` | ((number or null)[])[] |  |  |
| `sectionGrid.label` | string |  |  |
| `sectionGrid.title` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compare_targets",
  "arguments": {
    "symbols": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compile_target_dossier

**Compile target dossier**: _Is this gene worth pursuing as a drug target, and on whose evidence?_

A sourced brief on one human gene as a drug target: disease association (Open Targets, GWAS Catalog), loss-of-function tolerance (gnomAD LOEUF and pLI, ClinGen validity and dosage), expression (GTEx, Human Protein Atlas), structure (RCSB PDB entries and investigated ligands, AlphaFold pLDDT), binders and potency (ChEMBL pChEMBL, BindingDB, and PubChem's vendors for the most potent binder), drugs and FDA labels, interactions and pathways (STRING, Reactome), mouse models (Alliance of Genome Resources), papers deduplicated with retraction status, and every terminated, withdrawn or suspended trial of the target's drugs with ClinicalTrials.gov's stated reason. Each number is the authority's own, with its version; nothing is combined into a score. Says which sections are empty, what was asked and in which identifier, and which source did not answer.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- The gene is a human gene HGNC names: its approved symbol, or a previous symbol or alias HGNC resolves to exactly one gene.
- Each authority's published metric means what that authority says it means; the dossier reports it and does not re-cut it.

**Does not:**
- Needs the network: every section is a query to a public authority, so the brief is as current as they are and can differ between runs.
- No composite score: the headline counts the sections that carry evidence.
- Stopped trials are found through the drugs Open Targets lists for the target (its first 20); a reason is the registry's free text, never classified.
- PDB entries are matched by exact UniProt accession, and a ligand is counted only where RCSB annotates it as the molecule under investigation; purchasability is PubChem's Chemical Vendors list for the most potent ChEMBL binder, not ZINC; PheWeb and CELLxGENE cell types are not asked.
- Not a diagnosis: nothing here is about a patient.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `symbol` | string | **yes** |  |  | the gene, as its HGNC symbol (PCSK9), a previous symbol (C1orf112) or an alias. |
| `detail` | `"brief"` · `"full"` · `"artifact"` |  | `"brief"` |  | brief: each request is named by authority, query, identifier system and counts, which is enough to re-ask it; full: also the exact URLs each request read and the two figures, drawn by every door that can draw; artifact: the brief as written text with, per section, the authority that answered, its release, the retrieval date and its license, and any source whose terms withhold redistribution named with its readouts left out, which is what a document handed to someone else must carry. Brief keeps an assistant's answer under the size a client spills to a file. Values: brief (Brief · every request without its URL), full (Full · every request with its URL), artifact (Artifact · the written brief, with its terms per section). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `conclusion` | string |  | how many of the ten sections carry evidence |
| `nextEvidence` | any |  | what would change the assessment: each empty or one-record section, what was asked for it, each source that did not answer, and each that throttled the run, which leaves a section incomplete rather than empty |
| `brief` | string |  | the written brief with its attribution per section, when `detail` is artifact: what a document handed to someone else must carry. Empty in the other modes, which answer with the run rather than the document |
| `subject` | any |  | the gene as HGNC resolved it: symbol, HGNC id, Ensembl gene id, UniProt accession, and the term asked if it was not the approved symbol |
| `sections` | any |  | every section in the order it is asked: each request with its id system and count, each readout with its authority and version, each source not asked with why, and each request that was throttled, which leaves a section incomplete rather than empty. The per-section weight a reader wants (records, how many authorities answered of how many asked) is read off these rows and is not sent a second time |
| `retrievedAt` | string |  | the date every authority was asked |
| `readiness` | any |  | the three ladders (structure, chemical matter, clinical precedence): for each, every band with the published criterion that defines it and who published it, which band this target reached, and the record that put it there. A ladder nothing answered says which authority was asked and in which identifier, rather than reporting a band |
| `crossChecks` | any |  | where two authorities answered the same question differently in this run, or one scored the target and the other did not: each with both sides named. Computed from the run, so a target whose authorities agree gets an empty list rather than a reassuring sentence |
| `clinicalLadder` | object or null |  | how many of the drugs Open Targets lists against this target stopped at each clinical phase. Drawn in `full` only. Empty for a target it lists no drug for, never a chart of zeros |
| `clinicalLadder.x` | number[] |  |  |
| `clinicalLadder.series` | object[] |  |  |
| `clinicalLadder.series[].name` | string |  |  |
| `clinicalLadder.series[].y` | (number or null)[] |  |  |
| `clinicalLadder.xLabel` | string |  |  |
| `clinicalLadder.yLabel` | string |  |  |
| `clinicalLadder.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `clinicalLadder.title` | string |  |  |
| `clinicalLadder.rules` | object[] |  |  |
| `clinicalLadder.rules[].y` | number |  |  |
| `clinicalLadder.rules[].label` | string |  |  |
| `stoppedProgrammes` | object or null |  | every terminated, withdrawn or suspended registration on this target's drugs, by the phase the study was in and the registry's own status. Drawn in `full` only. The reason a study stopped is free text with no controlled vocabulary, so only whether the registry states one is counted |
| `stoppedProgrammes.x` | number[] |  |  |
| `stoppedProgrammes.series` | object[] |  |  |
| `stoppedProgrammes.series[].name` | string |  |  |
| `stoppedProgrammes.series[].y` | (number or null)[] |  |  |
| `stoppedProgrammes.xLabel` | string |  |  |
| `stoppedProgrammes.yLabel` | string |  |  |
| `stoppedProgrammes.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `stoppedProgrammes.title` | string |  |  |
| `stoppedProgrammes.rules` | object[] |  |  |
| `stoppedProgrammes.rules[].y` | number |  |  |
| `stoppedProgrammes.rules[].label` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compile_target_dossier",
  "arguments": {
    "symbol": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### correct_flow_cytometry_batches_cycombine

**Correct flow cytometry batches cyCombine**: _Where must each cell move so that the batches agree within every group of similar cells, without a control sample?_

cyCombine batch correction without controls: every value on asinh(x / cofactor) (counts rounded up first), each batch scaled on its own, a kohonen self-organizing map grouping the scaled cells, then parametric ComBat inside each map node on the unscaled values with batch as the only factor (optionally onto one reference batch), each result capped to the node's range and taken back by sinh. A sample sheet names each file's batch. Per node the cells per batch and what ComBat did there; per channel and batch the median before and after.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Every batch holds the same cell populations in similar proportions; a population found in one batch only is pulled toward the others.
- Within one map node a batch effect is a shift and a scaling of each channel, as ComBat models it.

**Does not:**
- The corrected files are written to the project from the panel only; this door returns the node summary and the medians.
- No covariates or anchors, no non-parametric ComBat and no other clustering than the kohonen map.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `samples` | string |  | `""` |  | the FCS files, by name or id, comma-separated; empty for every FCS file in the project (each must be named in the sample sheet). |
| `sample_sheet` | string | **yes** |  |  | a CSV in the project whose first column, headed sample, names each FCS file, with a batch column. |
| `batch_column` | string |  | `"batch"` |  | the sample sheet's column naming each file's batch. |
| `channels` | string |  | `""` |  | the channels to correct, comma-separated PnN; empty for every channel but scatter, time and event length. |
| `asinh_cofactor` | number |  | `5` | ≥ 0.01 | the asinh cofactor (5 for mass cytometry). |
| `derand` | boolean |  | `true` |  | round counts up (ceiling) before the transform. |
| `som_width` | number |  | `8` | 2–30 | SOM map width (xdim). |
| `som_height` | number |  | `8` | 2–30 | SOM map height (ydim). |
| `epochs` | number |  | `10` | 1–100 | kohonen rlen: passes over the data. |
| `kohonen_seed` | number |  | `473` | ≥ 0 | R's set.seed before the map. |
| `ref_batch` | string |  | `""` |  | ComBat ref.batch: a batch left as it is, the others moved onto it; empty for none. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `nodes` | any |  | per map node, the cells per batch and whether ComBat corrected it (location and scale, location only, or left as it is) |
| `medians` | any |  | per channel and batch, the median before and after (asinh scale) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "correct_flow_cytometry_batches_cycombine",
  "arguments": {
    "sample_sheet": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### enzyme_cut_counts

**Enzyme cut counts**: _How many times does each enzyme cut this molecule?_

Per-enzyme cut counts on the open plasmid (the EcoRI² superscript-badge numbers).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Recognition sites are REBASE's, as the bundled table holds them.

**Does not:**
- Counts sites; it does not say whether a cut is blocked or stars.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `enzymes` | string[] | **yes** |  |  | enzyme names to scope the scan to: resolved against the bundled cut catalog (REBASE spellings; smaller than the REBASE dossier the editor shows). Left unset, the run uses your active enzyme collection. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `counts` | any |  | enzyme → cut-count map; an enzyme with no sites is present with 0, never omitted |
| `total` | number |  | total cuts across every enzyme asked about |
| `cutters` | number |  | how many of the enzymes cut at least once |
| `single` | number |  | how many cut EXACTLY once: the enzymes that linearise this molecule |
| `zero_cutters` | number |  | how many were scanned for and have no site here |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "enzyme_cut_counts",
  "arguments": {
    "enzymes": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_cytof_spillover

**Estimate cytof spillover**: _How much does each metal channel of this mass cytometry panel spill into the others?_

CATALYST bead-based spillover for mass cytometry from a single-stained bead FCS file in the project: the beads debarcoded to their stained mass (one population per mass, each separation cutoff estimated from its yield curve), then each stained channel's spill into the channels it can physically reach (one mass up or down, its oxide at +16, its element's other isotopes from NIST) as the median per-bead ratio of background-corrected receiver to spiller (or the classic ratio of trimmed means); spills below 1e-5 set to 0. Optionally fitted to an open file's metal channels.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Each bead population carries one metal, so every other signal on it is spill (plus background).
- The bead panel covers the masses of the file to compensate; a channel with no beads keeps its identity row.

**Does not:**
- Compensating a file is done from the panel (flowCore inverse or NNLS); this door returns the matrix.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `beads` | string | **yes** |  |  | the single-stained bead FCS file in the project, by name or id. |
| `masses` | string | **yes** |  |  | the stained masses, one bead population each, as ranges: 139, 141-156, 158-176. |
| `spill_estimator` | `"default"` · `"classic"` |  | `"default"` |  | computeSpillmat's estimator: per-bead ratios (default) or trimmed means (classic). Values: default (per bead), classic (classic). |
| `interactions` | `"default"` · `"all"` |  | `"default"` |  | the channel pairs estimated: the physically possible ones, or every pair. Values: default (physical), all (every pair). |
| `document` | string |  | `""` |  | an FCS file to fit the matrix to (its metal channels); empty for none. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `spillover` | any |  | the matrix: stained channels (rows) into every metal channel (columns), row-major |
| `populations` | any |  | per stained mass, its channel and the beads assigned to it |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_cytof_spillover",
  "arguments": {
    "beads": "<string>",
    "masses": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_detection_limits

**Estimate detection limits**: _How few copies does this qPCR assay detect reliably, and how few can it still count?_

The limit of detection and limit of quantification of a qPCR assay, from many replicates of standards of known copy number. Detection is a binomial fit of detected against not detected over log copies (probit, logit, complementary log-log or the single-hit Poisson model, the best of them by AIC unless one is named, or the USGS calculator's own least-squares curve), read at 95% by default with its confidence interval and with the limit for 2, 3, 4, 5 or 8 pooled replicates. Quantification is the copies above which the spread of Cq stays under a CV, 35% by default. Several assays in one table are answered one by one.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The copy number given for each standard is right; the limits are only as good as the dilution series.
- Replicates of one standard are independent reactions, prepared as the samples will be.

**Does not:**
- Says what the assay does on these standards, not in a sample that carries inhibitors or loses template in extraction.
- A limit cannot be estimated when every standard was detected every time; the run then says to test lower ones.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `standards` | string | **yes** |  |  | one row per reaction, with a header: a copy-number column (`Copies`, `SQ` or `Starting quantity`), a `Cq` column, and optionally `Target`. A Cq that is empty or `NA` is a reaction that did not amplify; a copy number that is 0 or empty is a blank. |
| `lod_model` | `"auto"` · `"probit"` · `"logit"` · `"cloglog"` · `"singleHit"` · `"usgs"` |  | `"auto"` |  | the detection curve. `auto` takes the likelihood model with the lowest AIC. `usgs` is the USGS calculator's least-squares curve, for comparison with published environmental-DNA limits; it carries no interval and can shift when a fully detected standard is left out. Values: auto (Best fit (lowest AIC)), probit (Probit), logit (Logit), cloglog (Complementary log-log), singleHit (Single hit (Poisson)), usgs (USGS calculator (least squares)). |
| `detection` | number |  | `0.95` | 0.51–0.999 | the probability of detection the limit is read at. |
| `cv_threshold` | number |  | `0.35` | 0.01–2 | the coefficient of variation a quantity may have and still count as quantified, as a fraction. |
| `loq_model` | `"best"` · `"decay"` · `"linear"` · `"p2"` · `"p3"` · `"p4"` · `"p5"` · `"p6"` |  | `"best"` |  | the curve fitted to CV against log copies. `best` takes the lowest residual error. Values: best (Best fit (lowest residual error)), decay (Exponential decay), linear (Straight line), p2 (Polynomial, order 2), p3 (Polynomial, order 3), p4 (Polynomial, order 4), p5 (Polynomial, order 5), p6 (Polynomial, order 6). Advanced. |
| `cv_efficiency` | `"doubling"` · `"measured"` |  | `"doubling"` |  | the amplification factor that turns a Cq spread into a CV: doubling, as published, or the one this plate's standard curve measured. Values: doubling (Perfect doubling (as published)), measured (This standard curve's efficiency). Advanced. |
| `conf_level` | number |  | `0.95` | 0.5–0.9999 | confidence level for the interval of the limit of detection. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `limits` | any |  | one entry per assay: the limit of detection with its interval and model, the limit of quantification with its model, the standard curve, every standard's detection rate and CV, and the notes this plate earned |
| `lod` | number |  | the first assay's limit of detection, in copies per reaction; 0 when none could be estimated |
| `loq` | number |  | the first assay's limit of quantification, in copies per reaction; 0 when none could be estimated |
| `csv` | string |  | one line per assay with both limits, for a report |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_detection_limits",
  "arguments": {
    "standards": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_dn_ds

**Estimate dN dS**: _How fast have these coding sequences changed at amino-acid-altering sites relative to silent ones, pair by pair?_

Estimate the non-synonymous (dN) and synonymous (dS) substitution rates and their ratio ω = dN/dS between aligned protein-coding sequences, for one pair or every pair of a codon alignment. Six estimators: Nei–Gojobori 1986, Li–Wu–Luo 1985 and its modification, Li 1993/Pamilo–Bianchi 1993, Yang–Nielsen 2000, and Goldman–Yang 1994 maximum likelihood. Each pair reports its sites, differences, κ, distance, standard errors or log-likelihood where the method has them, and says why a value is undefined.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The sequences are in frame, aligned codon to codon, and homologous along their length.
- A codon with a gap, an ambiguous base or a terminal stop is left out of that pair only (pairwise deletion).
- All six estimators assume one ω for the whole gene and both lineages.

**Does not:**
- Pairwise ω is a description, not a test of selection: no site, branch or branch-site model, and no likelihood-ratio test.
- An internal stop codon is refused rather than skipped.
- GY94 fits a likelihood per pair (about 0.1 s a pair on a 130-codon gene), so a large matrix by GY94 takes minutes.

**Validated:** against the reference implementation by 4 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequences` | string[] |  |  |  | the aligned coding sequences, gaps kept as '-': a library file of aligned records named as a whole, wired alignment rows ({ name, sequence } or { name, aligned }), or gapped sequence strings. |
| `alignment_fasta` | string |  |  |  | an aligned coding-sequence FASTA, when there is no upstream alignment to wire; every record the same length, a multiple of 3. |
| `method` | `"NG86"` · `"LWL85"` · `"LWL85m"` · `"LPB93"` · `"YN00"` · `"GY94"` |  | `"YN00"` |  | the estimator. Values: NG86 (Nei–Gojobori 1986), LWL85 (Li–Wu–Luo 1985), LWL85m (Li–Wu–Luo 1985, modified), LPB93 (Li 1993 / Pamilo–Bianchi 1993), YN00 (Yang–Nielsen 2000), GY94 (Goldman–Yang 1994 (ML)). |
| `genetic_code_id` | number |  | `1` | 1–33 | NCBI `transl_table` id the codons are read with. |
| `k` | number |  | `1` | 0.1–20 | NG86 only: how much more often a transition occurs than a transversion when counting sites; 1 is Nei and Gojobori's original equal weighting. Only applies when method is NG86. |
| `weighting` | boolean |  | `false` |  | YN00 only: weight the paths between codons differing at two or three positions by the codon model's transition probabilities, and iterate (yn00 `weighting = 1`); off weights them equally. Only applies when method is YN00. |
| `codon_frequencies` | `"F3x4"` · `"F1x4"` · `"F61"` · `"equal"` |  | `"F3x4"` |  | GY94 only: the codon equilibrium frequencies the model assumes, as codeml's CodonFreq: from base frequencies at each codon position (F3x4), pooled base frequencies (F1x4), each sense codon's own frequency (F61), or all equal. Values: F3x4 (F3x4 (per codon position)), F1x4 (F1x4 (pooled bases)), F61 (F61 (per codon)), equal (Equal). Only applies when method is GY94. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `pairs` | any |  | every pair i < j in row order: names, dN, dS, ω, S, N, the differences, κ, t, standard errors and lnL where the method has them, codons compared and set aside, and why any value is undefined |
| `omega` | number or null |  | ω of the first pair (the only one for two sequences); null when undefined |
| `dN` | number or null |  | dN of the first pair |
| `dS` | number or null |  | dS of the first pair |
| `omegaMap` | object or null |  | ω between every pair as a heatmap; blank where undefined |
| `omegaMap.rows` | string[] |  |  |
| `omegaMap.cols` | string[] |  |  |
| `omegaMap.values` | ((number or null)[])[] |  |  |
| `omegaMap.label` | string |  |  |
| `omegaMap.title` | string |  |  |
| `dnMap` | object or null |  | dN between every pair as a heatmap |
| `dnMap.rows` | string[] |  |  |
| `dnMap.cols` | string[] |  |  |
| `dnMap.values` | ((number or null)[])[] |  |  |
| `dnMap.label` | string |  |  |
| `dnMap.title` | string |  |  |
| `dsMap` | object or null |  | dS between every pair as a heatmap |
| `dsMap.rows` | string[] |  |  |
| `dsMap.cols` | string[] |  |  |
| `dsMap.values` | ((number or null)[])[] |  |  |
| `dsMap.label` | string |  |  |
| `dsMap.title` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_dn_ds",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_flow_cytometry_scale

**Estimate flow cytometry scale**: _Which transform parameters does this data itself support?_

Choose the transform from the data. flowVS: the asinh(x / c) cofactor of one channel that makes its density peaks' variances most alike across project FCS files (Bartlett's statistic, Brent search over e^-1..e^10). flowTrans: the arcsinh, Box-Cox, linlog or biexponential parameters that make two or more channels of one file most jointly normal (profile likelihood, L-BFGS-B).

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- flowVS: the files hold the same populations, so their peaks should share a variance.
- flowTrans: the chosen channels are jointly normal after the right transform.

**Does not:**
- flowVS chooses one cofactor per channel; flowTrans one parameter set for all its channels.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `estimator` | `"flowvs"` · `"flowtrans"` |  | `"flowvs"` |  | flowvs or flowtrans. |
| `channel` | string |  | `""` |  | flowvs: the channel. |
| `channels` | string |  | `""` |  | flowtrans: two or more channels, comma-separated. |
| `model` | `"arcsinh"` · `"boxcox"` · `"linlog"` · `"biexp"` |  | `"arcsinh"` |  | flowtrans: the transform. |
| `population` | string |  | `""` |  | a population, gated in every file; empty for all. |
| `sample_files` | string |  | `""` |  | flowvs: project FCS files, comma-separated; empty for all. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `cofactor` | number or null |  | flowVS's chosen cofactor, or null |
| `flowvs` | any |  | the search (window optima, local cofactors) and each file’s peaks at the cofactor; null for flowTrans |
| `flowtrans` | any |  | the fitted parameters, objective, convergence and the transform they define; null for flowVS |
| `scale_params` | any |  | the fit as analyze_flow_cytometry's `scale` and its parameters (flowVS: arcsinh and the cofactor), to display the data on it |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_flow_cytometry_scale",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_pool_pin_pis

**Estimate pool pin pis**: _Is each gene's within-sample diversity skewed toward amino-acid changes (πN/πS > 1) or away from them (purifying selection)?_

πN and πS within one pooled sample (a virus population in a host, a pooled-sequencing run): from the allele depths of a VCF called against the open record, the nucleotide diversity at non-synonymous and synonymous sites of every CDS, per codon and per gene, their ratio, and the mean differences from the reference. SNPGenie's method.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The VCF was called against the open record, one pooled sample per column, with AD (the reads of the reference and each allele) in the sample's FORMAT field.
- A codon's variants and their frequencies come from per-position base frequencies, as if the three positions were unlinked.
- CDS features of the open record on the + strand define the genes, segments joined in order.

**Does not:**
- Single-ALT SNVs only: indels are skipped (as SNPGenie skips them); multi-allelic records and multi-nucleotide variants are counted and left out.
- CDS features on the − strand are not analysed.
- Gene diversity (SNPGenie's gdiv columns) and sliding windows are not computed.
- Validated on the standard genetic code; other codes use the same rules on their own table.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `vcf` | string | **yes** |  |  | the pool's variants as VCF text, called against the open record, with AD per allele in the sample column. |
| `sample` | string |  |  |  | which sample column to read; empty: the first. |
| `genetic_code_id` | number |  | `1` | 1–33 | NCBI `transl_table` id the codons are read with. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `genes` | any |  | every CDS: πN, πS, πN/πS, N and S differences and sites, mean differences from the reference per site, variant sites |
| `codons` | any |  | every codon with diversity or a difference from the reference: gene, genome position of its first base, reference codon, N and S differences and sites |
| `piNpiS` | object or null |  | πN and πS of each gene, x = the gene's place in the genes table (1 = first) |
| `piNpiS.x` | number[] |  |  |
| `piNpiS.series` | object[] |  |  |
| `piNpiS.series[].name` | string |  |  |
| `piNpiS.series[].y` | (number or null)[] |  |  |
| `piNpiS.xLabel` | string |  |  |
| `piNpiS.yLabel` | string |  |  |
| `piNpiS.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `piNpiS.title` | string |  |  |
| `piNpiS.rules` | object[] |  |  |
| `piNpiS.rules[].y` | number |  |  |
| `piNpiS.rules[].label` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_pool_pin_pis",
  "arguments": {
    "vcf": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_spectra_from_controls

**Estimate spectra from controls**: _What spectral signatures do these single-stain controls imply?_

flowSpecs specMatCalc on spectral single-stain control tubes in the project: per tube, MAD gates on scatter and the brightest detector, the median of every detector; each group's dimmest tube subtracted, autofluorescence added, each signature scaled to its maximum. Returns the spectral matrix analyze_flow_cytometry's spectral_matrix unmixes by.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Each stained tube carries one fluorochrome; tubes acquired alike (beads, cells) share a name prefix, and the dimmest of each group is its negative.
- The autofluorescence tube is unstained cells, used as it is.

**Does not:**
- Fluorochrome names come from the tube names (the prefix and .fcs removed), as flowSpecs names them.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `tubes` | string | **yes** |  |  | the control FCS files in the project, by name or id, comma-separated, the unstained and autofluorescence tubes included. |
| `groups` | string | **yes** |  |  | the tube-name prefixes that group tubes acquired alike, comma-separated (Beads_, Dead_). |
| `autofluorescence` | string | **yes** |  |  | which of the tubes is the unstained one whose spectrum is the autofluorescence, by name or id. |
| `excluded` | string |  | `"Time\|SC\|Sort\|ate\|omp\|LightLoss\|Row\|Column"` |  | regular expression for the channels that are not detectors. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `matrix` | object or null |  | the spectral matrix, rows the fluorochromes, columns the detectors |
| `matrix.rows` | string[] |  |  |
| `matrix.cols` | string[] |  |  |
| `matrix.values` | ((number or null)[])[] |  |  |
| `matrix.label` | string |  |  |
| `matrix.title` | string |  |  |
| `tubes` | any |  | what each tube's gates kept, its brightest detector and its role |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_spectra_from_controls",
  "arguments": {
    "tubes": "<string>",
    "groups": "<string>",
    "autofluorescence": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### estimate_spillover_from_controls

**Estimate spillover from controls**: _What spillover matrix do these compensation controls imply?_

flowStats spillover() on single-stained control tubes and an unstained tube from the project: per tube the median (or mean, or density mode) of every detector, the unstained baseline subtracted, each stained tube matched to its channel (by name distance or tube order), each row divided by its own detector. Returns the matrix, the tube → channel matching, flowStats' warnings, and the spillover spreading matrix (SSM) of the tubes compensated by it.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Each stained tube carries one fluorochrome and is brightest in its own detector.

**Does not:**
- norm2Filter scatter gating (useNormFilt) is not implemented.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `tubes` | string | **yes** |  |  | the control FCS files in the project, by name or id, comma-separated, the unstained one included. |
| `unstained` | string | **yes** |  |  | which of the tubes is unstained, by name or id. |
| `statistic` | `"median"` · `"mean"` · `"mode"` |  | `"median"` |  | the per-tube statistic. Values: median (median), mean (mean), mode (density mode). |
| `stain_match` | `"intensity"` · `"ordered"` |  | `"intensity"` |  | how tubes are matched to channels. Values: intensity (by name), ordered (in tube order). |
| `fsc` | string |  | `"FSC-A"` |  | forward scatter channel, left out of the matrix. |
| `ssc` | string |  | `"SSC-A"` |  | side scatter channel, left out of the matrix. |
| `pattern` | string |  | `""` |  | regular expression the detectors must match; empty for all. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `matrix` | object or null |  | the spillover matrix, rows the stained channels, columns the detectors |
| `matrix.rows` | string[] |  |  |
| `matrix.cols` | string[] |  |  |
| `matrix.values` | ((number or null)[])[] |  |  |
| `matrix.label` | string |  |  |
| `matrix.title` | string |  |  |
| `matching` | any |  | tube → channel |
| `warnings` | any |  | flowStats' warnings |
| `spread` | object or null |  | the spillover spreading matrix (Nguyen 2013, as CytoExploreR computes it) of the tubes compensated by this matrix: rows the stained channels, columns the detectors, NA on each stain’s own channel |
| `spread.rows` | string[] |  |  |
| `spread.cols` | string[] |  |  |
| `spread.values` | ((number or null)[])[] |  |  |
| `spread.label` | string |  |  |
| `spread.title` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "estimate_spillover_from_controls",
  "arguments": {
    "tubes": "<string>",
    "unstained": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### filter_items

**Filter items**: _Which rows of this table meet the condition, and how many were dropped?_

Keep only the rows of a table-shaped output that meet a condition: the bands above a size, the guides over a score, the assays under a penalty. Emits the kept rows plus how many were dropped, so a downstream gate can act on the count.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Filters rows as given; it does not re-rank or recompute them.

**No scientific claim:** Selects rows by a condition; it computes no new quantity.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `items` | string[] | **yes** |  |  | the rows to filter · wire a json/list output (bands, guides, assays, amplicons). |
| `field` | string |  |  |  | which field of each row to test (e.g. `size`, `score`, `length`). Leave empty to test the row itself when it is a plain number. |
| `operator` | `"=="` · `"!="` · `">"` · `">="` · `"<"` · `"<="` · `"between"` · `"in"` · `"not_in"` · `"contains"` · `"is_true"` · `"not_empty"` |  | `">="` |  | how to compare. Values: == (equals), != (does not equal), > (greater than), >= (at least), < (less than), <= (at most), between (between (inclusive)), in (is one of), not_in (is none of), contains (contains text), is_true (is true), not_empty (is not empty). |
| `value` | number |  |  |  | the value to compare against. Only applies when operator is == or != or > or >= or < or <=. |
| `text` | string |  |  |  | the text a field must contain. Only applies when operator is contains. |
| `min` | number |  |  |  | lower bound, inclusive. Only applies when operator is between. |
| `max` | number |  |  |  | upper bound, inclusive. Only applies when operator is between. |
| `set` | string[] |  |  |  | the values the field must be one of (or none of). Only applies when operator is in or not_in. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `items` | any |  | the rows that met the condition |
| `count` | number |  | how many rows were kept: wire this into check_value to gate on it |
| `dropped` | number |  | how many rows were removed |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "filter_items",
  "arguments": {
    "items": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_common_substructure

**Find common substructure**: _What is the largest substructure all of these molecules share?_

The maximum common substructure of a set of small molecules (RDKit FindMCS): the largest core every structure shares, as SMARTS, with its atom and bond count. This is the core decompose_r_groups takes (find it here rather than guessing one) and the answer to 'is this actually a series'. Structures RDKit cannot read are reported, never dropped silently.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- RDKit's FindMCS defaults unless the two ring options are set.

**Does not:**
- One core for the whole set: a library of two unrelated series has a small MCS, which is the finding, not a failure.
- A timeout returns the best core found so far, flagged as a lower bound rather than the maximum.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `molecules` | string[] | **yes** |  |  | the structures: one SMILES or molfile per entry. |
| `complete_rings_only` | boolean |  | `false` |  | a ring is in the core whole or not at all: the core a chemist would draw. Off, RDKit may return a partial ring, which is a valid substructure and a strange thing to call a scaffold. |
| `ring_matches_ring_only` | boolean |  | `false` |  | a ring atom only matches another ring atom, so a chain carbon never maps onto a ring one. |
| `timeout` | number |  | `60` | ≥ 1 | seconds before RDKit stops searching. The MCS problem is NP-hard, so a large diverse set can run long; a run that stops early reports its core as a lower bound. In s. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string |  | the common core in words, generated from this run |
| `smarts` | string |  | the common core as SMARTS: wire it into decompose_r_groups as `core` |
| `numAtoms` | number |  | atoms in the core |
| `numBonds` | number |  | bonds in the core |
| `canceled` | boolean |  | the search hit the timeout, so this core is a LOWER BOUND and a longer run may find a larger one |
| `unread` | any |  | input indices RDKit could not read |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_common_substructure",
  "arguments": {
    "molecules": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_genes

**Find genes**: _Where are the protein-coding, tRNA, tmRNA and other non-coding RNA genes on this unannotated prokaryotic sequence?_

Find the genes on a raw prokaryotic contig or genome: protein-coding genes by Prodigal (start codon, RBS motif, partial ends, confidence and score), trained on the sequence itself or, for a short contig, scored with the best of Prodigal's 50 pre-trained metagenomic models, or of prodigal-gv's 62, which add giant-virus and phage models under the standard code and under table 15 (TAG read as Gln) so that the winning model names the record's genetic code; and tRNA and tmRNA genes by ARAGORN (amino acid, anticodon, intron, tmRNA tag peptide), with a metazoan mitochondrial tRNA model for animal mtDNA, or the tRNAs by tRNAscan-SE's bacterial, archaeal, mitochondrial or other-organellar covariance models (bit score, HMM and secondary-structure scores, isotype-specific model, possible pseudogenes and truncations, archaeal non-canonical introns). Optionally, rRNA and other non-coding RNA genes by every Rfam family (Rfam's genome-annotation protocol through Infernal cmscan), on up to 100,000 bases. Returns every call with its coordinates, Prodigal's GFF and protein FASTA, and ARAGORN's and tRNAscan-SE's reports.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The sequence is bacterial or archaeal (or a phage or plasmid of one): Prodigal models prokaryotic genes, without introns.
- In single-genome mode, every record comes from the same genome, so one model trained on all of them fits each.
- The translation table is the organism's; a wrong table moves stops and starts. A code read off the record is honoured only through a published table that agrees with it, because an inferred code cannot read stops or starts.

**Does not:**
- No eukaryotic gene structure: spliced genes are called as fragments or missed.
- rRNA and other non-coding RNA genes only by the optional Rfam search, which takes at most 100,000 bases (about 15 seconds per kb) and reads every record as linear.
- tRNAscan-SE runs its bacterial (-B), archaeal (-A), mammalian or vertebrate mitochondrial (-M) and other-organellar (-O) searches and reads every record as linear; its eukaryotic and general (-G) searches are not run. Its bacterial, archaeal and other-organellar searches name anticodons under the standard code, its mitochondrial ones under the vertebrate mitochondrial code.
- ARAGORN's mitochondrial tRNA model is metazoan (-mt, -mtmam) and tRNAscan-SE's isotype-specific ones are vertebrate; for plant or fungal mitochondria and plastids only tRNAscan-SE's other-organellar search (-O) applies, which scores no isotype and searches no pseudogenes.
- Metagenomic mode picks one model per record; a chimeric contig gets the model of its larger part.
- Metagenomic mode can only name a genetic code some pre-trained model uses: tables 11 and 4 among Prodigal's 50, and 11, 4 and 15 among prodigal-gv's 62. A record under any other code is called under the nearest of those, and a phage that switches code along its genome gets one code.

**Validated:** against the reference implementation by 8 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence_fasta` | string |  |  |  | FASTA of the contigs or genome to search, one or more records from the same organism. Without it the open record is searched. |
| `mode` | `"auto"` · `"single"` · `"meta"` |  | `"auto"` |  | how Prodigal models the genes: train on these records (single-genome, needs 20,000 bp and does best from 100,000), score with its 50 pre-trained models (metagenomic, any length), or pick by length. Values: auto (Auto, by length), single (Single genome (train)), meta (Metagenomic (pre-trained)). |
| `meta_models` | `"prodigal"` · `"prodigal-gv"` |  | `"prodigal"` |  | which pre-trained models compete in metagenomic mode: Prodigal's 50 (bacteria and archaea, tables 11 and 4), or prodigal-gv's 62, which add giant viruses and gut phages, three of them reading TAG as Gln (table 15). The winning model's table is the record's genetic code, reported with how far the best model under the next table fell behind. Values: prodigal (Prodigal (50)), prodigal-gv (prodigal-gv (62, viruses and table 15)). Only applies when mode is auto or meta. |
| `translation_table` | `1` · `2` · `3` · `4` · `5` · `6` · `9` · `10` · `11` · `12` · `13` · `14` · `15` · `16` · `21` · `22` · `23` · `24` · `25` |  | `11` |  | NCBI translation table for single-genome mode (Prodigal -g); metagenomic models carry their own. Values: 1 (1 · Standard), 2 (2 · Vertebrate Mitochondrial), 3 (3 · Yeast Mitochondrial), 4 (4 · Mold Mitochondrial, Protozoan Mitochondrial, Coelenterate Mitochondrial, Mycoplasma, Spiroplasma), 5 (5 · Invertebrate Mitochondrial), 6 (6 · Ciliate Nuclear, Dasycladacean Nuclear, Hexamita Nuclear), 9 (9 · Echinoderm Mitochondrial, Flatworm Mitochondrial), 10 (10 · Euplotid Nuclear), 11 (11 · Bacterial, Archaeal and Plant Plastid), 12 (12 · Alternative Yeast Nuclear), 13 (13 · Ascidian Mitochondrial), 14 (14 · Alternative Flatworm Mitochondrial), 15 (15 · Blepharisma Macronuclear), 16 (16 · Chlorophycean Mitochondrial), 21 (21 · Trematode Mitochondrial), 22 (22 · Scenedesmus obliquus Mitochondrial), 23 (23 · Thraustochytrium Mitochondrial), 24 (24 · Rhabdopleuridae Mitochondrial), 25 (25 · Candidate Division SR1 and Gracilibacteria). Only applies when mode is auto or single. |
| `use_record_code` | boolean |  | `true` |  | when the record carries a genetic code read off its own sequence (Genetic code, Use this code) or one is given as record_code, call genes under the Prodigal table that agrees with every codon it called, in place of the translation table; single-genome mode only. Only applies when mode is auto or single. |
| `record_code` | object |  |  |  | a genetic code read off the record: infer_genetic_code's recordCode output. Without it the open record's own inferred code is used, if it has one. Only applies when mode is auto or single. Advanced. |
| `closed_ends` | boolean |  | `false` |  | no gene may run off a record end (Prodigal -c): for complete, closed sequences. |
| `mask_n` | boolean |  | `false` |  | no gene may cross a run of 50 or more N (Prodigal -m): for scaffolds with gaps. |
| `force_non_sd` | boolean |  | `false` |  | train start sites on the free upstream motif even if the genome uses Shine–Dalgarno (Prodigal -n). Only applies when mode is auto or single. Advanced. |
| `rna_genes` | `"both"` · `"trna"` · `"tmrna"` · `"none"` |  | `"both"` |  | which RNA genes ARAGORN searches for. Values: both (tRNA and tmRNA), trna (tRNA only), tmrna (tmRNA only), none (None). |
| `topology` | `"auto"` · `"circular"` · `"linear"` |  | `"auto"` |  | whether ARAGORN may call a gene across the origin: the open record's own topology, or as given (a FASTA has none, and is read as circular, ARAGORN's default). Values: auto (The record's own), circular (Circular), linear (Linear). Only applies when rna_genes is both or trna or tmrna. |
| `trna_introns` | boolean |  | `false` |  | allow anticodon-loop introns up to 3,000 bases (ARAGORN -i), as in archaeal tRNAs; about ten times slower. Only applies when rna_genes is both or trna. |
| `pseudogenes` | boolean |  | `false` |  | report calls down to 95% of the default thresholds (ARAGORN -ps): possible pseudogenes, marked as such. Only applies when rna_genes is both or trna or tmrna. Advanced. |
| `trna_model` | `"cytosolic"` · `"metazoan-mt"` · `"mammal-mt"` |  | `"cytosolic"` |  | ARAGORN's tRNA model: cytosolic (bacteria, archaea, plastids), or metazoan mitochondrial (-mt), which also finds tRNAs missing the D- or T-arm, with its mammalian variant (-mtmam). A mitochondrial model names anticodons under the translation table when NCBI calls it mitochondrial, otherwise under ARAGORN's own default for that model. Values: cytosolic (Cytosolic), metazoan-mt (Metazoan mitochondrial), mammal-mt (Mammalian mitochondrial). Only applies when rna_genes is both or trna. |
| `trna_caller` | `"aragorn"` · `"trnascan"` |  | `"aragorn"` |  | who calls the tRNAs: ARAGORN's heuristic (fast; score is percent of its threshold), or tRNAscan-SE 2.0.13's covariance models (slower; score is bits, with isotype-specific models, pseudogene and truncation flags). ARAGORN still calls the tmRNAs. Values: aragorn (ARAGORN), trnascan (tRNAscan-SE). Only applies when rna_genes is both or trna. |
| `trnascan_domain` | `"bacteria"` · `"archaea"` · `"mammal-mt"` · `"vertebrate-mt"` · `"organelle"` |  | `"bacteria"` |  | tRNAscan-SE's bacterial (-B) or archaeal (-A) models (the archaeal search also finds non-canonical introns), its mammalian (-M mammal) or vertebrate (-M vert) mitochondrial isotype-specific models, which read anticodons under the vertebrate mitochondrial code and flag tRNAs whose anticodon and model disagree, or its other-organellar search (-O), one general model over the whole record for mitochondria and plastids of any lineage, anticodons under the standard code. ARAGORN's tRNA model must stay cytosolic. Values: bacteria (Bacterial), archaea (Archaeal), mammal-mt (Mammalian mitochondrial), vertebrate-mt (Vertebrate mitochondrial), organelle (Other organellar). Only applies when trna_caller is trnascan. |
| `rfam_ncrna` | boolean |  | `false` |  | also search every Rfam family (rRNAs, RNase P, SRP RNA, riboswitches, small RNAs) by Rfam's genome-annotation protocol: Infernal cmscan with each family's gathering threshold, keeping the best of overlapping hits. Slow (about 15 seconds per kb), so it takes at most 100,000 bases; reads every record as linear. |
| `relaxed_tmrna` | boolean |  | `false` |  | relaxed tmRNA resume-sequence search (ARAGORN -r). Only applies when rna_genes is both or tmrna. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `cds` | any |  | one row per protein-coding gene: record, 1-based start and end, strand, partial ends, start codon, RBS motif and spacer, GC, confidence, scores, protein |
| `rna` | any |  | one row per tRNA or tmRNA gene: record, 1-based start and end, strand, name, caller, score, anticodon and its position, intron, tag peptide, and for a tRNAscan-SE call its isotype model, HMM and structure scores, introns and notes |
| `ncrna` | any |  | one row per Rfam non-coding RNA gene, when the Rfam search ran: record, 1-based start and end, strand, family, accession, description, clan, bit score, gathering threshold, bias, E-value, overlap mark, truncated end |
| `cdsCount` | number |  | protein-coding genes called |
| `trnaCount` | number |  | tRNA genes called |
| `tmrnaCount` | number |  | tmRNA genes called |
| `gff` | string or null |  | Prodigal's GFF3 of the protein-coding genes |
| `proteins` | string or null |  | protein FASTA of every gene (Prodigal -a) |
| `cdsFasta` | string or null |  | nucleotide FASTA of every gene (Prodigal -d) |
| `aragorn` | string or null |  | ARAGORN's batch report with each call's secondary structure |
| `trnascan` | string or null |  | tRNAscan-SE's tabular output (--detail -H): bounds, isotype, anticodon, introns, bit, HMM and secondary-structure scores, isotype model, notes; empty when ARAGORN called the tRNAs |
| `trnascanStructures` | string or null |  | tRNAscan-SE's secondary structures (-f), one block per tRNA |
| `records` | any |  | per record: length, gene counts, the metagenomic model that won, and the best model's path score under each translation table that competed (best first: the first table is the record's genetic code) |
| `geneticCode` | number or null |  | the translation table the genes were called under: the trained table, or in metagenomic mode the first record's winning model's table (a record's genetic code, with prodigal-gv's models) |
| `codeHandOff` | any |  | the record's inferred genetic code and the Prodigal table the genes were called under, with why; null when no inferred code was used |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_genes",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_orfs

**Find ORFs**: _Which open reading frames does this molecule carry, on both strands?_

Find open reading frames on BOTH strands of the subject (origin-spanning when circular).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The start and stop codons are the chosen code's; a circular molecule's frames wrap the origin.

**Does not:**
- An ORF is a reading frame, not a gene: no promoter, RBS or expression evidence is involved.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `min_size` | number |  | `300` | 30–10000 | minimum ORF size. In bp. |
| `alternative_starts` | boolean |  | `false` |  | also accept GTG/CTG as start codons (not just ATG). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `orfs` | any |  | the ORFs (start, end, frame, strand) |
| `count` | number |  | number of ORFs found |
| `longest` | number | bp | length of the longest ORF in bp |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_orfs",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_primer_snps

**Find primer SNPs**: _Which known dbSNP variants sit under these primers, and how far is each from the 3' end?_

Find known SNPs under primers, the check NCBI Primer-BLAST makes with "Primer binding site may not contain known SNP". The template is placed on the UCSC assembly it was cut from, and the placement is proved by comparing the assembly's own sequence with the template; dbSNP 155 is then read over that span from the UCSC Genome Browser, and every primer is reported with the SNPs under it and each one's distance from the 3' end. `excluded` is the SNP spans in the form design_primer_pairs takes, to design around them. The template's sequence does not leave the machine; the assembly, chromosome and span are sent to UCSC.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- The template is placed on the UCSC assembly named, and the placement is proved by comparing sequence.
- dbSNP 155 as the UCSC Genome Browser serves it.

**Does not:**
- Needs the network; only templates placed on a UCSC assembly can be checked.

**Not yet validated:** The placement and the 3'-distance arithmetic are tested, but no golden grades the SNP list against Primer-BLAST's own.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `assembly` | string | **yes** |  |  | the UCSC assembly id the template was cut from (hg38, mm39, danRer11…). |
| `position` | string | **yes** |  |  | where the template sits in that assembly, as chromosome:position, 1-based: the lowest assembly coordinate the template covers. The check finds which strand the template reads on itself. |
| `snp_set` | `"dbSnp155Common"` · `"dbSnp155"` · `"dbSnp155ClinVar"` |  | `"dbSnp155Common"` |  | `dbSnp155Common`: About 15 million variants with a minor allele frequency of at least 1% in 1000 Genomes Phase 3. The default. `dbSnp155`: Every mapped variant: 1.06 billion locations on hg38, so few primers avoid them all. `dbSnp155ClinVar`: About 820,000 variants ClinVar mentions, benign and pathogenic alike. |
| `pairs` | object[] |  |  |  | the pairs to check, as design_primer_pairs' `pairs` output (each with forward and reverse start/end on the template). |
| `forward` | string |  |  |  | a forward primer to locate on the template by exact match, when no `pairs` are given. |
| `reverse` | string |  |  |  | a reverse primer to locate by exact match of its reverse complement. |
| `template` | string |  |  |  | the sequence the primers sit on. Left empty, the open record is used. |
| `window_start` | number |  |  | ≥ 1 | 1-based first base of the template span to check. Unset = the whole template. Advanced. |
| `window_end` | number |  |  | ≥ 1 | 1-based last base of the span to check. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `primers` | any |  | every primer checked: its name, span on the template, strand, and the SNPs under it with rsID, alleles, minor allele frequency and distance from the 3′ end (1 = the 3′ base) |
| `snps` | any |  | every SNP in the span, placed on the template (0-based, end-exclusive), with alleles as they read on the template's strand and whether the template spells dbSNP's reference allele there |
| `excluded` | any |  | the SNP spans, for design_primer_pairs' `excluded` |
| `flagged` | number |  | how many primers sit on at least one known SNP |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_primer_snps",
  "arguments": {
    "assembly": "<string>",
    "position": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_repeats

**Find repeats**: _Where does this sequence repeat itself: which stems can fold back, which stretches are palindromic across a loop, which are tandem arrays of a period, which stretches occur again elsewhere in the same orientation, where a transposon's two inverted ends and the duplication beside them lie, and whether the sequenced molecules carry each annotated mobile element or have lost it, and does each end of the sequence reach a telomere?_

Find the repeated structure of the open DNA record: inverted repeats (stems that can fold back, with mismatches and gaps scored by dynamic programming), gapped palindromes (an exact or near-exact stem, a loop, and its reverse complement) tandem arrays twice over (Tandem Repeats Finder, whose copies may differ by insertions and deletions, with period, copy number, consensus, percent matches and indels, and score; and EMBOSS etandem, substitutions only) and direct repeats (every maximal pair of identical copies at least a given length, near or far apart, such as the copies of an insertion sequence, optionally extended by X-drop or greedy edit-distance alignment into near-exact pairs whose copies differ by substitutions and indels, and optionally limited to copies within a distance of each other). The EMBOSS finders run with EMBOSS's own parameters and match its programs hit for hit; Tandem Repeats Finder runs at Benson's recommended parameters (2 7 7 80 10 50 500) and matches TRF 4.09.1 field for field; the direct repeats match GenomeTools gt repfind (-f, and -extendxdrop or -extendgreedy for near-exact pairs) line for line; and, when asked, transposon ends: pairs of terminal inverted repeats with the target-site duplication beside them, matching GenomeTools gt tirvish line for line; and, given the run's reads, whether each annotated mobile element is present or excised in the sequenced molecules: reads across its two ends against reads across the empty site its removal would leave, counted as exact k-mers on both strands and matching Jellyfish 2.3.1 count for count; and, given the telomeric repeat unit, whether each end of a linear sequence is capped by a telomere on the strand a chromosome end carries it, matching tidk 0.5.1 ends line for line.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed</sub>

**Assumes:**
- The record is DNA read on the given strand; an inverted repeat or palindrome is reported once, on this strand.
- Scores are EMBOSS's: +match per complementary pair and the mismatch and gap costs given, not a free energy; a high score is a candidate hairpin, not a predicted fold.

**Does not:**
- Tandem Repeats Finder's detection criteria exist for match probability 80 % and 75 % only, and periods up to 2,000 bp; the etandem finder allows substitutions only.
- An inverted repeat whose arms lie further apart than the span is not looked for.
- A near-exact direct repeat is found only around an exact seed at least the minimum copy length long, and reaches no further than the extension does; under X-drop, identity is gt's estimate from the alignment score.
- A transposon end is found only from an exact inverted seed of the seed length whose two copies lie within the distance window; its TSD is the nearest exact match beside the ends, and a short one (2–3 bp) is found by chance nearly always.
- Excision evidence counts k-mers, not alignments: a read reaches a junction only through an exact k-mer, so a junction whose reads carry an error within every spanning k-mer is under-counted, and a removed span must be given exactly, to the base.
- A telomere is looked for only as the unit given, at the two ends of the whole record whatever the region; the unit is not discovered, and a telomere of another unit reads as absent.
- No repeat library is searched: transposon families (Dfam, RepeatMasker) are not identified, only the repeated structure itself.
- Low-complexity masking (DUST) is the Contamination screen's, through mask_sequence.

**Validated:** against the reference implementation by 10 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `inverted` | boolean |  | `true` |  | find stems that can fold back on themselves (EMBOSS einverted). |
| `inverted_threshold` | number |  | `50` | ≥ 0 | report a stem scoring at least this (einverted -threshold). Only applies when inverted is true. |
| `inverted_match` | number |  | `3` | ≥ 0 | score of a complementary pair (einverted -match). Only applies when inverted is true. Advanced. |
| `inverted_mismatch` | number |  | `-4` | ≤ 0 | score of a non-complementary pair, zero or negative (einverted -mismatch). Only applies when inverted is true. Advanced. |
| `inverted_gap` | number |  | `12` | ≥ 0 | cost of a gap in either arm (einverted -gap). Only applies when inverted is true. Advanced. |
| `inverted_span` | number |  | `2000` | ≥ 2 | furthest a stem's right arm may end from its left arm's start (einverted -maxrepeat). In bp. Only applies when inverted is true. |
| `palindromes` | boolean |  | `true` |  | find stems and their reverse complement across a loop (EMBOSS palindrome). |
| `palindrome_min_length` | number |  | `10` | ≥ 1 | shortest stem reported (palindrome -minpallen). In bp. Only applies when palindromes is true. |
| `palindrome_max_length` | number |  | `100` | ≥ 1 | longest stem reported (palindrome -maxpallen); longer stems are still found and still hide the shorter ones inside them. In bp. Only applies when palindromes is true. Advanced. |
| `palindrome_max_loop` | number |  | `100` | ≥ 0 | longest loop between the two arms (palindrome -gaplimit). In bp. Only applies when palindromes is true. |
| `palindrome_mismatches` | number |  | `0` | ≥ 0 | mismatched pairs allowed in a stem (palindrome -nummismatches). Only applies when palindromes is true. |
| `palindrome_nested` | boolean |  | `true` |  | keep a stem that overlaps a longer one on both arms (palindrome -overlap); off keeps only the longest. Only applies when palindromes is true. Advanced. |
| `tandem` | boolean |  | `true` |  | find tandem arrays with substituted copies (EMBOSS etandem). |
| `tandem_min_period` | number |  | `10` | ≥ 2 | shortest repeat unit looked for (etandem -minrepeat). In bp. Only applies when tandem is true. |
| `tandem_max_period` | number |  |  | ≥ 2 | longest repeat unit looked for (etandem -maxrepeat); unset = the shortest period only. In bp. Only applies when tandem is true. |
| `tandem_threshold` | number |  | `20` |  | report an array scoring at least this: +1 per base agreeing with the consensus, −1 otherwise (etandem -threshold). Only applies when tandem is true. |
| `tandem_n_mismatch` | boolean |  | `false` |  | count an N (or any non-ACGT base) against the array instead of letting it join the consensus columns (etandem -mismatch). Only applies when tandem is true. Advanced. |
| `tandem_uniform` | boolean |  | `false` |  | report arrays whose consensus is one repeated letter, such as poly(A) (etandem -uniform). Only applies when tandem is true. Advanced. |
| `trf` | boolean |  | `true` |  | find tandem arrays whose copies may differ by substitutions, insertions and deletions (Benson's TRF). |
| `trf_min_score` | number |  | `50` | ≥ 1 | report an array whose alignment scores at least this (TRF Minscore). Only applies when trf is true. |
| `trf_max_period` | number |  | `500` | 1–2000 | longest period reported, at most 2,000 (TRF MaxPeriod). In bp. Only applies when trf is true. |
| `trf_match` | number |  | `2` | ≥ 1 | alignment score of a match (TRF Match). Only applies when trf is true. Advanced. |
| `trf_mismatch` | number |  | `7` | ≥ 0 | cost of a mismatch, positive (TRF Mismatch). Only applies when trf is true. Advanced. |
| `trf_indel` | number |  | `7` | ≥ 0 | cost of an inserted or deleted base, positive (TRF Delta). Only applies when trf is true. Advanced. |
| `trf_match_probability` | `"80"` · `"75"` |  | `"80"` |  | expected identity between adjacent copies that sets the detection criteria (TRF PM); TRF ships criteria for 80 % and 75 % only. Values: 80 (80 %), 75 (75 %). Only applies when trf is true. Advanced. |
| `trf_indel_probability` | number |  | `10` | 1–100 | expected rate of indels between copies, which widens the period range a candidate is compared against (TRF PI). In %. Only applies when trf is true. Advanced. |
| `trf_keep_redundant` | boolean |  | `false` |  | keep an array that is a multiple of a better-scoring array it overlaps by 90 % or more (TRF -r). Only applies when trf is true. Advanced. |
| `trf_max_array` | number |  | `2000000` | ≥ 1 | longest tandem array the alignment may extend over (TRF -l, in bases here). In bp. Only applies when trf is true. Advanced. |
| `direct` | boolean |  | `true` |  | find every maximal pair of identical copies in the same orientation (GenomeTools gt repfind -f). |
| `direct_min_length` | number |  | `20` | ≥ 1 | shortest exact copy reported, and the shortest seed a near-exact pair grows from (gt repfind -l). In bp. Only applies when direct is true. |
| `direct_max_apart` | number |  | `0` | ≥ 0 | keep only pairs whose copies lie at most this many bases apart, such as target-site duplications; 0 keeps every distance. In bp. Only applies when direct is true. |
| `direct_near_exact` | boolean |  | `false` |  | extend every exact pair to both sides by X-drop alignment, so copies that differ by substitutions, insertions and deletions are reported whole (gt repfind -extendxdrop). Only applies when direct is true. |
| `direct_min_identity` | number |  | `80` | 70–99 | keep a near-exact pair at least this identical; also picks the X-drop cutoff and the polishing strictness, or the greedy trimming (gt repfind -minidentity). In %. Only applies when direct_near_exact is true. |
| `direct_extension` | `"xdrop"` · `"greedy"` |  | `"xdrop"` |  | how each exact pair grows: X-drop alignment, scored (gt repfind -extendxdrop), or greedy edit-distance alignment with front trimming (gt repfind -extendgreedy). Values: xdrop (X-drop), greedy (Greedy). Only applies when direct_near_exact is true. Advanced. |
| `direct_sensitivity` | number |  | `97` | 90–100 | how far the extension may run through poorer stretches: picks X, or the greedy trimming pair, from GenomeTools' table for the identity (the argument of gt repfind -extendxdrop or -extendgreedy). In %. Only applies when direct_near_exact is true. Advanced. |
| `direct_xdrop` | number |  | `0` | 0–10 | stop extending once the score falls this far below the best seen; 0 takes GenomeTools' table value, 3–7 (gt repfind -xdropbelow). Above the table's range one extension can run through a whole repeat-rich genome: gt itself did not finish a 2.4 Mb genome at 8. Only applies when direct_extension is xdrop. Advanced. |
| `direct_polish` | boolean |  | `true` |  | re-align each extended pair and cut it back to its last end whose recent columns still match well; off reports the raw X-drop extent (gt repfind -noxpolish). Only applies when direct_extension is xdrop. Advanced. |
| `direct_history` | number |  | `60` | 0–64 | how many recent alignment columns each greedy front entry remembers when judging whether to trim it (gt repfind -history). In columns. Only applies when direct_extension is greedy. Advanced. |
| `direct_match_history` | number |  | `0` | 0–100 | trim a front entry whose remembered columns hold fewer matches than this; 0 takes GenomeTools' table value (gt repfind -percmathistory). In %. Only applies when direct_extension is greedy. Advanced. |
| `direct_max_length_lag` | number |  | `0` | ≥ 0 | trim a front entry whose aligned length falls this far behind the longest; 0 takes GenomeTools' table value. Set without matches in history, gt trims on length alone and an extension can run for minutes (gt repfind -maxalilendiff). In bp. Only applies when direct_extension is greedy. Advanced. |
| `tir` | boolean |  | `false` |  | find pairs of terminal inverted repeats with a target-site duplication outside them, the signature of a DNA transposon or insertion sequence (GenomeTools gt tirvish). |
| `tir_min_length` | number |  | `100` | ≥ 1 | shortest terminal inverted repeat kept (gt tirvish -mintirlen); bacterial insertion sequences carry 10–40 bp TIRs, eukaryotic DNA transposons longer ones. In bp. Only applies when tir is true. |
| `tir_max_length` | number |  | `1000` | ≥ 1 | longest terminal inverted repeat, and how far an extension may run (gt tirvish -maxtirlen). In bp. Only applies when tir is true. |
| `tir_min_distance` | number |  | `500` | ≥ 1 | smallest distance between the seeds of the two ends (gt tirvish -mintirdist). In bp. Only applies when tir is true. |
| `tir_max_distance` | number |  | `10000` | ≥ 1 | largest distance between the seeds of the two ends, about the longest element looked for (gt tirvish -maxtirdist). In bp. Only applies when tir is true. |
| `tir_similarity` | number |  | `85` | 0–100 | keep an element whose two TIRs are at least this similar: 100 × (1 − edit distance ÷ the longer TIR) (gt tirvish -similar). In %. Only applies when tir is true. |
| `tir_overlaps` | `"best"` · `"longest"` · `"no"` · `"all"` |  | `"best"` |  | what to keep when candidate elements overlap (gt tirvish -overlaps). Values: best (Most similar), longest (Longest), no (None of them), all (All). Only applies when tir is true. |
| `tir_seed` | number |  | `20` | ≥ 5 | shortest exact inverted match an element grows from (gt tirvish -seed). In bp. Only applies when tir is true. Advanced. |
| `tir_min_tsd` | number |  | `2` | ≥ 2 | shortest target-site duplication accepted (gt tirvish -mintsd). In bp. Only applies when tir is true. Advanced. |
| `tir_max_tsd` | number |  | `11` | ≥ 3 | a target-site duplication this long or longer is ignored (gt tirvish -maxtsd). In bp. Only applies when tir is true. Advanced. |
| `tir_vicinity` | number |  | `60` | 1–500 | bases searched for the duplication on each side of each outer end (gt tirvish -vic). In bp. Only applies when tir is true. Advanced. |
| `tir_xdrop` | number |  | `5` | ≥ 0 | stop extending a TIR once its score falls this far below the best seen (gt tirvish -xdrop). Only applies when tir is true. Advanced. |
| `tir_match` | number |  | `2` | ≥ 1 | extension score of a matching pair (gt tirvish -mat). Only applies when tir is true. Advanced. |
| `tir_mismatch` | number |  | `-2` | ≤ -1 | extension score of a mismatch, negative (gt tirvish -mis). Only applies when tir is true. Advanced. |
| `tir_insertion` | number |  | `-3` | ≤ -1 | extension score of an inserted base, negative (gt tirvish -ins). Only applies when tir is true. Advanced. |
| `tir_deletion` | number |  | `-3` | ≤ -1 | extension score of a deleted base, negative (gt tirvish -del). Only applies when tir is true. Advanced. |
| `excision` | boolean |  | `false` |  | count the reads that span each mobile_element feature's ends (the element present) and the junction its removal would leave (the element excised), from k-mers in the reads. |
| `excision_reads` | string |  |  |  | every read of the run, both mates, as FASTQ or FASTA. Only applies when excision is true. |
| `excision_k` | number |  | `25` | 15–26 | length of the k-mers that must span a junction to count it, 15–26; the junction is read through k − 1 bases on each side. In bp. Only applies when excision is true. Advanced. |
| `excision_with_tsd` | boolean |  | `true` |  | remove one copy of the direct repeat flanking the element along with it, as a precise excision between target-site duplications does; off removes the annotated span only. Only applies when excision is true. |
| `excision_max_tsd` | number |  | `20` | 1–50 | longest flanking direct repeat looked for. In bp. Only applies when excision_with_tsd is true. Advanced. |
| `telomere` | boolean |  | `false` |  | check whether each end of a linear sequence is capped by a run of the telomeric repeat, on the right strand (tidk ends). |
| `telomere_unit` | string |  |  |  | the organism's telomeric repeat, in any rotation and on either strand, A, C, G and T only (tidk --string). Only applies when telomere is true. |
| `telomere_min_length` | number |  | `200` | ≥ 1 | shortest block called a telomere (tidk --min-length). In bp. Only applies when telomere is true. |
| `telomere_max_offset` | number |  | `1000` | ≥ 0 | a block further than this from its end does not cap it (tidk --max-offset). In bp. Only applies when telomere is true. |
| `telomere_window` | number |  | `10000` | ≥ 1 | bases searched at each end (tidk --window). In bp. Only applies when telomere is true. Advanced. |
| `telomere_error_tolerant` | boolean |  | `true` |  | extend a run through substitutions and indels; off counts exact copies only (tidk --exact). Only applies when telomere is true. Advanced. |
| `region_start` | number |  |  | ≥ 0 | 0-based inclusive start of the region to scan for repeats. Unset = the whole sequence; pass the selection's start to scope to it. Advanced. |
| `region_end` | number |  |  | ≥ 0 | 0-based inclusive end. Unset = the whole sequence. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `inverted` | any |  | one row per inverted repeat: score, matches, pairs, percent, gaps, both arms (1-based inclusive; the right arm descending) and the alignment |
| `palindromes` | any |  | one row per gapped palindrome: both arms (1-based inclusive; the right arm descending), the stem and the match line |
| `tandem` | any |  | one row per tandem array, highest score first: score, start, end (1-based inclusive), period, copies, percent identity and consensus |
| `trf` | any |  | one row per Tandem Repeats Finder array, in TRF's order: start, end (1-based inclusive), period, copies, consensus size, percent matches and indels, score, percent A/C/G/T, entropy, consensus and the array's bases |
| `direct` | any |  | one row per direct repeat pair, by position: each copy's length, start and end (1-based inclusive), and for a near-exact pair the alignment score, edit distance and percent identity (an exact pair: score null, 0 edits, 100 %) |
| `tir` | any |  | one row per transposon-end candidate, by position: both terminal inverted repeats (1-based inclusive), the target-site duplication's length and bases, and the TIR similarity |
| `excision` | any |  | one row per mobile_element feature: the element (1-based inclusive), the flanking direct repeat and the last base removed with it, the read support (median count over the diagnostic k-mers) across the empty site and across each end, the excised fraction, and every junction k-mer with its counts in the record and in the reads |
| `telomere` | any |  | two rows, the start then the end of the record: status (present, absent, wrong_strand or not_terminal), the block's span (1-based inclusive), its distance from the end, the strand it reads, and whether it runs to the edge of the search window |
| `repeatCount` | number |  | hits across every finder that ran (a direct pair and a TIR element count once) |
| `reports` | any |  | each finder's report as its program writes it (einverted .inv, palindrome, etandem -origfile, TRF -ngs .dat, gt repfind lines, one per seed, gt tirvish GFF3, tidk .ends.tsv), over the scanned stretch |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_repeats",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fit_flow_cytometry_cell_cycle

**Fit flow cytometry cell cycle**: _What share of these DNA-stained cells is in G1, S and G2/M?_

The classical univariate cell-cycle models on a linear DNA-content channel of a project FCS file, optionally one population: Dean–Jett–Fox (Gaussian G1 and G2/M, a broadened second-order polynomial S phase, optional exponential debris and G1+G2 / G2+G2 aggregates, weighted Levenberg–Marquardt) or Watson pragmatic (Gaussians on the outer flank of each peak, S phase as the remainder). % G1, S and G2/M (with delta-method standard errors for Dean–Jett–Fox), peak means and CVs, the G2/G1 ratio, reduced chi-square, the fitted curves and the fit warnings.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The channel is linear DNA content (area) of singlets; G1 is the tallest peak (or half of it, after a G2/M arrest) and G2/M sits near twice it.
- Percentages exclude debris and aggregates, as FlowJo and ModFit report them.

**Does not:**
- One cycling population per histogram; ModFit-style Multicycle (several overlapping cycles) is not available.
- Watson pragmatic gives no standard errors; its S phase is a remainder, not a model.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `channel` | string |  | `""` |  | the DNA-content channel (PnN or PnS). |
| `population` | string |  | `""` |  | a population of the strategy to analyze; empty for every event. |
| `model` | `"djf"` · `"watson"` |  | `"djf"` |  | the cell-cycle model. Values: djf (Dean–Jett–Fox), watson (Watson pragmatic). |
| `bins` | number |  | `256` | ≥ 32 | histogram bins over 0 to 1.1 × the 99.9th percentile. |
| `ratio` | number |  | `0` | ≥ 0 | a fixed G2/G1 ratio; 0 fits it. |
| `equal_cv` | boolean |  | `true` |  | hold the G2 CV at the G1 CV. |
| `cv` | number |  | `0` | 0–0.25 | Dean–Jett–Fox: a fixed G1 CV as a fraction; 0 fits it. |
| `debris` | boolean |  | `false` |  | Dean–Jett–Fox: add exponential debris. |
| `aggregates` | boolean |  | `false` |  | Dean–Jett–Fox: add G1+G2 and G2+G2 aggregates. |
| `flank_correction` | boolean |  | `true` |  | Watson: model the S-phase edge inside each flank window; false is Watson's original outer-half fit. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `phases` | any |  | % G1, S and G2/M, their standard errors (Dean–Jett–Fox), each peak (mean, CV, SD, area), the S phase, the G2/G1 ratio |
| `fit` | any |  | chi-square, reduced chi-square, degrees of freedom, RMSD, fitted bins, parameters, convergence and the warnings |
| `curves` | any |  | the histogram and every fitted component per bin, with the bin centers |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fit_flow_cytometry_cell_cycle",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fit_flow_cytometry_compass

**Fit flow cytometry COMPASS**: _Which cytokine combinations respond to stimulation in each subject, and how polyfunctional is the response?_

COMPASS polyfunctionality on Boolean cytokine-subset counts, from a project CSV (FlowJo export, stimulated and unstimulated rows paired by subject) or from the gating strategy's parent and child gates in every project FCS file a sample sheet names (COMPASSContainerFromGatingSet): each subject's posterior probability of response per subset, and functionality and polyfunctionality scores. Seeded MCMC; cost grows with iterations × subjects × subsets².

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Counts are cells per Boolean subset; the stimulated and unstimulated rows of a subject come from the same sample.
- From gates: an event is positive for a marker when it lies in that child gate of the parent, so the gates decide positivity.

**Does not:**
- A short chain need not have converged; COMPASS’s authors run 400,000 iterations × 8 replications.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"table"` · `"gating"` |  | `"table"` |  | where the subset counts come from: 'table' (a count CSV) or 'gating' (the strategy's gates in every FCS file the sample sheet names). |
| `count_table` | string |  | `""` |  | the project count CSV. Only applies when source is table. |
| `sample_sheet` | string |  | `""` |  | the sample sheet naming each FCS file (first column) with its condition and subject columns. Only applies when source is gating. |
| `gating` | string |  | `""` |  | the project gating strategy (Gating-ML or FlowJo workspace) applied to every file. Only applies when source is gating. |
| `parent` | string |  | `""` |  | the parent population whose child gates are the markers (COMPASSContainerFromGatingSet's node). Only applies when source is gating. |
| `markers` | string |  | `""` |  | comma-separated child gates of the parent to take as markers; empty for every child. Only applies when source is gating. |
| `count_filter` | number |  | `5000` | ≥ 0 | countFilterThreshold: a file whose parent holds no more events is left out (0 keeps every file). Only applies when source is gating. |
| `condition` | string |  | `""` |  | the condition column. |
| `stimulated` | string |  | `""` |  | its stimulated value. |
| `unstimulated` | string |  | `""` |  | its unstimulated value. |
| `subject` | string |  | `""` |  | the subject column. |
| `group` | string |  | `""` |  | a column to group scores by; empty for none. |
| `iterations` | number |  | `1000` | ≥ 10 | iterations per pass. |
| `replications` | number |  | `3` | ≥ 1 | sampling passes. |
| `mcmc_seed` | number |  | `100` |  | the R seed. |
| `min_stimulated` | number |  | `0` | ≥ 0 | drop subsets with fewer stimulated cells in all (0 keeps all). Only applies when source is table. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `scores` | any |  | per subject: group, functionality and polyfunctionality score |
| `mean_gamma` | any |  | subsets and, per subject, the posterior probability of response in each |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fit_flow_cytometry_compass",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fit_flow_cytometry_proliferation

**Fit flow cytometry proliferation**: _How many divisions have these dye-labeled cells gone through, and what share sits in each generation?_

flowFit's division-dye model (CFSE, CellTrace, PKH26): a Gaussian fitted to a project file of unstimulated (parent) cells, then the stimulated file fitted by nls.lm as one Gaussian per generation a dye halving apart (position, width or spacing optionally held); each generation's %, flowFit's proliferation index and Roederer's indices. Or flowFit's refusal.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The dye halves at each division and the channel is acquired on a log (decades) scale, so generations are evenly spaced on it.
- The parent file holds the same cells labeled alike and left unstimulated; its peak is generation 1.

**Does not:**
- At most 20 generations; one width is shared by every generation.
- Shares integrate the fitted model, so overlapping generations are split by the model, not by gates.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `parent_file` | string |  | `""` |  | the unstimulated (parent) FCS file. |
| `channel` | string |  | `""` |  | the dye channel (PnN or PnS). |
| `population` | string |  | `""` |  | a population, gated in both files; empty for all. |
| `breaks` | number |  | `1024` | ≥ 16 | histogram breaks. |
| `smooth_window` | number |  | `2` | ≥ 1 | the smoothing window. |
| `fix_position` | boolean |  | `false` |  | hold the parent position. |
| `fix_size` | boolean |  | `false` |  | hold the parent width. |
| `fix_distance` | boolean |  | `false` |  | hold the spacing at one dye halving. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `generations` | any |  | per generation: center, rounded cell count and % of cells; null when refused |
| `fit` | any |  | the parent fit, the fitted and held parameters, spacing, iterations, deviance and the proliferation index; null when refused |
| `indices` | any |  | Roederer's division-tracking indices over flowFit's counts; null when refused |
| `refused` | string or null |  | flowFit's refusal, or null |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fit_flow_cytometry_proliferation",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fit_flow_cytometry_trajectory

**Fit flow cytometry trajectory**: _Which developmental paths run through these clusters, and how far along each path is every event?_

Lineages and pseudotime on a project FCS file by Slingshot (slingshot 2.20.0): the clusters are either a clustering run here with the cluster_* knobs (as cluster_flow_cytometry_events runs it) or two or more of the strategy's populations (an event in two is left out); at most max_events events drawn by R's sample(); a minimum spanning tree over the cluster centers (Slingshot's covariance-scaled, Euclidean or Mahalanobis distance, optional outgroup), lineages from the root, and simultaneous principal curves shrunk toward their average. Per lineage: its clusters, events, median and longest pseudotime; per event: pseudotime and weight on every lineage. Values on the display scale, compensated as chosen.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The clusters are the right states and the continuum runs through them; the tree over their centers is the path the cells take; the root is the true start.

**Does not:**
- Slingshot's own clustering-free mode, its `predict` on new cells and a dimensionality reduction before it are not run here; the channels are taken as given.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `plot_x` | string |  |  |  | channel (PnN or PnS) on the density plot's x axis; empty for no plot. |
| `plot_y` | string |  |  |  | channel on the plot's y axis. |
| `plot_population` | string |  |  |  | the population plotted; empty for all events. |
| `cluster_source` | `"clustering"` · `"populations"` |  | `"clustering"` |  | the clusters: a clustering run here with the cluster_* knobs, or populations. |
| `populations` | string |  | `""` |  | source populations: the comma-separated populations taken as clusters (2 or more). |
| `channels` | string |  |  |  | source clustering: channels to cluster on, comma-separated; empty for every fluorescence channel. |
| `downsample` | `"none"` · `"spade"` · `"random"` |  | `"none"` |  | downsample before clustering: none, spade (density-dependent) or random; the rest take their nearest clustered event’s label. |
| `downsample_percent` | number |  | `10` | 0.01–100 | percent of events kept (SPADE: of those left after exclusion). |
| `downsample_exclude_percent` | number |  | `1` | 0–99 | SPADE exclude_pctile, percent: the sparsest events dropped as noise. |
| `spade_kernel_mult` | number |  | `5` | ≥ 0 | SPADE kernel_mult: density radius in median nearest-neighbor distances. |
| `spade_apprx_mult` | number |  | `1.5` | ≥ 0 | SPADE apprx_mult: events this close share a density count. |
| `spade_med_samples` | number |  | `2000` | ≥ 1 | SPADE med_samples: events sampled for the median nearest-neighbor distance. |
| `cluster_method` | `"kmeans"` · `"dbscan"` · `"hdbscan"` · `"phenograph"` · `"flowpeaks"` · `"samspectral"` · `"spectral"` · `"mclust"` · `"xshift"` |  | `"phenograph"` |  | the clustering method. |
| `seed` | number |  | `42` |  | R set.seed (k-means, PhenoGraph, SamSPECTRAL, mclust subset). |
| `kmeans_centers` | number |  | `8` | ≥ 1 | k-means centers. |
| `kmeans_algorithm` | `"Hartigan-Wong"` · `"Lloyd"` · `"Forgy"` · `"MacQueen"` |  | `"Hartigan-Wong"` |  | k-means algorithm. |
| `kmeans_nstart` | number |  | `1` | ≥ 1 | k-means random starts (nstart). |
| `kmeans_max_iter` | number |  | `10` | ≥ 1 | k-means iter.max. |
| `dbscan_eps` | number |  | `0.05` | ≥ 0 | DBSCAN radius on the display scale. |
| `dbscan_min_samples` | number |  | `5` | ≥ 1 | DBSCAN core neighbors. |
| `hdbscan_min_cluster_size` | number |  | `50` | ≥ 2 | HDBSCAN min_cluster_size. |
| `hdbscan_min_samples` | number |  |  | ≥ 1 | HDBSCAN min_samples; empty means min_cluster_size. |
| `hdbscan_method` | `"eom"` · `"leaf"` |  | `"eom"` |  | HDBSCAN cluster_selection_method. |
| `hdbscan_allow_single` | boolean |  | `false` |  | HDBSCAN allow_single_cluster. |
| `pheno_k` | number |  | `30` | ≥ 2 | PhenoGraph nearest neighbors. |
| `pheno_community` | `"louvain"` · `"leiden"` |  | `"louvain"` |  | PhenoGraph community search. |
| `pheno_resolution` | number |  | `1` | ≥ 0 | PhenoGraph resolution. |
| `pheno_iterations` | number |  | `2` |  | Leiden n_iterations; negative iterates until stable. |
| `flow_peaks_tol` | number |  | `0.1` | 0–1 | flowPeaks tol. |
| `flow_peaks_h0` | number |  | `1` | ≥ 0 | flowPeaks h0. |
| `flow_peaks_h` | number |  | `1.5` | ≥ 0 | flowPeaks h. |
| `sam_sigma` | number |  | `200` | ≥ 1 | SamSPECTRAL normal.sigma. |
| `sam_separation` | number |  | `0.7` | 0–1 | SamSPECTRAL separation.factor. |
| `sam_m` | number |  | `500` | ≥ 10 | SamSPECTRAL representatives (m). |
| `spectral_clusters` | number |  | `8` | ≥ 2 | spectral clustering n_clusters. |
| `spectral_neighbors` | number |  | `10` | ≥ 2 | spectral clustering n_neighbors (the event itself counted). |
| `mclust_min_g` | number |  | `1` | ≥ 1 | mclust fewest components (G from). |
| `mclust_max_g` | number |  | `9` | ≥ 1 | mclust most components (G to). |
| `mclust_model` | `"all"` · `"EII"` · `"VII"` · `"EEI"` · `"VEI"` · `"EVI"` · `"VVI"` · `"EEE"` · `"VEE"` · `"EVE"` · `"VVE"` · `"EEV"` · `"VEV"` · `"EVV"` · `"VVV"` |  | `"VVI"` |  | mclust covariance model (modelNames): EII, VII spherical; EEI, VEI, EVI, VVI diagonal; EEE, VEE, EVE, VVE, EEV, VEV, EVV, VVV ellipsoidal; 'all' compares them by BIC. |
| `mclust_start` | `"VVV"` · `"EII"` |  | `"VVV"` |  | mclust initial hierarchy: 'VVV' is mclust's default (hcModelName VVV, hcUse SVD), 'EII' the spherical Ward start on the raw channels (hcModelName EII, hcUse VARS). |
| `xshift_k` | number |  | `30` | ≥ 3 | X-shift K (density neighbors). |
| `xshift_nsize` | number |  | `0` | ≥ 0 | X-shift neighbors searched for a denser parent; 0 is automatic. |
| `trajectory_channels` | string |  | `""` |  | channels Slingshot runs in, comma-separated; empty for the clustered channels (every channel but time for populations). |
| `max_events` | number |  | `3000` | ≥ 0 | events drawn at most by R's sample() (0 keeps all). |
| `trajectory_seed` | number |  | `1` |  | R set.seed before the draw. |
| `start_clus` | string |  | `""` |  | the root cluster ('Cluster 3', or a population's name); empty lets Slingshot choose. |
| `end_clus` | string |  | `""` |  | comma-separated clusters forced to be lineage ends. |
| `dist_method` | `"slingshot"` · `"simple"` · `"scaled.full"` · `"scaled.diag"` |  | `"slingshot"` |  | the distance between cluster centers. |
| `omega` | `"off"` · `"auto"` · `"fixed"` |  | `"off"` |  | an outgroup cluster: off, at omega_scale × the median edge, or at omega_value. |
| `omega_value` | number |  | `1` | ≥ 0 | the fixed outgroup distance. |
| `omega_scale` | number |  | `1.5` | ≥ 0 | the automatic outgroup multiple of the median edge. |
| `shrink` | number |  | `1` | ≥ 0 | shrinkage toward the average curve, 0 to 1. |
| `extend` | `"y"` · `"n"` · `"pc1"` |  | `"y"` |  | how the initial curves extend past the end clusters. |
| `reweight` | boolean |  | `true` |  | reweight shared events. |
| `reassign` | boolean |  | `true` |  | reassign events between lineages. |
| `thresh` | number |  | `0.001` | ≥ 0 | the convergence threshold. |
| `maxit` | number |  | `15` | ≥ 1 | iterations at most. |
| `stretch` | number |  | `2` | ≥ 0 | how far curve ends are extrapolated. |
| `approx_points` | number |  | `-1` | ≥ -1 | curve points; -1 for Slingshot's default (150 over 150 events), 0 for every event. |
| `shrink_method` | `"cosine"` · `"tricube"` · `"gaussian"` · `"rectangular"` · `"triangular"` · `"epanechnikov"` · `"biweight"` · `"optcosine"` |  | `"cosine"` |  | the shrinkage kernel. |
| `allow_breaks` | boolean |  | `true` |  | let lineages that diverge early skip shrinkage there. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `lineages` | any |  | per lineage: its clusters in order, events on it, median and longest pseudotime |
| `mst` | any |  | the cluster tree: from, to, distance and gain per edge |
| `pseudotime` | any |  | per event used (0-based file index): its pseudotime and weight on every lineage (null off it) |
| `curves` | any |  | each lineage curve, its points in curve order, one value per channel |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fit_flow_cytometry_trajectory",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### flow_cytometry_kinetics

**Flow cytometry kinetics**: _How does this channel change over the acquisition, and what are its peak, slope and area in each time range?_

One channel over acquisition time (FlowJo Kinetics): median, mean, geometric mean, a percentile or % above a threshold in equal time bins, optionally gated above the threshold and smoothed; per time range the peak and its time, mean, slope, AUC and dt.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Events are stored with a time channel (else the event number stands for time, as in FlowJo).

**Does not:**
- FlowJo's Auto-Range (ranges fitted to peaks) is not built: its rule is unpublished.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `channel` | string |  |  |  | the channel followed (PnN, PnS or a derived name); empty for the first fluorescence channel. |
| `population` | string |  |  |  | the population; empty for all events. |
| `statistic` | `"median"` · `"mean"` · `"geomean"` · `"percentile"` · `"percentAbove"` |  | `"median"` |  | the statistic per time bin. Values: median (median), mean (mean), geomean (geometric mean), percentile (percentile), percentAbove (% above T). |
| `percentile` | number |  | `50` | 0–100 | for statistic = percentile. Only applies when statistic is percentile. |
| `kinetic_bins` | number |  | `100` | 2–1000 | equal time bins over the population’s time span. |
| `threshold` | `"none"` · `"absolute"` · `"percentileOfRange"` |  | `"none"` |  | the threshold T. Values: none (none), absolute (a value), percentileOfRange (a percentile of a time range). |
| `threshold_value` | number |  | `0` |  | T as a channel scale value. Only applies when threshold is absolute. |
| `threshold_percentile` | number |  | `95` | 0–100 | the percentile of the range that sets T. Only applies when threshold is percentileOfRange. |
| `threshold_range` | number |  | `1` | ≥ 1 | which range (1-based) the percentile is taken from. Only applies when threshold is percentileOfRange. |
| `above_threshold_only` | boolean |  | `false` |  | the statistic of events above T only. |
| `smoothing` | `"none"` · `"movingAverage"` · `"gaussian"` |  | `"none"` |  | curve smoothing. Values: none (none), movingAverage (moving average), gaussian (Gaussian). |
| `half_width` | number |  | `2` | ≥ 1 | smoothing window, ± bins (Gaussian σ = half of it). |
| `ranges` | string |  | `""` |  | time ranges `start-end` separated by `;`, in the time unit (seconds). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bins` | any |  | per time bin: start, end, center, events, events used, value |
| `curve` | any |  | the displayed (smoothed) value per bin |
| `ranges` | any |  | per range: start, end, dt, peak, peak t, mean Y, slope, AUC |
| `threshold` | number |  | the threshold T used (0 when none) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "flow_cytometry_kinetics",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fold_rna

**Fold RNA**: _What is the minimum-free-energy secondary structure of this sequence, and its free energy?_

Minimum-free-energy secondary structure (dot-bracket + ΔG) of an RNA/DNA sequence (Turner-2004).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Turner 2004 parameters at 37 °C with dangles=2, as ViennaRNA's default model.

**Does not:**
- One structure, the minimum; suboptimal and alternative structures are not reported.
- No pseudoknots.

**Not read from this result:** The answer is the minimum-free-energy structure and its energy, which the outputs carry; no panel shows this tool yet (a recorded surface gap), so there is no panel reading to carry.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `seq` | string | **yes** |  |  | the RNA/DNA sequence (T read as U). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `dotBracket` | string or null |  | MFE structure (dot-bracket) |
| `dg` | number or null | kcal/mol | ΔG [kcal/mol] |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fold_rna",
  "arguments": {
    "seq": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fragment_ions

**Fragment ions**: _Which theoretical fragment ions does this peptide give, at each charge?_

Theoretical MS/MS fragment ion ladder of a peptide: a, b, c from the N-terminus and x, y, z from the C-terminus, with neutral-loss and radical variants, at each charge up to a maximum (validated against pyteomics, cross-checked against OpenMS). Takes ProForma modification tags (a signed mass, a Unimod name, or UNIMOD:accession) on residues and termini.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Standard backbone cleavage series with the neutral losses and radical variants requested.

**Does not:**
- A complete theoretical ladder: a real spectrum shows a subset, with intensities this does not predict.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string | **yes** |  |  | peptide: one-letter residues, optionally ProForma tags, e.g. [TMT6plex]-PEPTM[Oxidation]IDE or [+229.162932]-PEPTM[+15.994915]IDE. |
| `ionTypes` | (`"M"` · `"M-H2O"` · `"M-NH3"` · `"a"` · `"a+1"` · `"a-H2O"` · `"a-NH3"` · `"b"` · `"b-H2O"` · `"b-NH3"` · `"c"` · `"c-1"` · `"c-dot"` · `"c+1"` · `"c+2"` · `"c-H2O"` · `"c-NH3"` · `"x"` · `"x+1"` · `"x-H2O"` · `"x-NH3"` · `"y"` · `"y-H2O"` · `"y-NH3"` · `"z-1"` · `"z"` · `"z-dot"` · `"z+1"` · `"z+2"` · `"z+3"` · `"z-H2O"` · `"z-NH3"`)[] |  | `["b", "y"]` |  | ion series to generate. |
| `maxCharge` | number |  | `1` |  | highest fragment charge (every charge from 1 up to it). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `ions` | any |  | one row per fragment: ionType, index (residues), charge, name, m/z |
| `count` | number or null |  | fragments generated |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fragment_ions",
  "arguments": {
    "sequence": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### gc_content

**GC content**: _What is this sequence's GC fraction, overall or along a sliding window?_

GC fraction of the subject: whole-sequence, or a sliding window profile (DnaChisel).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Ambiguity codes are counted as DnaChisel counts them.

**Does not:**
- A window profile depends on the window size, which the answer states.

**Not read from this result:** The answer is the GC fraction (and its window profile), which the outputs carry; the editor shows it as a readout and writes no reading over it.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `window` | number |  |  | 10–5000 | sliding-window size; unset = one value for the whole sequence. In bp. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `gc` | number |  | GC fraction over the whole sequence (0–1) |
| `profile` | any |  | per-window GC fractions (only when `window` is set) |
| `plot` | object or null |  | the windowed GC profile as a plot, by window centre (only when `window` is set) |
| `plot.x` | number[] |  |  |
| `plot.series` | object[] |  |  |
| `plot.series[].name` | string |  |  |
| `plot.series[].y` | (number or null)[] |  |  |
| `plot.xLabel` | string |  |  |
| `plot.yLabel` | string |  |  |
| `plot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `plot.title` | string |  |  |
| `plot.rules` | object[] |  |  |
| `plot.rules[].y` | number |  |  |
| `plot.rules[].label` | string |  |  |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "gc_content",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### genotype_pca

**Genotype PCA**: _What population structure do these genotypes show in their principal components, and how many components stand above noise?_

Principal components of a call set's genotypes, the population-structure picture: biallelic sites above a minor-allele count, LD-pruned by sliding windows, scaled per site (Patterson, standard or centring) and decomposed; every sample's coordinates with its population, the variance each component explains (scikit-allel pca), and for every component the Tracy–Widom statistic and p-value that it stands above noise, with how many leading components do at the chosen significance level (EIGENSOFT twstats, Patterson, Price & Reich 2006). Validated on 1000 Genomes phase 3 APOL1, all 2,504 samples.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Biallelic sites above the minor-allele count, LD-pruned, scaled as chosen.
- Each eigenvalue is tested against the largest eigenvalue of a structureless Wishart matrix with the same remaining spectrum, centred and scaled as Johnstone 2001; the effective number of markers is estimated from the spectrum, as EIGENSOFT does by default, or fixed at samples − 1.

**Does not:**
- Components are axes of variance, not populations; their sign and order are not meaningful beyond the variance explained.
- Relatedness and uneven sampling can dominate the leading components.
- The Tracy–Widom test assumes a random set of unlinked markers (EIGENSOFT README): admixture LD and ancestry-informative markers violate it, so on such data its p-values overstate significance.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `vcf` | string | **yes** |  |  | the call set as VCF text (a .vcf, or a .vcf.gz already decompressed); every record's GT is read, ploidy 2. |
| `populations` | string |  |  |  | a sample table: a header row with a `sample` column and one or more grouping columns (tab-separated, as 1000 Genomes' .panel). Samples it does not list belong to no group. |
| `groupBy` | string |  | `""` |  | which column of the sample table groups the samples; empty is its first grouping column. |
| `minMac` | number |  | `3` | ≥ 1 | keep biallelic sites whose REF and first ALT are each seen at least this many times. |
| `prune` | boolean |  | `true` |  | drop sites in LD before the decomposition (locate_unlinked), as scikit-allel's PCA assumes. |
| `pruneSize` | number |  | `100` | ≥ 2 | pruning window, in sites. Only applies when prune is true. |
| `pruneStep` | number |  | `20` | ≥ 1 | sites the pruning window advances. Only applies when prune is true. |
| `pruneThreshold` | number |  | `0.1` | 0–1 | prune the later site of a pair whose Rogers–Huff r² exceeds this. Only applies when prune is true. |
| `nComponents` | number |  | `10` | ≥ 1 | components to report. |
| `scaler` | `"patterson"` · `"standard"` · `"center"` |  | `"patterson"` |  | per-site scaling before the decomposition: Patterson divides the centred dosage by √(p(1−p)); standard by its standard deviation; center only centres. Values: patterson (Patterson (√(p(1−p)))), standard (Standard deviation), center (Centre only). |
| `precision` | `"float64"` · `"float16"` |  | `"float64"` |  | float64, or float16: scikit-allel's own path when handed integer genotypes, which rounds the scaled matrix to half precision. Values: float64 (Double precision), float16 (Half precision (as scikit-allel on integer genotypes)). |
| `twEffectiveN` | `"estimate"` · `"samples"` |  | `"estimate"` |  | the n each Tracy–Widom statistic is centred and scaled with (twstats -n). Estimated from each component's remaining spectrum by default (Patterson, Price & Reich 2006), as both twstats and smartpca do unless told otherwise, so the test is the one smartpca runs by default; EIGENSOFT's README advises samples − 1 when the samples outnumber the markers. Values: estimate (Estimate from the spectrum), samples (Samples − 1). |
| `twAlpha` | number |  | `0.05` | 0–1 | a component stands above noise when its Tracy–Widom p-value is below this; counting stops at the first leading component that does not. |
| `twMinEigenvalues` | number |  | `10` | ≥ 1 | a component with fewer than this many eigenvalues from it to the last gets no Tracy–Widom statistic (twstats -m, smartpca's default 10). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `coords` | any |  | one row per sample: sample, its group, and its coordinate on each component |
| `explainedVarianceRatio` | any |  | the share of variance each reported component explains |
| `explainedVariance` | any |  | the variance each reported component explains, in the data's own units (the eigenvalues) |
| `sites` | any |  | how many sites qualified, how many pruning kept, and their positions |
| `tracyWidom` | any |  | the Tracy–Widom test of every eigenvalue (twstats): one row per component (eigenvalue on smartpca's scale, difference, statistic, p-value, effective n; null where twstats prints NA), the n used, whether the samples outnumber the sites, the significance level, how many leading components are significant, the rank, and how many would be under the other choice of n |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "genotype_pca",
  "arguments": {
    "vcf": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### helm_oligo

**HELM oligo**: _What is this modified oligo, strand by strand, and how do its strands pair?_

Read a DNA/RNA oligo, modified or not, in HELM 2: from a HELM string, from a sequence of nucleotide symbols (A, dT, mU, fC …, 5'-..-3' or 3'-..-5'), or from an siRNA sense and antisense pair under a design (Tuschl 19+2, Dicer 27R/27L). Returns the HELM 2 notation, each strand's natural-analog sequence, nucleotide symbols with modifications in brackets, its complement, reverse complement, antiparallel and inverse strands, every nucleotide's sugar, base and phosphate, the base pairs between strands, FASTA, the 260 nm extinction coefficient, and each strand as an IDT order sequence in IDT's own notation.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Monomers are the HELM2NotationToolkit's offline library; a nucleotide is one of its templates.
- The extinction coefficient is the toolkit's nearest-neighbour sum over the natural analogs, so a modification counts as its natural base.

**Does not:**
- A monomer outside the library (an inline SMILES or an id the library lacks, such as N) is not read: the toolkit would check it as SMILES with CDK and mint an ad hoc monomer.
- Pairing is the toolkit's: the longest complementary run, or monomer-for-monomer for antiparallel strands; no thermodynamics.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `helm` | string |  |  |  | a HELM 2 (or HELM 1) string, e.g. RNA1{R(A)P.R(U)P.R(G)}$$$$V2.0. Give this, or a sequence, or a sense/antisense pair. |
| `sequence` | string |  |  |  | nucleotide symbols from the templates (A, C, G, T, U, dA … dU, mA … mU, fA … fU), optionally 5'-..-3' or 3'-..-5'. |
| `sense` | string |  |  |  | siRNA sense strand, in nucleotide symbols. |
| `antisense` | string |  |  |  | siRNA antisense strand, in nucleotide symbols. |
| `design` | `"NONE"` · `"TUSCHL_19_PLUS_2"` · `"DICER_27_L"` · `"DICER_27_R"` |  | `"NONE"` |  | siRNA design: the strand lengths it requires and which bases it pairs. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `helm2` | string |  | the oligo in HELM 2 notation |
| `natural_analog` | string |  | the first strand's natural-analog sequence 5'→3' |
| `nucleotides` | string |  | the first strand's nucleotide symbols, modifications in brackets |
| `strands` | any |  | every DNA/RNA strand: sequences, derived strands, nucleotides and what was refused |
| `pairs` | any |  | every pair of strands: whether the second is exactly the first's reverse complement (antiparallel), the base pairs over the longest complementary run (pairs), and the pairs the notation itself declares (declared), as HELM 2 connections |
| `idt_order` | any |  | every strand as an IDT order sequence 5'→3' (IDT's base shorthand and catalogue Mod Codes), or the nucleotides IDT's notation cannot name and why |
| `fasta` | string |  | FASTA of the natural analogs, one record per strand |
| `extinction` | number or null | mM-1cm-1 | extinction coefficient at 260 nm, summed over every strand |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "helm_oligo",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### hmm_build

**HMM build**: _What profile HMM does hmmbuild make of this alignment, and with what E-value statistics?_

Build a profile HMM from aligned sequences on this machine, as HMMER 3.4's hmmbuild builds one: columns whose weighted residue fraction clears `symfrac` become match states, rows are Henikoff position-based weighted so near-duplicates do not outvote a divergent member, the counts are entropy-weighted down to a target information per position, and the model is calibrated for E-values by hmmbuild's own simulation. Returns the HMMER3/f text, ready for hmm_search or hmmscan or to keep as a `.hmm`. Wire align_sequences' `alignedSequences` into `alignment`, or name a Stockholm, Clustal or aligned-FASTA file in `alignment_file`.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The rows are a real alignment: equal length, homologous column for column.
- hmmbuild’s default build path: symfrac column assignment, PB weighting, entropy-weighted effective count, mixture Dirichlet priors.

**Does not:**
- Above 50,000 rows hmmbuild switches to subsampled weights; that path is refused, not approximated.
- Calibration simulates random sequences: a different seed gives slightly different statistics, as in hmmbuild.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment` | object[] |  |  |  | the aligned rows as `{ name, aligned }`, gaps included: wire align_sequences’ `alignedSequences` here. Rows of different lengths are refused as unaligned. |
| `alignment_file` | string |  |  |  | or an alignment file, by name, from the project or the `_files` sent with the call: Stockholm, Clustal, PHYLIP, MSF or aligned FASTA, read by the same reader the alignment tab opens it with. |
| `name` | string |  | `"profile"` |  | the model’s name, written on its NAME line. |
| `alphabet` | `"auto"` · `"amino"` · `"DNA"` · `"RNA"` |  | `"auto"` |  | `auto` reads the rows the way Easel does. Set it when a short alignment is read wrongly. Values: auto (Auto (Easel’s rule)), amino (Protein), DNA (DNA), RNA (RNA). Advanced. |
| `symfrac` | number |  | `0.5` | 0–1 | hmmbuild --symfrac: a column becomes a match state when this weighted fraction of rows carry a residue there rather than a gap. |
| `fragthresh` | number |  | `0.5` | 0–1 | hmmbuild --fragthresh: a row spanning less than this fraction of the alignment is a fragment, and its leading and trailing gaps are read as missing data rather than deletions. |
| `weighting` | `"pb"` · `"none"` |  | `"pb"` |  | `pb` is Henikoff position-based weighting (hmmbuild’s default), so twenty near-identical rows do not outvote one divergent member; `none` counts every row once. Values: pb (Position-based (Henikoff)), none (Equal). |
| `effn` | `"entropy"` · `"none"` · `"set"` |  | `"entropy"` |  | `entropy` scales the counts until the model carries `ere` bits per position, which makes it a family model rather than a memory of this alignment; `none` uses the rows as counted; `set` uses `eset`. Values: entropy (Entropy-weighted), none (Actual count), set (Fixed (eset)). |
| `ere` | number |  | `0` | ≥ 0 | hmmbuild --ere: the target mean relative entropy in bits per position. 0 takes hmmbuild’s alphabet default (0.59 protein, 0.62 nucleic). Only applies when effn is entropy. |
| `esigma` | number |  | `0` | ≥ 0 | hmmbuild --esigma: the entropy target’s small-model correction. 0 takes hmmbuild’s default. Only applies when effn is entropy. Advanced. |
| `eset` | number |  |  | ≥ 0 | hmmbuild --eset: the effective sequence count to use. Only applies when effn is set. |
| `calibrate` | boolean |  | `true` |  | fit E-value statistics by simulation, as hmmbuild does. Off, the model has bit scores and no E-values, and hmmscan refuses it. |
| `seed` | number |  | `42` | ≥ 1 | hmmbuild --seed: the simulation is reproducible, and the same seed gives the same statistics. Only applies when calibrate is true. |
| `EmN` | number |  | `200` | ≥ 2 | hmmbuild --EmN: random sequences the MSV fit is made over. Only applies when calibrate is true. Advanced. |
| `EmL` | number |  | `200` | ≥ 10 | hmmbuild --EmL: their length, in residues. Only applies when calibrate is true. Advanced. |
| `EvN` | number |  | `200` | ≥ 2 | hmmbuild --EvN: random sequences the Viterbi fit is made over. Only applies when calibrate is true. Advanced. |
| `EvL` | number |  | `200` | ≥ 10 | hmmbuild --EvL: their length, in residues. Only applies when calibrate is true. Advanced. |
| `EfN` | number |  | `200` | ≥ 2 | hmmbuild --EfN: random sequences the Forward fit is made over. Only applies when calibrate is true. Advanced. |
| `EfL` | number |  | `100` | ≥ 10 | hmmbuild --EfL: their length, in residues. Only applies when calibrate is true. Advanced. |
| `Eft` | number |  | `0.04` | 0–1 | hmmbuild --Eft: the tail mass the Forward exponential is fitted to. Only applies when calibrate is true. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hmm` | string |  | the model as HMMER3/f text: wire it into hmm_search’s `profile_text`, or keep it as a `.hmm` |
| `profile` | any |  | the model built: name, match states, alphabet, effective sequence count, whether it carries E-value statistics |
| `matchColumns` | any |  | the alignment columns that became match states, 1-based |
| `weights` | any |  | each row’s relative weight, in input order |
| `fragments` | any |  | rows the fragment rule treated as partial sequences |
| `meanRelativeEntropy` | number | bits | mean relative entropy per match state, in bits (hmmbuild’s re/pos) |
| `stats` | any |  | the fitted MSV, Viterbi and Forward mu and lambda; absent when calibration was off |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "hmm_build",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### hmm_search

**HMM search**: _How well does each sequence score against this profile HMM, where does the model match, and does it clear the family’s own gathering cutoff?_

Score sequences against ONE profile HMM on this machine, as hmmsearch scores a family against a set: per sequence a Forward and a Viterbi bit score, an E-value when the model is calibrated, every domain with its model and sequence span and its three-line alignment, and the family's own gathering-cutoff verdict when the model publishes one (Pfam does). The model is a HMMER3 `.hmm` in the project or sent in `_files`, a Pfam accession fetched from InterPro, or the text `hmm_build` emits. Nothing but a Pfam fetch leaves the machine. Use hmmscan instead to ask which of MANY models a protein carries.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Plan7 Viterbi and Forward under HMMER 3.4’s reference (generic) DP, in local or glocal mode.
- The E-value is the model’s own Forward statistics scaled by Z, the size of the database.

**Does not:**
- Scores every sequence with the reference DP and reports every one, however poor: it runs none of hmmsearch’s acceleration filters, so a sequence the real program would drop at the MSV filter is still scored here.
- A model without STATS lines has bit scores and no E-value.

**Validated:** against the reference implementation by 1 golden suite.

**Reads bundled data:** PF00069_Pkinase.hmm

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `profile` | string |  |  |  | the `.hmm` file to score against, by name, from the project or the `_files` sent with the call. Left empty with no `profile_text` or `pfam`, the one `.hmm` present is used, and several are refused by name. |
| `profile_text` | string |  |  |  | the model itself as HMMER3 text; wire `hmm_build`’s `hmm` here to screen with a model you just built. Advanced. |
| `pfam` | string |  |  |  | a Pfam accession (PF and five digits): the family’s current HMM is fetched from InterPro for this run. Its gathering cutoff comes with it. |
| `sequences` | string[] |  |  |  | the sequences to screen: wire upstream records or sequences, or list library documents. A multi-record file named whole contributes every record. Gaps are removed before scoring. |
| `include_subject` | boolean |  | `true` |  | also screen the open or wired record (a protein record by its residues). |
| `mode` | `"local"` · `"glocal"` |  | `"local"` |  | `local` finds the model anywhere in a sequence, as hmmsearch does: right for a domain inside a longer protein. `glocal` makes the whole model align, which a full-length member of the family can and a fragment cannot. Values: local (Local (hmmsearch)), glocal (Glocal (whole model)). |
| `multihit` | boolean |  | `true` |  | allow several separate domains in one sequence (the J state). Off allows one: right when a family occurs once per protein. |
| `Z` | number |  | `0` | ≥ 0 | the database size each E-value is scaled by. 0 takes the number of sequences screened, which is what hmmsearch does with the database it searched; set it to compare against a larger search. |
| `alphabet` | `"auto"` · `"protein"` · `"nucleotide"` |  | `"auto"` |  | what the sequences are. `auto` reads them the way HMMER does (Easel’s composition rule). Set it when a short or unusual set is read wrongly: every DNA base is also an amino-acid letter, so a nucleotide set against a protein model scores without complaint and means nothing. Values: auto (Auto (Easel’s rule)), protein (Protein), nucleotide (Nucleotide). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | one row per sequence, best Forward score first: name, length, forwardBits, viterbiBits, forwardEvalue (absent for an uncalibrated model), membership against the gathering cutoff, and each domain’s seqFrom/seqTo (1-based) and hmmFrom/hmmTo with its alignment |
| `members` | number |  | sequences at or above the family’s gathering cutoff (0 when the model publishes none) |
| `profile` | any |  | the model screened against: name, accession, match states, alphabet, cutoffs, whether it carries E-value statistics |
| `count` | number |  | sequences screened |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "hmm_search",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### hmmscan

**Hmmscan**: _Which of these profile HMMs does the protein carry, in which domains, with what E-values?_

Which of MANY profile HMMs does this protein carry? Runs HMMER 3.4's hmmscan pipeline on this machine: the MSV, bias, Viterbi and Forward filters per model, domain definition by posterior decoding (several domains of one model are split, as hmmscan splits them), null2-corrected domain scores, and hmmscan's reporting thresholds. Every reported model with its bit score and E-value, every domain with its envelope, its alignment span on the query and the model, its independent and conditional E-values, and the family's gathering-cutoff verdict. The database is every `.hmm` named (each file may hold many models; empty takes every `.hmm` in the project or `_files`), plus any Pfam families fetched by accession. Models must carry E-value statistics, as Pfam's do and hmm_build's calibrated ones do.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- HMMER 3.4 hmmscan defaults unless changed: -E 10, --domE 10, --F1 0.02, --F2 1e-3, --F3 1e-5, bias filter and null2 on.
- E-values are scaled by the number of models scanned, so a larger database makes every E-value larger.

**Does not:**
- Answers only against the models given: an absent family is not an absent domain. A full Pfam-A scan needs the full Pfam-A file.
- Reporting is by E-value; gathering cutoffs are reported beside each hit, not applied as --cut_ga would.

**Validated:** against the reference implementation by 2 golden suites.

**Reads bundled data:** PF00069_Pkinase.hmm

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `protein` | string |  |  |  | the query protein, one-letter codes. Empty takes the open record when it is a protein. |
| `profiles` | string[] |  |  |  | `.hmm` files to scan against, by name, from the project or the `_files` sent with the call; each may hold many models. Empty takes every `.hmm` there. |
| `pfam` | string |  |  |  | Pfam accessions to fetch from InterPro and add to the database, comma-separated (PF00069,PF00017). |
| `E` | number |  | `10` | ≥ 0 | hmmscan -E: report models with an E-value at or below this. |
| `domE` | number |  | `10` | ≥ 0 | hmmscan --domE: report domains with a conditional E-value at or below this. |
| `F1` | number |  | `0.02` | 0–1 | hmmscan --F1: the MSV filter’s P-value threshold. Advanced. |
| `F2` | number |  | `0.001` | 0–1 | hmmscan --F2: the Viterbi filter’s P-value threshold. Advanced. |
| `F3` | number |  | `1e-05` | 0–1 | hmmscan --F3: the Forward filter’s P-value threshold. Advanced. |
| `alphabet` | `"auto"` · `"protein"` · `"nucleotide"` |  | `"auto"` |  | what the query is. `auto` reads them the way HMMER does (Easel’s composition rule). Set it when a short or unusual set is read wrongly: every DNA base is also an amino-acid letter, so a nucleotide set against a protein model scores without complaint and means nothing. Values: auto (Auto (Easel’s rule)), protein (Protein), nucleotide (Nucleotide). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | every model that passed the pipeline, best first: model, accession, bits, evalue, reported, aboveGathering, and its domains (envFrom/envTo, aliFrom/aliTo on the query, hmmFrom/hmmTo, bits, iEvalue, cEvalue, reported, aboveGathering) |
| `domains` | any |  | the reported domains alone, in query order, each with its model name: the domain architecture |
| `reported` | number |  | models reported |
| `Z` | number |  | models scanned, which every E-value is scaled by |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "hmmscan",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### impute_flow_cytometry_infinity

**Impute flow cytometry infinity**: _What would every Infinity marker of the screen read on each cell, from the backbone alone?_

Infinity Flow backbone imputation for a massively parallel cytometry screen (LEGENDScreen-style): the project's FCS wells share a backbone panel and each carries one exploratory antibody; per well a regression of the exploratory channel on the logicle-transformed, per-well-scaled backbone is fitted on a random half, and every well's model imputes its marker on held-out events of every well, with isotype background correction.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Every well shares the same backbone panel; the backbone explains the exploratory marker the same way in every well.

**Does not:**
- Linear (any polynomial degree), SVM and XGBoost models; infinityFlow’s keras neural-network fitter is not ported.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `samples` | string |  | `""` |  | comma-separated FCS wells; empty for every project FCS file. |
| `sample_sheet` | string |  | `""` |  | the project sample sheet naming each well’s target and isotype. |
| `target_column` | string |  | `"target"` |  | sheet column with each well’s Infinity target. |
| `isotype_column` | string |  | `""` |  | sheet column with each well’s isotype; empty for no background correction. |
| `exploratory` | string |  | `""` |  | the exploratory channel ($PnN). |
| `backbone` | string |  | `""` |  | comma-separated backbone channels ($PnN); empty for all but time and the exploratory. |
| `degree` | number |  | `1` | ≥ 1 | polynomial degree of the linear model. |
| `svm` | boolean |  | `false` |  | also fit the eps-regression SVM. |
| `svm_cost` | number |  | `1` |  | SVM cost. |
| `xgboost` | boolean |  | `false` |  | also fit XGBoost, infinityFlow’s default model. |
| `xgb_rounds` | number |  | `500` | ≥ 1 | XGBoost boosting rounds. |
| `xgb_eta` | number |  | `0.05` |  | XGBoost learning rate. |
| `xgb_max_depth` | number |  | `6` | 1–15 | XGBoost maximum tree depth. |
| `input_events` | number |  | `0` | ≥ 0 | events kept per well (0 all). |
| `prediction_events` | number |  | `1000` | ≥ 1 | held-out events imputed per well. |
| `sample_seed` | number |  | `123` |  | the R seed. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `wells` | any |  | per well: target, isotype, events, training events, imputed events |
| `imputed` | any |  | per model: the imputed events’ well and, per target, imputed and background-corrected values |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "impute_flow_cytometry_infinity",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### infer_genetic_code

**Infer genetic code**: _What does each of the 64 codons mean in this genome, which of them depart from the standard code, and which published translation table is it nearest?_

Which genetic code does this genome actually use? Reads the code off the sequence itself, the way Codetta reads it: the record is translated in all six frames with stops masked, scanned against a database of profile HMMs on this machine, and every confidently aligned consensus column votes for what the codon underneath it means. Each of the 64 codons gets a posterior over the 20 amino acids and a non-specific model, and is called only when one clears the threshold: otherwise it stays `?`, which is the honest answer for a codon no conserved column ever sat over. Returns the 64-character code, every codon reassigned relative to the standard code, the nearest published NCBI translation table with what is left over, and where each reassigned codon sits on the record. The database is every `.hmm` named (empty takes every `.hmm` in the project or `_files`) plus any Pfam family fetched by accession; what the code can be read off at all is limited by which codons those models cover.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Codetta's model: a consensus column of a profile HMM is evidence about the codon aligned under it, and the columns are independent given the code.
- A codon is called when the best model’s posterior clears `probability_threshold` (0.9999), and left `?` otherwise.
- No single consensus column may supply more than `max_fraction` (0.01) of one codon’s observations, so one conserved site in one abundant protein cannot decide a codon.

**Does not:**
- Answers only about codons the given profiles cover: a codon with no confidently aligned column is `?`, which is not evidence that it means what the standard code says.
- Reads an AMINO ACID per codon, so it cannot tell a sense codon that is also a stop from one that is not: NCBI tables 1 and 11 share a code string and differ only in which codons start a gene.
- The whole record is scanned in six frames with no gene calling, so a reassignment is a property of the record, not of one gene.

**Validated:** against the reference implementation by 2 golden suites.

**Reads bundled data:** PF00069_Pkinase.hmm

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA to read the code off, plain or as FASTA (several records are scanned together). Empty takes the open record. |
| `profiles` | string[] |  |  |  | `.hmm` files to scan against, by name, from the project or the `_files` sent with the call; each may hold many models. Empty takes every `.hmm` there. |
| `pfam` | string |  |  |  | Pfam accessions to fetch from InterPro and add to the database, comma-separated (PF00069,PF00017). |
| `evalue_threshold` | number |  | `1e-10` | ≥ 0 | a profile hit above this i-Evalue contributes no columns. Codetta’s own default is 1e-10. |
| `probability_threshold` | number |  | `0.9999` | 0–1 | the posterior a codon must clear to be called rather than left `?`. Lower it and more codons are called, on less evidence. |
| `max_fraction` | number |  | `0.01` | 0–1 | the largest share of one codon’s observations that may come from a single consensus column. Advanced. |
| `max_piece` | number |  | `100000` | ≥ 1000 | longest nucleotide piece a record is cut into before translation; the pieces are scanned independently. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `code` | string |  | the inferred code: 64 characters in NCBI `ncbieaa` codon order, `?` where nothing cleared the threshold |
| `reassignments` | any |  | the codons called somewhere other than the standard code: codon, standard, inferred |
| `nearestTable` | number |  | the NCBI `transl_table` id the inference is nearest, or 0 when no codon was called |
| `nearestCaption` | string |  | that table with what is left over, as one sentence: “NCBI table 2 (Vertebrate Mitochondrial), plus AGA → R” |
| `codons` | any |  | all 64, in codon order: codon, standard, inferred, bestModel, probability, consensusColumns, alignedColumns, reassigned |
| `sites` | any |  | per reassigned codon, every place it was observed: record index, 0-based start, strand, and the profile whose column stood over it |
| `recordCode` | any |  | this record's code in the shape every consumer of a genetic code takes (translation, optimization, mutagenesis, primer design, variant consequence): the 64-character string, the published code uncalled codons are read from, and how much was read off the record |
| `called` | number |  | how many of the 64 codons were called at all |
| `observations` | number |  | consensus columns aligned over a codon anywhere in the record |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "infer_genetic_code",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### isotope_envelope

**Isotope envelope**: _What coarse isotope pattern does this peptide or formula show: the heights and masses of M, M+1, M+2 and beyond?_

Coarse isotope pattern of a peptide or of an elemental formula (C29H31N7O, as a compound's formula reads): the relative heights and masses of its M, M+1, M+2 … peaks as an instrument that does not resolve isotopic fine structure sees them, computed by per-element convolution from natural abundances (validated against OpenMS).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Natural isotope abundances, convolved per element, as an instrument that does not resolve fine structure sees it.

**Does not:**
- Coarse: isotopic fine structure is deliberately not resolved.
- No instrument response, resolution or detector saturation.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | peptide, plain one-letter residues; give this or `formula`. |
| `formula` | string |  |  |  | elemental formula of a neutral compound (C29H31N7O; isotopes as C[13]); give this or `sequence`. |
| `maxIsotope` | number |  | `6` |  | peaks to keep (M counts as one); 0 keeps every peak. |
| `charge` | number |  | `0` |  | protons added; masses then include them (divide by the charge for m/z). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `peaks` | any |  | one row per peak: isotope index, mass, relative abundance (sums to 1) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "isotope_envelope",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### isotopic_composition

**Isotopic composition**: _Which isotopic composition is this peptide most likely to carry, and how abundant is it?_

The most probable isotopic composition of a peptide (e.g. how many 13C atoms it most likely carries) and that composition's relative abundance, from natural isotope abundances (validated against pyteomics).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Natural terrestrial isotope abundances.

**Does not:**
- The single most probable composition, not the whole distribution.
- Labelled samples are not natural-abundance, so the answer does not apply to them.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string | **yes** |  |  | peptide, plain one-letter residues. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `composition` | any |  | element -> isotope mass number -> atom count |
| `abundance` | number or null |  | relative abundance of that composition (0-1) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "isotopic_composition",
  "arguments": {
    "sequence": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### jackhmmer

**Jackhmmer**: _Which proteins in this database are homologs of the query, including the remote ones an iterated profile finds and a single search misses?_

Iterated profile search of a protein database, as HMMER 3.4's jackhmmer runs it, on this machine: round 1 searches with a model of the query alone, and every later round rebuilds the model from the query plus every hit it included, so remote homologs a single search misses are pulled in round by round until a round adds nothing (converged) or the round limit is reached. Returns each round's counts, the last round's hits with their domains placed on the query and on the target, which hits are new or dropped, the last alignment (Stockholm), the last model (HMMER3 text) and jackhmmer's --tblout/--domtblout rows. The database is a protein FASTA in the project or `_files`, or the target proteins given in `sequences`, or both together.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- HMMER 3.4 jackhmmer defaults unless changed: -N 5, --incE 0.001, --incdomE 0.001, -E 10, --domE 10, --F1 0.02, --F2 1e-3, --F3 1e-5, BLOSUM62 with --popen 0.02 --pextend 0.4.
- E-values are scaled by the number of sequences in the database searched.

**Does not:**
- Finds homologs only among the sequences given: a protein that is not in the database cannot be found, and E-values change with its size.
- An included false positive trains the next round: iteration can drift onto an unrelated family, so late additions deserve a look.
- Time grows with the database, the query length and the family size: a few seconds for a small protein against a bacterial proteome, a minute or more for a long query from a large family. Fewer rounds is the way to shorten it.

**Validated:** against the reference implementation by 1 golden suite.

**Reads bundled data:** ecoli-queries.fasta, erwinia_carotovora.fasta

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `protein` | string |  |  |  | the query protein, one-letter codes. Empty takes the open record when it is a protein. |
| `queryName` | string |  |  |  | what to call the query in the alignment, the model and the tables. Empty uses the open record’s name, or `query` for a protein given as letters. |
| `database` | string |  |  |  | the protein FASTA to search, by file name, from the project or the `_files` sent with the call. Empty takes the one FASTA there (several are refused by name), unless `sequences` are given. |
| `sequences` | string[] |  |  |  | target proteins to search: residues, or records and sequences wired from upstream. On their own they are the whole database; with `database` named they are added to that file. Advanced. |
| `maxIterations` | number |  | `5` | ≥ 1 | jackhmmer -N: the most rounds to run. The search stops sooner when a round adds no target. |
| `incE` | number |  | `0.001` | ≥ 0 | jackhmmer --incE: include a target in the next round’s alignment when its E-value is at or below this. Stricter than hmmsearch’s 0.01, because an included false positive trains the next model. |
| `incdomE` | number |  | `0.001` | ≥ 0 | jackhmmer --incdomE: include a domain of an included target when its conditional E-value is at or below this. |
| `E` | number |  | `10` | ≥ 0 | jackhmmer -E: report targets with an E-value at or below this. |
| `domE` | number |  | `10` | ≥ 0 | jackhmmer --domE: report domains with a conditional E-value at or below this. |
| `F1` | number |  | `0.02` | 0–1 | jackhmmer --F1: the MSV filter’s P-value threshold. Advanced. |
| `F2` | number |  | `0.001` | 0–1 | jackhmmer --F2: the Viterbi filter’s P-value threshold. Advanced. |
| `F3` | number |  | `1e-05` | 0–1 | jackhmmer --F3: the Forward filter’s P-value threshold. Advanced. |
| `popen` | number |  | `0.02` | 0–0.5 | jackhmmer --popen: gap-open probability of the round-1 model built from the query alone. Advanced. |
| `pextend` | number |  | `0.4` | 0–1 | jackhmmer --pextend: gap-extend probability of the round-1 model. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | the last round’s reported targets, best first: name, description, length, evalue, bits, bias, the best domain’s E-value and bits, included, isNew, dropped, and every domain with queryFrom/queryTo (1-based, on the query), targetFrom/targetTo, envFrom/envTo, bits, iEvalue, cEvalue, accuracy, reported and included |
| `rounds` | any |  | one row per round: model length, rows of the alignment the model was built from, reported, included, new and dropped targets, rows handed forward, and the effective sequence number of a rebuilt model |
| `alignment` | string |  | the last round’s query plus included domains as Stockholm, byte for byte what jackhmmer --chkali writes; wire it to hmm_build or an alignment viewer |
| `model` | string |  | the model the last round searched with, as HMMER3 text (jackhmmer --chkhmm); wire it to hmm_search’s profile_text |
| `included` | number |  | targets included in the last round |
| `converged` | boolean |  | true when a round added no target and did not grow the alignment |
| `tblout` | string |  | jackhmmer --tblout rows for the last round, without HMMER’s # header lines |
| `domtblout` | string |  | jackhmmer --domtblout rows for the last round, without HMMER’s # header lines |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "jackhmmer",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### linkage_disequilibrium

**Linkage disequilibrium**: _How much linkage disequilibrium is there between each pair of biallelic sites, and which sites survive pruning?_

Linkage disequilibrium between every pair of biallelic sites of a call set: the dosage correlation r of Rogers and Huff (scikit-allel), or haplotype r² and D′ from the maximum-likelihood two-locus haplotype frequencies (PLINK 1.9 --r2 dprime-signed), plus LD pruning by sliding windows (scikit-allel locate_unlinked). Validated on every pair of 1000 Genomes phase 3 APOL1 sites.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Rogers and Huff's dosage correlation needs no phase; haplotype r-squared and D-prime assume the maximum-likelihood two-locus frequencies.
- Samples are from one population: structure inflates LD.

**Does not:**
- LD is a property of this sample, not of the species.
- Pruning depends on the window and threshold, which the answer states.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `vcf` | string | **yes** |  |  | the call set as VCF text (a .vcf, or a .vcf.gz already decompressed); every record's GT is read, ploidy 2. |
| `populations` | string |  |  |  | a sample table: a header row with a `sample` column and one or more grouping columns (tab-separated, as 1000 Genomes' .panel). Samples it does not list belong to no group. |
| `groupBy` | string |  | `""` |  | which column of the sample table groups the samples; empty is its first grouping column. |
| `group` | string |  | `""` |  | compute over this group's samples only; empty is every sample. |
| `estimator` | `"rogersHuff"` · `"haplotype"` |  | `"rogersHuff"` |  | rogersHuff: r between alt-allele dosages, no phasing (scikit-allel). haplotype: r² and D′ from the maximum-likelihood haplotype frequencies (PLINK 1.9). Values: rogersHuff (Rogers–Huff r (genotype dosages)), haplotype (Haplotype r² and D′ (maximum likelihood)). |
| `minMac` | number |  | `1` | ≥ 1 | keep sites where REF and the first ALT are each seen at least this many times (scikit-allel is_biallelic_01 min_mac). |
| `start` | number |  | `0` | ≥ 0 | first position (1-based) of the window; 0 is the first site. |
| `end` | number |  | `0` | ≥ 0 | last position (1-based) of the window; 0 is the last site. |
| `maxSites` | number |  | `1000` | ≥ 2 | refuse more sites than this: the pair count grows with its square. |
| `pruneSize` | number |  | `100` | ≥ 2 | LD pruning window, in sites (locate_unlinked size). |
| `pruneStep` | number |  | `20` | ≥ 1 | sites the pruning window advances (locate_unlinked step). |
| `pruneThreshold` | number |  | `0.1` | 0–1 | prune the later site of a pair whose Rogers–Huff r² exceeds this (locate_unlinked threshold). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sites` | any |  | the sites compared, in order: index into the call set, chrom, pos, ref, alt, and whether pruning kept it |
| `pairs` | any |  | condensed upper triangle, pair (i, j > i) in row order: r (rogersHuff) or [r², D′] (haplotype), null where a site is monomorphic among the samples called at both |
| `summary` | any |  | sites, pairs, mean r², pairs at r² ≥ 0.8, pruning kept, and the strongest pairs |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "linkage_disequilibrium",
  "arguments": {
    "vcf": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### load_trace

**Load trace**: _What bases, qualities and trim bounds does this Sanger trace carry?_

Read a Sanger trace (.ab1 / .scf / .ztr) from this project and hand its BASE CALLS onward as a record, with the per-base quality and the trim bounds beside them. This is what makes a sequencing read a pipeline input: verify it against a reference, align it, gate on its quality. The trace SIGNAL stays here: a record crosses a wire as bases, and a peak cannot be written as one.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The calls the instrument wrote into the file.

**Does not:**
- Reads the file's own calls; re-calling is call_bases_from_trace.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace file to read: its name (`read_F.ab1`) or its project file id. A file id is project-specific, so a template ships this unset. |
| `reverse_complement` | boolean |  | `false` |  | read it on the other strand. A reverse primer's trace is the reverse complement of the strand you are verifying, and a name ending _R is the convention for it. |
| `trim` | boolean |  | `true` |  | emit the quality-trimmed read rather than the whole call list. The bounds are the sliding-window mean-phred bounds the chromatogram panel trims by, so panel and pipeline cut at the same base. |
| `min_quality` | number |  | `20` | 0–60 | the mean phred a window must reach to be kept when trimming. Only applies when trim is true. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the read as a linear record, ready for any downstream step |
| `sequence` | string |  | its bases, trimmed when trimming is on |
| `length` | number |  | how many bases that is |
| `readQuality` | number |  | the read's own quality: the phred of its MEAN ERROR PROBABILITY, which is what seqkit's --avg-qual reports. Wire THIS into a gate to stop a bad read early |
| `expectedAccuracy` | number | % | the same number as a percentage of bases expected to be correct |
| `meanQuality` | number |  | the ARITHMETIC mean of the per-base phred, which is what FastQC plots. Always the higher of the two, because a phred score is a log of an error rate: keep it for comparison with other tools, gate on readQuality |
| `qualities` | any |  | per-base phred, parallel to the bases |
| `qualityPlot` | object or null |  | per-base phred as a plot along the read, with Q20 (1 error in 100) marked |
| `qualityPlot.x` | number[] |  |  |
| `qualityPlot.series` | object[] |  |  |
| `qualityPlot.series[].name` | string |  |  |
| `qualityPlot.series[].y` | (number or null)[] |  |  |
| `qualityPlot.xLabel` | string |  |  |
| `qualityPlot.yLabel` | string |  |  |
| `qualityPlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `qualityPlot.title` | string |  |  |
| `qualityPlot.rules` | object[] |  |  |
| `qualityPlot.rules[].y` | number |  |  |
| `qualityPlot.rules[].label` | string |  |  |
| `ambiguous` | number |  | how many calls are not A, C, G or T: the mixed positions |
| `trace` | any |  | what the FILE says about itself: format, instrument comments, call count, trim bounds. Not the signal, which cannot ride a wire |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "load_trace",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### mask_sequence

**Mask sequence**: _Which stretches of this sequence should a similarity search not seed on?_

Mask the low-complexity parts of a sequence a similarity search should not seed on, using BLAST's own three maskers: DUST for compositionally biased DNA (poly-A, simple repeats), SEG for the protein equivalent, and WindowMasker for repeats that are ordinary in composition but occur far more often than chance allows in the sequences given. Emits the soft- and hard-masked sequences and the masked intervals, so a pipeline can mask before it searches rather than explaining an empty hit table afterwards.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- DUST, SEG and WindowMasker as BLAST+ implements them, at the levels given.

**Does not:**
- Masks low-complexity and over-represented sequence; it does not identify what the sequence is.

**Not read from this result:** A transform: the sequence with the named spans masked, with nothing inferred; the Contamination panel's reading is on the screen that found them.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `masker` | `"dust"` · `"seg"` · `"windowmasker"` |  | `"dust"` |  | which masker. dust and windowmasker take DNA; seg takes protein. Values: dust (DUST · biased DNA composition), seg (SEG · biased protein composition), windowmasker (WindowMasker · over-represented DNA). |
| `sequence` | string |  |  |  | the sequence to mask. Wire a record or a sequence output, or paste it. Left empty, the open record is used. |
| `context` | string[] |  |  |  | WindowMasker only: the other sequences whose statistics define 'over-represented'. Its thresholds come from this SET, so wiring one plasmid asks whether a stretch is unusual for that plasmid, not for the organism. Only applies when masker is windowmasker. |
| `level` | number |  | `20` | 1–100 | DUST's T. Higher masks less. Only applies when masker is dust. |
| `window` | number |  | `0` | 0–256 | the scored window's width. 0 takes each masker's own default. |
| `locut` | number |  | `2.2` | 0–4.322 | SEG's K1, the trigger complexity in bits. Only applies when masker is seg. |
| `hicut` | number |  | `2.5` | 0–4.322 | SEG's K2, the extension complexity in bits. Only applies when masker is seg. |
| `hilenmin` | number |  | `0` | 0–256 | the shortest high-complexity stretch SEG will keep between two masked ones; anything shorter merges into its neighbors. seg's own default is 0, which merges nothing. Only applies when masker is seg. Advanced. |
| `maxtrim` | number |  | `100` | 0–1000 | how much shorter than the triggered window SEG's optimiser may trim a segment while looking for its lowest-entropy core. Only applies when masker is seg. Advanced. |
| `overlaps` | boolean |  | `false` |  | report every independently triggered segment instead of merging the ones that overlap. Masks the same residues; it changes the interval list, not the sequence. Only applies when masker is seg. Advanced. |
| `unit_size` | number |  | `0` | 0–16 | WindowMasker's n-mer length. 0 derives it from the length of everything given, the way the tool does. Only applies when masker is windowmasker. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `masked` | string |  | the sequence soft-masked (lower case), which is what BLAST reads as masked |
| `hardMasked` | string |  | the sequence with the masked stretches replaced by N (or X for a protein) |
| `intervals` | any |  | the masked stretches, 0-based inclusive |
| `maskedFraction` | number |  | what share of the sequence was masked, 0 to 1. Wire into a $when to refuse a query that is mostly gone |
| `provenance` | any |  | the masker, the parameters it really used, and for WindowMasker the derived thresholds and the set they came from |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "mask_sequence",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### match_part_by_sequence

**Match part by sequence**: _Which published iGEM part carries exactly these bases?_

Identify a stretch of DNA by asking the iGEM Registry which published part carries exactly those bases, and hand back that part's own description, Sequence-Ontology role, literature citation and license. The match is decided by comparing bases, never by a name, so a pipeline can label a fragment it has assembled, or check that a feature really is the part it is called.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network; exact matches only.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string | **yes** |  |  | the bases to identify · a feature’s span, an assembled fragment, a pasted oligo. |
| `name` | string |  |  |  | a name to narrow the candidates by (a feature name, or a part id like BBa_R0040). It only narrows: the bases decide the match. Leave it empty to compare every candidate of this exact length, which is slower and can be far more requests. |
| `cap` | number |  | `40` | 1–200 | most candidate sequences to fetch and compare before stopping and saying so. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `matched` | boolean |  | whether any compared part carries these exact bases |
| `part` | string |  | the best match’s registry id, exact before reverse-complement |
| `title` | string |  | the registry’s own short title for that part |
| `description` | string |  | the registry’s own prose: the half a coordinate cannot tell you |
| `strand` | string |  | `exact` when the bases agree as given, `reverse-complement` when they agree flipped |
| `role` | string |  | its Sequence-Ontology role, as the registry files it |
| `licence` | string |  | the SPDX identifier the registry states for that part |
| `page` | string |  | the registry page, so the claim can be checked without us |
| `matches` | any |  | every part that carries these bases: several may, and the registry keeps them apart |
| `coverage` | any |  | what was and was not compared: the population at this length, the candidates the narrowing produced, how many were read back, and whether the cap stopped it. A null answer is only as strong as this. |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "match_part_by_sequence",
  "arguments": {
    "sequence": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### mcdonald_kreitman_test

**McDonald Kreitman test**: _Is the ratio of amino-acid-changing to silent change the same within a species as between species, or has selection moved it?_

The McDonald-Kreitman test of neutrality on a codon alignment whose sequences are labelled by species or population. Counts amino-acid-changing and silent differences and splits them into those FIXED between the labelled groups and those POLYMORPHIC within one, then reports the 2 x 2 table, the neutrality index, the adaptive fraction α, Fisher's exact p-value and the G statistic with Williams' correction. Every codon column is reported with the codons it held and the history counted for it.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The sequences are in frame, aligned codon to codon, and homologous along their length.
- Each sequence carries the species or population it was sampled from; a group of one sequence contributes divergence but no polymorphism.
- A column where no group holds more than one codon is counted as fixed divergence, otherwise as polymorphism (which is the test's definition, and which makes it sensitive to how the groups were drawn).

**Does not:**
- It names no site: the table is the whole gene, and a single strongly selected codon is diluted by the rest.
- A codon column holding a gap or an ambiguous base is reported and left out, never counted as silent.
- Where a column holds three or more distinct codons the split into replacement and silent depends on which minimal history is chosen; one is taken (fewest amino-acid changes first) and the count is a minimum.
- No polymorphism-frequency correction: this is the original 1991 count, not an asymptotic or frequency-binned α.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequences` | string[] |  |  |  | the aligned coding sequences, gaps kept as '-': a library file of aligned records named as a whole, wired alignment rows ({ name, sequence } or { name, aligned }), or gapped sequence strings. |
| `alignment_fasta` | string |  |  |  | an aligned coding-sequence FASTA, when there is no upstream alignment to wire; every record the same length, a multiple of 3. |
| `groups` | string[] |  |  |  | the species or population each sequence belongs to, one label per sequence in the same order; groups are formed in the order the labels are first seen. |
| `group_from_name` | string |  | `"_"` |  | instead of labels: a separator, and the group is the part of each record name before its first occurrence (`_` turns Dmel_1 and Dmel_2 into Dmel). |
| `exclude_groups` | string[] |  |  |  | group labels to drop from the test entirely, sequences and all: an outgroup you do not want pooled with the rest, or a species whose sample is too small to carry polymorphism. At least two groups must remain. |
| `genetic_code_id` | number |  | `1` | 1–33 | NCBI `transl_table` id the codons are read with. |
| `alternative` | `"two.sided"` · `"less"` · `"greater"` |  | `"two.sided"` |  | which departure from neutrality Fisher's exact test is asked about. Values: two.sided (Two-sided), less (Fewer fixed replacements), greater (More fixed replacements). |
| `correct` | `"williams"` · `"none"` |  | `"williams"` |  | Williams' correction to the G statistic, which McDonald and Kreitman applied, or none. Values: williams (Williams), none (None). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `table` | any |  | the 2 x 2 table: Dn and Ds fixed between groups, Pn and Ps polymorphic within one |
| `neutralityIndex` | number or null |  | (Pn/Ps) / (Dn/Ds); below 1 is the direction adaptive protein evolution leaves |
| `alpha` | number or null |  | 1 − (Ds·Pn)/(Dn·Ps), the fraction of replacement substitutions fixed by positive selection |
| `fisherP` | number or null |  | Fisher's exact p-value on the table |
| `gP` | number or null |  | p-value of the G statistic, Williams-corrected unless told otherwise |
| `columns` | any |  | every counted codon column: its offset, the distinct codons seen, whether it was fixed, and the replacement and silent changes counted for it |
| `unreadable` | any |  | codon columns holding a gap or an ambiguous base, left out of the table |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "mcdonald_kreitman_test",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### miqe_checklist

**MIQE checklist**: _Which MIQE 2.0 items does a qPCR paper provide, and where, or why are they omitted?_

The MIQE 2.0 checklist for a qPCR paper (Bustin et al. 2025, Clin Chem 71:634, Table 1): every item in its five sections, with your answers. Each answer is Provided (yes or no) and Description/Justification: where in the article when yes, why it is omitted when no; an answer missing that is named. Returns every row, the counts and a TSV under the paper's headers. Run with no answers to read the item ids. Digital PCR has its own checklist, dMIQE 2020.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Records the author's answers; it does not check the paper.
- Digital PCR is dMIQE 2020's checklist, not this one.

**No scientific claim:** Lays the author's own answers against MIQE 2.0's published items; it computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `answers` | object |  | `{}` |  | answers by item id, e.g. {"5.8": {"provided": "yes", "description": "Results, Table 2: standard curve over five tenfold dilutions"}, "3.5": {"provided": "no", "description": "DNase-treated RNA validated DNA-free"}}. Ids run section.item over the paper's order (1 Reagent preparation · 2 Sample preparation · 3 Reverse transcription · 4 qPCR protocol · 5 Data analysis). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `rows` | any |  | one row per item, in the paper's order: section, id, item, footnotes, provided, description, and the gap footnote b would still send back |
| `answered` | number |  | items answered yes or no |
| `total` | number |  | items in the checklist |
| `incomplete` | number |  | answers without the location (yes) or reason (no) the checklist asks for |
| `tsv` | string |  | the checklist as tab-separated text under the paper's own column headers, for a journal submission |
| `notes` | any |  | the table's footnotes by letter, which qualify the items that carry them |
| `reading` | string |  | what is answered and what is still owed, generated from the answers |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "miqe_checklist",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### normalize_across_runs

**Normalize across runs**: _How much is each target changed against the controls, once several reference genes and the differences between plates are accounted for?_

Relative expression normalised to SEVERAL reference genes at once, with each gene's own amplification efficiency, over one plate or many. Every Cq becomes a quantity, is divided by the geometric mean of the reference genes in the same sample, and is scaled to the control samples; samples repeated on every plate (inter-run calibrators) remove the difference between plates. Errors are carried through every step. Returns each sample on each run, and samples seen on more than one run summarised with a confidence interval. Use relative_expression instead for one reference gene on one plate, or for significance tests.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reference genes are stable across these samples; rank_reference_genes is what tests that.
- Calibrators are the same material on every run.

**Does not:**
- The interval over runs describes the runs given, and with two of them it is very wide.
- The controls set the scale, and their own error is not added to every ratio.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `cq_table` | string | **yes** |  |  | a header row, then one row per replicate: `Sample`, optionally `Run` (or `Plate`), and one Cq column per gene. An empty cell or `NA` is a reaction with no Cq. |
| `reference_genes` | string | **yes** |  |  | the reference genes, separated by commas, spelled as the gene columns are. Two or three stable ones are the accepted minimum. |
| `control_samples` | string | **yes** |  |  | the samples the result is scaled to, separated by commas; their geometric mean becomes 1. |
| `calibrators` | string |  | `""` |  | samples measured on EVERY run, separated by commas, which remove the difference between runs. Leave empty for a single run. |
| `efficiencies` | string |  | `""` |  | one line per gene, `gene, factor, error`: 2 is perfect doubling and 1.9 is 90%. The error is optional. A gene left out is taken to double. |
| `scale` | `"perRun"` · `"allRuns"` |  | `"perRun"` |  | whether each run is scaled to its own controls, or every run to all the controls together. The second needs calibrators. Values: perRun (Controls of the same run), allRuns (Controls of every run together). Advanced. |
| `calibrator_error` | boolean |  | `true` |  | carry the calibration factor's own error into the result. Off treats that factor as exact. Advanced. |
| `conf_level` | number |  | `0.95` | 0.5–0.9999 | confidence level for the interval over runs. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `rows` | any |  | one row per run, sample and gene: the quantity, the normalised quantity, the calibrated one and the value relative to the controls, each with its standard error |
| `biological` | any |  | samples seen on more than one run: the geometric mean over the runs and its confidence interval |
| `factors` | any |  | the normalisation factor of each sample on each run |
| `calibration` | any |  | the calibration factor of each gene on each run; empty without calibrators |
| `csv` | string |  | every quantity as CSV |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "normalize_across_runs",
  "arguments": {
    "cq_table": "<string>",
    "reference_genes": "<string>",
    "control_samples": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### normalize_cytof_beads

**Normalize cytof beads**: _How much did the instrument's sensitivity drift over these acquisitions, and what are the counts with that drift taken out?_

CATALYST normCytof bead normalization of mass cytometry acquisitions in the project, together: the beads found in every file (positive on each bead channel of the kit, negative on DNA Ir191/Ir193, by debarcoding with an estimated cutoff, then trimmed to within a number of MADs of each channel's median), each bead channel smoothed by a running median over acquisition time, each bead's least-squares slope to the baseline (the beads' mean counts) interpolated over time, and every event's counts multiplied by its slope. Per file the events, beads and removed events; the slopes; the baseline.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Every acquisition was run with the same bead kit spiked in, so the beads are a constant signal over time.
- The files are acquisitions of one panel, normalized to one baseline.

**Does not:**
- Writing the normalized files is done from the panel; this door returns the beads, slopes and baseline.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `samples` | string |  | `""` |  | the acquisitions normalized together, by name or id, comma-separated; empty for every FCS file in the project. |
| `kit` | `"dvs"` · `"beta"` |  | `"dvs"` |  | the bead kit: EQ four-element beads (Ce140, Eu151, Eu153, Ho165, Lu175) or beta beads. Values: dvs (EQ four-element), beta (beta). |
| `k` | number |  | `500` | ≥ 1 | the running median's window in beads (made odd, capped at the bead count). |
| `trim` | number |  | `5` | ≥ 0 | beads further than this many MADs from their channel's median are not used. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `files` | any |  | per acquisition: its events, the beads found in it and the events removed with them |
| `baseline` | any |  | per bead channel, the beads' mean counts every acquisition was normalized to |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "normalize_cytof_beads",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### normalize_flow_cytometry_batch

**Normalize flow cytometry batch**: _Do the same populations sit at the same place on each channel across these samples, and if not, by how much must each be moved?_

flowStats gaussNorm batch normalization over project FCS files: per channel, each sample's density peaks (landmarks) are found, scored by sharpness and height, matched to base landmarks (the median of each landmark class across samples), and the sample's values shifted so its landmarks land on them, each shift spread by a Gaussian around its peak; values read as flowCore reads them (linear, uncompensated) or their log10, and events at a channel's instrument range left raw. Per channel the base landmarks; per sample the landmarks moved and its confidence.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Every sample shows the same populations as density peaks on each normalized channel; gaussNorm moves peaks, it cannot tell a missing population from a shifted one.

**Does not:**
- The normalized files are written to the project from the panel only; this door returns the landmarks and confidence.
- Values are not compensated first, as flowStats runs on the frames flowCore reads.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `samples` | string |  | `""` |  | the FCS files to normalize together, by name or id, comma-separated; empty for every FCS file in the project. |
| `channels` | string |  | `""` |  | the channels to normalize, comma-separated PnN; empty for every channel but scatter and time. |
| `max_lms` | number |  | `2` | 0–4 | flowStats max.lms: landmarks moved per channel; 0 leaves a channel as it is. |
| `landmark_scale` | `"log10"` · `"linear"` |  | `"log10"` |  | the values peaks are found on: flowCore's linear values, or their log10 (every value must be above 0). Values: log10 (log10), linear (linear). |
| `peak_density_thr` | number |  | `0.05` | 0–1 | a peak lower than this share of the highest peak scores 0 (flowStats peak.density.thr). |
| `peak_distance_thr` | number |  | `0.05` | 0–1 | of two peaks closer than this share of the range, only the better scored is kept (flowStats peak.distance.thr). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `base_landmarks` | any |  | per channel, the base landmarks every sample was moved to |
| `shifts` | any |  | per channel and sample, each landmark found and the base landmark it was moved to |
| `confidence` | any |  | per sample, flowStats' confidence (1 down to 0.6^k as its landmarks sit far from the others') |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "normalize_flow_cytometry_batch",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### normalize_flow_cytometry_cytonorm

**Normalize flow cytometry CytoNorm**: _How must each batch be moved so that its control sample matches the others, and what does that do to the samples of that batch?_

CytoNorm batch normalization learned from controls (a reference sample run in every batch): the controls' cells, on arcsinh(x / cofactor), build a FlowSOM map grouped into metaclusters; in each metacluster each batch's control quantiles are mapped onto a goal (the mean of the batches, or one batch) by a monotone Fritsch-Carlson spline, and every file of that batch is moved by its batch's spline in each cell's metacluster, then taken back by sinh. A sample sheet names each file's batch and role (control, sample or both). Per metacluster the control cells per batch and the batches left unnormalized; per normalized file and channel the median before and after.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- The controls are the same biological sample in every batch, so every difference between them is batch effect.
- Each metacluster holds the same cell type in every batch; a batch with 50 cells or fewer in a metacluster is left as it is there.

**Does not:**
- The normalized files are written to the project from the panel only; this door returns the model summary and the medians.
- Linear float data ($PnE 0,0), as mass and spectral cytometers write; log-amplified files are refused.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `samples` | string |  | `""` |  | the FCS files, by name or id, comma-separated; empty for every FCS file in the project (each must be named in the sample sheet). |
| `sample_sheet` | string | **yes** |  |  | a CSV in the project whose first column, headed sample, names each FCS file, with a batch column and a role column. |
| `batch_column` | string |  | `"batch"` |  | the sample sheet's column naming each file's batch. |
| `role_column` | string |  | `"role"` |  | the sample sheet's column whose value is control (trains), sample (is normalized) or both. |
| `channels` | string |  | `""` |  | the channels to normalize, comma-separated PnN; empty for every channel but scatter, time and event length. |
| `arcsinh_cofactor` | number |  | `5` | ≥ 0.01 | the arcsinh cofactor (5 for mass cytometry). |
| `n_quantiles` | number |  | `99` | 2–999 | nQ: quantiles at i / (nQ + 1) per spline. |
| `grid_x` | number |  | `15` | 2–30 | FlowSOM map width (xdim). |
| `grid_y` | number |  | `15` | 2–30 | FlowSOM map height (ydim). |
| `n_metaclusters` | number |  | `10` | 2–40 | FlowSOM nClus: the cell groups normalized separately. |
| `n_cells` | number |  | `1000000` | ≥ 100 | nCells: control events the map is built on, an equal share per file. |
| `scale_markers` | boolean |  | `false` |  | scale each channel before clustering. |
| `goal` | string |  | `"mean"` |  | 'mean' for the mean of the batches, or one batch label. |
| `map_seed` | number |  | `1` | ≥ 0 | R's set.seed for the map. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `metaclusters` | any |  | per metacluster, the control cells per batch and the batches left as they are, with the reason |
| `medians` | any |  | per channel and normalized file, the median before and after (linear units) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "normalize_flow_cytometry_cytonorm",
  "arguments": {
    "sample_sheet": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### rank_reference_genes

**Rank reference genes**: _Which candidate reference genes are most stable on this plate, by geNorm, NormFinder, BestKeeper, comparative delta-Ct and their consensus?_

Which candidate reference gene is actually stable, ranked by all four published algorithms at once plus the RefFinder consensus: geNorm (pairwise variation M), NormFinder (intra/inter-group variance), BestKeeper (SD of raw Cq and correlation to the index) and the comparative delta-Ct method. They disagree on real plates, which is the point of running them side by side; the consensus is the geometric mean of the four ranks. Also returns geNorm's pairwise variation V(n/n+1), whose 0.15 cutoff is what says HOW MANY genes to normalise to.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Every candidate was measured on the same samples.
- NormFinder's group structure is the experiment's groups when the grouped arm is chosen.

**Does not:**
- The four algorithms disagree on real plates; the consensus is a geometric mean of ranks, not a fifth measurement.
- A ranking always has a most stable gene; it does not say any gene is stable enough.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `cq_table` | string | **yes** |  |  | the long-format table: `Target,Sample,Cq`, one row per measurement. A fourth `Group` column is optional and is what unlocks NormFinder's GROUPED arm; without it NormFinder answers a different question and the result says so. |
| `normfinder_arm` | `"auto"` · `"ungrouped"` |  | `"auto"` |  | which NormFinder to run. `auto` uses the grouped model when the table has a Group column and the ungrouped one when it does not; `ungrouped` forces the variance-only estimate even on a grouped table. They answer DIFFERENT questions (grouped separates intra- from inter-group variation, ungrouped cannot) so this is a choice, not a fallback. Values: auto (Auto (grouped when the table says so)), ungrouped (Ungrouped (force)). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `ranking` | any |  | the consensus ranking, most stable first, with every algorithm's own rank beside it |
| `mostStable` | string |  | the consensus winner, named |
| `perMethod` | any |  | each algorithm's own order and 1-based ranks, so a consensus can be read back to the four opinions behind it |
| `genormM` | any |  | geNorm's stepwise elimination: the M value of every target at every step |
| `pairwiseV` | any |  | V(n/n+1), the pairwise variation that answers how many reference genes are enough. Below 0.15 an extra gene is not worth it (Vandesompele 2002) |
| `recommendedCount` | number |  | the smallest n whose V(n/n+1) falls under 0.15, or 0 when none does. A 0 means this plate does not support the usual answer, not that the run failed |
| `grouped` | string |  | whether NormFinder ran its grouped arm, and why not when it did not |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "rank_reference_genes",
  "arguments": {
    "cq_table": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### read_eds_run

**Read eds run**: _What run, plate, dyes and amplification curves does this QuantStudio .eds hold?_

Read an Applied Biosystems / Thermo QuantStudio `.eds` experiment: what the run holds (its name, plate, dyes, collection points and stages) and, on request, the amplification curves as a cycle × well table ready for call_cq. read_rdml_run reads the other instrument format; an `.eds` is not an RDML document in another spelling, so it has its own reader. Nothing is sent anywhere.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The archive is a QuantStudio `.eds` as qslib reads it (both the 1.x and 2.x layouts).

**Does not:**
- Reads what the instrument wrote: a run still in progress carries fewer collection points than its programme, and says so rather than padding them.
- Which dye is the passive reference is a fact about the assay, not the file, so it is a parameter and is never guessed.

**Not read from this result:** A reader: the run as the archive records it, with nothing inferred. The readings belong to the tools that analyze the curves it hands on (call_cq, bootstrap_cq).

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `file` | string |  |  |  | the `.eds` to read, by name, from the project or the `_files` sent with the call. Empty reads the only one there. |
| `curves` | boolean |  | `false` |  | also return the amplification curves as a cycle × well table (tab-separated), which is what call_cq takes as its `table`. |
| `dye` | string |  |  |  | the reporter dye the curves are read from. Empty takes the run's first dye, and the answer says which. Only applies when curves is true. |
| `passive_reference` | string |  |  |  | the dye to normalize against, giving Rn (reporter ÷ passive). Empty emits the raw reporter signal and says so: picking ROX silently would be a normalization nobody chose. Only applies when curves is true. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | any |  | the run as the archive states it: name, specVersion, plate, wells, collection points, dyes and the stages they came from |
| `dyes` | any |  | the dyes this run carries, in the archive’s order |
| `wells` | number |  | wells the archive holds readings for |
| `points` | number |  | collection points: the cycles, which is what a curve has to be fitted over |
| `table` | string |  | the amplification curves as a tab-separated cycle × well table, when `curves` is on (empty otherwise). Wire it into call_cq |
| `normalization` | string |  | what the table carries: the reporter's raw signal, or Rn against the named passive reference. Empty when `curves` is off, since there is no table |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_eds_run",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### read_mgf

**Read MGF**: _What spectra does this MGF file hold?_

Read the MS/MS spectra of a Mascot Generic Format (MGF) file: each spectrum's title, precursor m/z, precursor intensity, declared charge states and peak list, interpreted as pyteomics reads MGF (validated on every spectrum of PXD000001). A spectrum it returns is what score_spectrum takes as mz, intensity and precursorCharge.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The file is MGF as pyteomics reads it.

**Does not:**
- Reads what the file says, including a declared charge that may be wrong.

**Not read from this result:** A reader: the spectra as the MGF file writes them, with nothing inferred; the Mass spec panel's readings are on the tools that score them.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the MGF file's contents. |
| `title` | string |  |  |  | return only the spectrum with this title; empty returns every spectrum. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `spectra` | any |  | one row per spectrum: title, precursorMz, precursorIntensity, charges, mz, intensity |
| `count` | number or null |  | spectra returned |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_mgf",
  "arguments": {
    "text": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### read_mzml

**Read mzML**: _What spectra, precursors and acquisition metadata does this mzML run hold?_

Read the spectra of a PSI mzML run file: each spectrum's native id, MS level, centroid or profile, scan start time and unit, base peak, total ion current, precursor (selected ion m/z, charge, intensity, isolation window) and peak arrays, interpreted as pyteomics reads mzML (validated on every spectrum of three real runs). An MS/MS spectrum it returns is what score_spectrum takes as mz, intensity and precursorCharge.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The file is PSI mzML as pyteomics reads it.

**Does not:**
- Reads the run; it does not centroid, filter or recalibrate it.

**Not read from this result:** A reader: the spectra as the mzML file writes them, with nothing inferred; the Mass spec panel's readings are on the tools that score them.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the mzML file's contents. |
| `id` | string |  |  |  | return only the spectrum with this native id; empty returns every spectrum. |
| `msLevel` | number |  | `0` |  | return only spectra at this MS level (0 returns every level). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `spectra` | any |  | one row per spectrum: id, msLevel, scanStartTime, precursors, mz, intensity |
| `count` | number or null |  | spectra returned |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_mzml",
  "arguments": {
    "text": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### read_structure

**Read structure**: _What is in this structure file: chains, sequences, ligands, solvent, disulfides, modified residues, B-factors, cell, resolution and experiment?_

Read a structure file (PDB, PDBx/mmCIF, or a core CIF small-molecule crystal structure) and report what is in it: the chains and what kind each is, their sequences, the ligands and ordered solvent, the disulfides, the residues the depositor declared modified, the temperature-factor range, the unit cell and space group, the resolution and the experiment. Use it to answer what a structure IS before deciding what to do with it, or to pull a chain's sequence out of a structure so it can be aligned, back-translated or ordered. Reading only: it never writes a structure file and never applies symmetry, so every count it reports is a count of what the file actually holds; for a core CIF that is the asymmetric unit, not the whole cell.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The file is PDB, PDBx/mmCIF or core CIF as deposited.

**Does not:**
- Reports what the depositor wrote, including declarations that may be wrong.
- Reading only: no geometry validation or refinement.

**Not read from this result:** A reader: the structure file's chains, residues and coordinates as written, with nothing inferred.

**Validated:** against the reference implementation by 4 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the coordinate file's contents · a PDB flat file, a PDBx/mmCIF, or a core CIF; the format is read from the bytes, not from a name, because .cif is shared by two unrelated dictionaries. |
| `model` | number |  | `1` | ≥ 1 | which model of an ensemble to describe, 1-based. An NMR entry holds many complete conformers and they are alternatives rather than parts, so the counts always describe ONE of them. The upper bound is the FILE's, so it is not declared here: an out-of-range model is refused by name, with the range that exists. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `format` | string |  | which reader actually ran: `pdb`, `mmcif`, or `smallcif` for a core CIF (small-molecule crystallography, which shares the .cif extension with mmCIF and is a different dictionary) |
| `dialect` | string |  | the same answer in words, for a reply to quote |
| `id` | string |  | the 4-character entry id the file declares about itself, empty when it declares none |
| `title` | string |  | the entry's own title line |
| `hasPolymer` | boolean |  | whether any chain is a polymer. False for a core CIF and for a coordinate set holding only a ligand: where `chains`, `residues` and `sequences` describe a wrapper rather than a molecule, and `atoms` is a count of symmetry-independent SITES |
| `formula` | string |  | the empirical formula the file STATES about itself (`_chemical_formula_sum`), empty when it states none. For a crystal structure it describes the contents of the CELL, so it can name more atoms than the sites listed |
| `method` | string |  | the experimental technique(s) · genuinely more than one for a neutron/X-ray structure |
| `resolution` | number | Å | diffraction limit in angstroms. 0 means the entry states NONE (an NMR determination has no resolution): read `hasResolution` rather than treating 0 as sub-angstrom |
| `hasResolution` | boolean |  | whether the entry states a resolution at all |
| `models` | number |  | conformers in the file; more than one means an ensemble |
| `chains` | any |  | one row per chain: id, polymer kind, residue and atom counts, the author numbering range, and the observed one-letter sequence |
| `sequences` | any |  | the CONSTRUCT sequence per chain as the file declares it (SEQRES / _entity_poly), which includes residues that were never resolved |
| `atoms` | number |  | atoms in the model described |
| `residues` | number |  | residues in the model described, solvent included |
| `waters` | number |  | ordered solvent molecules, counted separately from ligands |
| `ligands` | any |  | non-water heteroatom components with how many copies of each: the ions, cofactors and bound compounds |
| `disulfides` | number |  | disulfide bonds the file annotates |
| `modified` | any |  | modified residues with the standard residue each stands in for, from the file's own MODRES / _pdbx_struct_mod_residue: the only authoritative source for what a component like MSE IS |
| `helices` | number |  | helices the DEPOSITOR annotated (not a calculation over the coordinates) |
| `strands` | number |  | strands the depositor annotated |
| `bFactor` | any |  | min, max and mean isotropic B over every atom, or null when the file states none |
| `extent` | number | Å | the longest side of the bounding box in angstroms: whether this will fit a pore, a groove or a box |
| `cell` | any |  | unit cell and space group, absent for a determination with no crystal |
| `warnings` | any |  | lines the reader could not parse, named rather than dropped |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_structure",
  "arguments": {
    "text": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### record_composition

**Record composition**: _What is this record made of: molecular weight under its own topology, GC and AT, how unpredictable its residues are, and the per-symbol census?_

What the subject record is MADE OF: molecular weight under its own topology and strand count, GC and AT over the resolved bases, the Shannon entropy of its composition in bits beside the most it could have reached (one measure of sequence complexity, of the composition and not of the order), and the per-symbol census with the ambiguity codes broken out. The nucleic-acid counterpart of `protein_properties`, and the same derivation the editor's Properties panel, its inspector and the alignment inspector all draw (Biopython's mass model; ProtParam for a protein subject; entropy as scipy.stats.entropy and scikit-bio report it).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Weight uses the record's topology and strand count; ambiguity codes are broken out rather than resolved.
- Entropy is taken over the standard symbols only, the same denominator as GC, so an N lowers it by not being a base rather than by being a fifth class.

**Does not:**
- Composition only: it says nothing about what the sequence does.
- Entropy is of the WHOLE record's composition, order ignored: a sequence and its shuffle score the same, and a local low-complexity stretch is invisible to it. Windowed low-complexity is `mask_sequence` (DUST) and `find_repeats`'s SEG.
- A weight over ambiguous bases is reported as a range or excluded, never silently averaged.

**Not read from this result:** The answer is the record's computed composition (weight, GC and AT, the per-symbol census), which the outputs carry; the Properties panel shows them as readouts and writes no reading over them.

**Validated:** against the reference implementation by 4 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `doubleStranded` | boolean |  |  |  | weigh BOTH strands (a plasmid or any dsDNA record) rather than the one strand written in the file (an oligo, an RNA, an alignment row). The two answers differ by about a factor of two, which is why it is a parameter and not a guess. Defaults to true, or false when the record is RNA (U and no T), which is also weighed with RNA residue masses. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `molecularWeight` | number |  | molecular weight · g/mol for a nucleic acid under `doubleStranded` and the record's own topology, Da for a protein |
| `strands` | number |  | how many strands the mass was taken over: 2, 1, or 0 for a protein where the question does not arise |
| `gcPercent` | number or null | % | percent G+C over the RESOLVED A/C/G/T bases (`standardCount`), which is Biopython's gc_fraction default (ambiguous="remove"): not over the full length, so it complements `atPercent` exactly. Null for a protein |
| `atPercent` | number or null | % | percent A+T over the same denominator. Null for a protein |
| `length` | number |  | symbols in the record, non-standard ones included |
| `standardCount` | number |  | how many of `length` are standard: the denominator every share here is over |
| `shannonEntropyBits` | number or null | bits | Shannon entropy of the composition over the standard symbols: how unpredictable the next residue is. 2.0 for an even ACGT sequence, 0 for a homopolymer. Null when nothing standard was counted, because a record with no resolved residues has no distribution |
| `maxEntropyBits` | number or null | bits | log2 of the symbols actually present: the ceiling `shannonEntropyBits` is read against, so an entropy near it means an even composition |
| `composition` | any |  | one row per standard symbol: code, label, count, and its percent of `standardCount` |
| `nonStandard` | any |  | the symbols the alphabet does not define (Ns, IUPAC ambiguity codes, gaps) with counts and NO share, because they are excluded from the denominator |
| `isoelectricPoint` | number or null |  | protein subjects only (ProtParam, Bjellqvist); null otherwise |
| `extinction` | any |  | protein subjects only: e280 under both cystine conventions; null otherwise |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "record_composition",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### relative_expression

**Relative expression**: _How much does a gene's expression change between groups, by delta-delta-Ct, delta-Ct or the standard-curve model, with a significance test on request?_

Relative gene expression from a Ct table, by all THREE models the Analyze panel offers: delta-delta-Ct (normalised to a reference gene AND calibrated to a reference group), delta-Ct (calibrated to a reference group only), and the two-step standard-curve model, which fits each gene's own dilution series and converts Ct to amount before taking the ratio. Reproduces the `pcr` package's `pcr_ddct`/`pcr_dct`/`pcr_curve`, including its separate-tube and same-tube estimators, which differ in WHEN the subtraction happens and are not a display option. A significance test runs beside the model on request - Welch t-test, the equivalent linear model, the Wilcoxon rank-sum test with R's own exactness rule, or a design-matrix lm for designs the two-group form cannot express - and delta-delta-Ct's equal-efficiency assumption can be checked in the same run.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- delta-delta-Ct assumes the target and reference genes amplify with equal efficiency; the run can check it.
- The reference gene is stable across the groups compared.

**Does not:**
- A fold change is relative to the calibrator group; it is not an absolute quantity.
- The separate-tube and same-tube estimators differ in when the subtraction happens and give different answers by design.

**Validated:** against the reference implementation by 5 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `ct_table` | string | **yes** |  |  | the Ct table: a header row of gene names, then one row per sample. Tab- or comma-separated, the same table the Analyze tab takes. |
| `groups` | string | **yes** |  |  | the group each sample belongs to, one per line, in the same order as the Ct rows (e.g. six lines of `control` then six of `treated`). |
| `reference_gene` | string |  |  |  | the gene expression is normalised to. Required for delta-delta-Ct and for the standard-curve model; ignored by delta-Ct, which normalises to a group only. Only applies when model is delta_delta_ct or relative_curve. |
| `reference_group` | string | **yes** |  |  | the group everything is calibrated against: the untreated / time-zero / wild-type arm. |
| `model` | `"delta_delta_ct"` · `"delta_ct"` · `"relative_curve"` |  | `"delta_delta_ct"` |  | which model. `delta_delta_ct` and `relative_curve` need a reference gene, `delta_ct` does not; `relative_curve` additionally needs `standard_ct_table` and `amounts`, because it fits a real dilution series rather than assuming efficiency. Values: delta_delta_ct (Delta-delta-Ct (normalised + calibrated)), delta_ct (Delta-Ct (calibrated only)), relative_curve (Standard curve (fitted amounts)). |
| `tube` | `"separate_tube"` · `"same_tube"` |  | `"separate_tube"` |  | `separate_tube`: target and reference amplified in different wells, errors independent. `same_tube`: multiplexed in one well, subtracted per well before averaging. Advanced. |
| `standard_ct_table` | string |  |  |  | the SERIAL-DILUTION Ct table the standard curve is fitted to - a second plate, not the sample one. Required by `relative_curve`, and by `assess_efficiency` on any model. Advanced. |
| `amounts` | string |  |  |  | the input amount of each dilution row, one per row of `standard_ct_table`, whitespace- or comma-separated. The fit is against log10 of these, so every value must be positive. Advanced. |
| `assess_efficiency` | boolean |  | `false` |  | run `pcr_assess(method = 'efficiency')` beside delta-delta-Ct: delta-Ct against the reference gene regressed on log10 amount, per gene. This is how the model's equal-efficiency assumption is CHECKED rather than assumed - a slope far from zero says delta-delta-Ct is the wrong model for this plate. Needs `standard_ct_table` and `amounts`. Advanced. |
| `sig_test` | `"none"` · `"t.test"` · `"lm"` · `"wilcox.test"` · `"lm.design"` |  | `"none"` |  | which significance test runs beside the model. `t.test` is Welch's two-sample test on the normalised values; `lm` is the equivalent linear model, which reports the same p with a confidence interval; `wilcox.test` is the rank-sum test, for plates too small or too skewed to assume normality; `lm.design` fits `lm(norm ~ model_matrix + 0)` for designs the two-group form cannot express, and is reported through `design` rather than the test table. Values: none (None), t.test (Welch t-test), lm (Linear model (two-group)), wilcox.test (Wilcoxon rank-sum), lm.design (Design-matrix linear model). Advanced. |
| `wilcox_alternative` | `"two.sided"` · `"less"` · `"greater"` |  | `"two.sided"` |  | the Wilcoxon alternative hypothesis. Values: two.sided (Two-sided), less (Less (shift < 0)), greater (Greater (shift > 0)). Only applies when sig_test is wilcox.test. Advanced. |
| `wilcox_exact` | `"auto"` · `"exact"` · `"normal"` |  | `"auto"` |  | which Wilcoxon null distribution. `auto` applies R's own rule (exact while both groups are under 50 and there are no ties); `exact` forces the exact distribution, which is costly on large groups; `normal` forces the approximation. Values: auto (Auto (exact if both groups < 50)), exact (Exact conditional), normal (Normal approximation). Only applies when sig_test is wilcox.test. Advanced. |
| `wilcox_correct` | `"none"` · `"continuity"` · `"1"` · `"2"` · `"3"` |  | `"continuity"` |  | tail refinement for the Wilcoxon normal approximation: `none`, R's `continuity` correction, or 1-3 Edgeworth terms. Ignored when the exact distribution is used. Values: none (None), continuity (Continuity), 1 (Continuity + Edgeworth 1), 2 (Continuity + Edgeworth 2), 3 (Continuity + Edgeworth 3). Only applies when sig_test is wilcox.test. Advanced. |
| `wilcox_conf_level` | number |  | `0.95` | 0.5–0.9999 | confidence level for the Wilcoxon location-shift interval. Only applies when sig_test is wilcox.test. Advanced. |
| `lm_formula` | string |  | `"~ group"` |  | the design formula for `lm.design`, in R's own notation (`~ group`, `~ group + dose`, `~ group * run`). `group` is always available from `groups` with no paste at all. Only applies when sig_test is lm.design. Advanced. |
| `lm_variables` | string |  |  |  | extra design variables for `lm.design`: a header row of variable names, then one row per sample in the Ct table's order. A column whose every value parses as a number is a covariate, otherwise a factor - the same distinction R makes. Leave empty to model on `group` alone. Only applies when sig_test is lm.design. Advanced. |
| `lm_mode` | `"subtract"` · `"divide"` |  | `"subtract"` |  | how `lm.design` normalises the target against the reference gene before fitting: `subtract` the reference Ct (the delta-Ct scale), or `divide` by it. Values: subtract (Subtract (ΔCt = target − reference)), divide (Divide (target ÷ reference)). Only applies when sig_test is lm.design. Advanced. |
| `lm_conf_level` | number |  | `0.95` | 0.5–0.9999 | confidence level for the `lm.design` coefficient intervals. Only applies when sig_test is lm.design. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `rows` | any |  | one row per group x gene: the normalised and calibrated delta-Ct (or fitted amount ratio), the fold change and its bounds |
| `count` | number |  | how many rows the model produced |
| `model` | string |  | the model that produced them |
| `genes` | any |  | the genes measured, reference gene excluded under delta-delta-Ct |
| `groups` | any |  | the groups, in the order the rows use |
| `test` | any |  | the significance test beside the model - one row per gene, with the statistic, p value and interval - or null when none was asked for |
| `design` | any |  | the design-matrix linear model: the formula, the columns it built, and per gene a coefficient table WITH the fit diagnostics. Null unless `sig_test` is `lm.design` |
| `trend` | any |  | the per-gene standard curve (intercept, slope, R-squared) the `relative_curve` model consumed, or null |
| `standardPoints` | any |  | the dilution observations behind that curve, with fitted values and residuals - a standard curve is judged by whether a dilution sits off the line, not by R-squared |
| `efficiency` | any |  | the equal-efficiency check: delta-Ct regressed on log10 amount per gene. A slope far from zero says delta-delta-Ct is the wrong model here. Null unless `assess_efficiency` ran |
| `referenceGene` | string or null |  | the gene every target was normalised to under delta-delta-Ct; null for the models that use none |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "relative_expression",
  "arguments": {
    "ct_table": "<string>",
    "groups": "<string>",
    "reference_group": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### reverse_complement

**Reverse complement**: _What is the reverse complement of this sequence, with its annotations carried over?_

Reverse-complement the subject sequence. Emits a NEW record, so downstream nodes (map, digest, gel, ORF) run on the revcomp rather than the original.

<sub>returns new records · runs locally on the engine</sub>

**Assumes:**
- IUPAC complementation, including the ambiguity codes.

**Does not:**
- Feature strands and coordinates flip with the sequence; qualifiers are not reinterpreted.

**Not read from this result:** A transform: the same molecule written on the other strand, with nothing inferred.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

_No arguments beyond the shared `_subject` and `_files`._

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the reverse-complemented record |
| `sequence` | string |  | reverse complement 5'→3' |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "reverse_complement",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### scan_g_quadruplexes

**Scan g quadruplexes**: _Where can one strand of this sequence fold into a G-quadruplex, how good is each candidate, and which gene does it sit by?_

Find G-quadruplex-forming sequences in DNA or RNA: four G-runs that can stack into tetrads, with bulges and mismatches allowed. Each candidate is scored by pqsfinder's model (tetrads stacked, less penalties for defects and loop length), read again by G4Hunter's G-richness and G-skew, and placed against the record's genes: inside one or upstream of its start, on the coding or the template strand. Use it for promoter and telomere quadruplexes, for RNA G4s in a UTR, or for a G-rich stretch that stalls a polymerase. The score is the model's own unit, not an energy, and says a stretch can fold, not that it does.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- pqsfinder's published scoring, whose defaults were trained on the human G4-seq map.
- G4Hunter's published per-base propensity and window average.

**Does not:**
- Intramolecular quadruplexes only: two- and four-stranded ones are not found.
- The score ranks candidates and is not a folding energy or a probability.
- A circular record is read as a line, so a candidate across its origin is missed.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA or RNA to scan - leave unset to use the open record. |
| `region_start` | number |  |  | ≥ 0 | 0-based inclusive start of the region to scan. Unset = the whole sequence; pass the selection's start to scope to it. Advanced. |
| `region_end` | number |  |  | ≥ 0 | 0-based inclusive end. Unset = the whole sequence. Advanced. |
| `strands` | `"both"` · `"forward"` · `"reverse"` |  | `"both"` |  | which strand may carry the G-runs. A C-rich stretch of the forward strand is a candidate on the reverse. |
| `min_score` | number |  | `47` | 1–400 | least pqsfinder score reported. 47 is the program's default; its documentation names 52 as the best balance on G4-seq data. |
| `max_defects` | number |  | `3` | 0–3 | most runs that may carry a bulge or a mismatch. 0 asks for four perfect G-runs. |
| `loop_max` | number |  | `30` | 0–50 | longest loop between two runs. 7 is the classical G3+N1-7 pattern's limit. |
| `run_min` | number |  | `2` | 2–11 | shortest G-run. 3 drops the two-tetrad candidates. |
| `g4hunter_threshold` | number |  | `1.5` | 1–4 | G4Hunter window mean a region must exceed. 1.2 finds more, 1.5 and above is stricter. |
| `max_length` | number |  | `50` | 10–150 | most bases from the first run to the last. Advanced. |
| `run_max` | number |  | `11` | 2–30 | longest run, bulge included. Advanced. |
| `loop_min` | number |  | `0` | 0–30 | shortest loop. At 0, one loop of the three may be empty. Advanced. |
| `max_bulges` | number |  | `3` | 0–3 | most runs that may carry a bulge. Advanced. |
| `max_mismatches` | number |  | `3` | 0–3 | most runs that may carry a mismatch. Advanced. |
| `overlapping` | boolean |  | `false` |  | list every overlapping candidate instead of the best of each cluster. Takes at most 5,000 bases. Advanced. |
| `deep` | boolean |  | `false` |  | examine every candidate, which also draws how many cover each base and the best score covering it. Takes at most 5,000 bases. Advanced. |
| `tetrad_bonus` | number |  | `40` | 1–200 | score for each stack between two tetrads. Advanced. |
| `mismatch_penalty` | number |  | `28` | 0–200 | score lost per mismatched run. Advanced. |
| `bulge_penalty` | number |  | `20` | 0–200 | score lost per bulged run. Advanced. |
| `bulge_length_factor` | number |  | `0.2` | 0–20 | factor of the bulge-length penalty. Advanced. |
| `bulge_length_exponent` | number |  | `1` | 0–5 | exponent of the bulge-length penalty. Advanced. |
| `loop_mean_factor` | number |  | `6.6` | 0–50 | factor of the mean-loop-length penalty. Advanced. |
| `loop_mean_exponent` | number |  | `0.8` | 0–5 | exponent of the mean-loop-length penalty. Advanced. |
| `g4hunter_window` | number |  | `25` | 10–50 | bases G4Hunter averages over. Advanced. |
| `upstream_window` | number |  | `1000` | 0–100000 | how many bases before a gene's start count as upstream of it. Advanced. |
| `max_results` | number |  | `500` | 1–5000 | how many candidates to return, best score first. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `quadruplexes` | any |  | the candidates, best score first: 0-based inclusive position on the sequence, strand, score, tetrads, bulged and mismatched runs, run and loop lengths, bases, G4Hunter mean, whether a G4Hunter region supports it, and the gene it lies in or upstream of |
| `count` | number |  | how many candidates were found, before `max_results` |
| `strongest` | any |  | the best-scoring candidate, or null when none cleared the minimum score |
| `strongestScore` | number or null |  | that candidate's score, for a threshold downstream. null when there is none |
| `g4HunterRegions` | any |  | G4Hunter's regions in sequence order: 0-based inclusive position, strand, mean score, most extreme window, and whether a candidate above overlaps it |
| `record` | object or null |  | the open record with every returned candidate written on as a misc_structure feature, what the panel's Annotate writes. Empty when none was found or when a sequence was given instead |
| `scorePlot` | object or null |  | the best score covering each base and how many candidates cover it (1-based positions). Only when `deep` or `overlapping` is on |
| `scorePlot.x` | number[] |  |  |
| `scorePlot.series` | object[] |  |  |
| `scorePlot.series[].name` | string |  |  |
| `scorePlot.series[].y` | (number or null)[] |  |  |
| `scorePlot.xLabel` | string |  |  |
| `scorePlot.yLabel` | string |  |  |
| `scorePlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `scorePlot.title` | string |  |  |
| `scorePlot.rules` | object[] |  |  |
| `scorePlot.rules[].y` | number |  |  |
| `scorePlot.rules[].label` | string |  |  |
| `explanation` | any |  | the derivation chain: conclusion, interpretation, cautions and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_g_quadruplexes",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### scan_intrinsic_terminators

**Scan intrinsic terminators**: _Which rho-independent terminators does this bacterial sequence carry, and how good is each hairpin and tail?_

Find rho-independent (intrinsic) transcription terminators in a bacterial sequence: a stem-loop followed by a thymine-rich tail, scored by TransTermHP's published model (Kingsford, Ayanbule & Salzberg 2007). TWO NUMBERS, BOTH LOWER IS STRONGER - how well the hairpin folds and how thymine-rich the tail is - and NEITHER IS A FREE ENERGY: they are costs in this model's own scheme and must not be compared with a promoter's ΔG or a Turner ΔG. This is the question behind a downstream gene in an operon that goes quiet: a cryptic terminator inside an insert stops transcription that was meant to continue. Rho-DEPENDENT termination needs the protein and is not a sequence motif this or any such model can see. Reports every candidate clearing the two published cutoffs; TransTermHP itself lists one per position after its own overlap filters, so it reports fewer for the same sequence - a difference in reporting, not in scoring. No confidence value is given: TransTermHP's is a lookup into a table calibrated by its own GPL tooling, which is not shipped rather than approximated.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- TransTermHP's published scoring scheme (Kingsford, Ayanbule and Salzberg 2007).

**Does not:**
- Two costs in the model's own scheme, both lower is stronger, and neither is a free energy.
- Rho-dependent termination is a different mechanism and is not found here.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA to scan - leave unset to use the open record. |
| `region_start` | number |  |  | ≥ 0 | 0-based inclusive start of the region to scan. Unset = the whole sequence; pass the selection's start to scope to it. Advanced. |
| `region_end` | number |  |  | ≥ 0 | 0-based inclusive end. Unset = the whole sequence. Advanced. |
| `both_strands` | boolean |  | `true` |  | scan the reverse strand too. On by default: a terminator on the strand you did not draw still stops transcription that runs into it. |
| `max_results` | number |  | `50` | 1–500 | how many to return, best hairpin first. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `terminators` | any |  | the candidates, best hairpin first, each with its stem-loop, its tail, the stem length and both scores |
| `count` | number |  | how many are reported |
| `strongest` | any |  | the best-folding candidate, or null when none cleared both cutoffs |
| `strongestHairpin` | number or null |  | that candidate's hairpin score on its own, for a threshold downstream (lower is stronger). null when none cleared both cutoffs: there is no hairpin to score, and a 0 would pass a threshold as a measured value |
| `offset` | number |  | where the scanned stretch starts in the sequence: add it to every position above for sequence coordinates. 0 unless a region was given |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_intrinsic_terminators",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### scan_sigma70_promoters

**Scan sigma70 promoters**: _Which sigma70 promoters does this bacterial sequence carry, and how strong is each by the La Fleur-Hossain-Salis biophysical model?_

Find σ70 (housekeeping) promoters in a bacterial sequence and say how strong each one is, using the published La Fleur-Hossain-Salis biophysical model - six interaction motifs (UP element, -35, spacer, extended -10, -10, discriminator) plus the R-loop strength of the first transcribed bases, fitted on 22,132 characterised promoters. THE NUMBER IS A FREE ENERGY AND MORE NEGATIVE IS STRONGER, which is the opposite direction from a score; the transcription rate beside it is the paper's own rate law over that energy. It answers "could RNA polymerase start here", not "does it": nothing here knows about regulators, supercoiling or growth phase. It is E. coli σ70 and says nothing about σ38/σ32/σ54 promoters or about another organism's polymerase.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The model's six motifs and R-loop term, as fitted on 22,132 characterised promoters in E. coli.
- The host's sigma70 holoenzyme resembles the one fitted.

**Does not:**
- The number is a free energy: more negative is stronger, and it is not a transcription rate.
- Fitted in E. coli; another organism is extrapolation.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA to scan - leave unset to use the open record. |
| `region_start` | number |  |  | ≥ 0 | 0-based inclusive start of the region to scan. Unset = the whole sequence; pass the selection's start to scope to it. Advanced. |
| `region_end` | number |  |  | ≥ 0 | 0-based inclusive end. Unset = the whole sequence. Advanced. |
| `both_strands` | boolean |  | `true` |  | scan the reverse strand too. On by default: a cryptic promoter does not care which strand your insert was drawn on, and scanning one is how one gets missed. |
| `max_dg` | number |  |  | -30–0 | report only configurations at or below this ΔG_total. UNSET BY DEFAULT and deliberately so: this model publishes no significance cutoff, so the answer is a RANKING of the strongest configurations rather than a set of calls, and inventing a floor here is the exact defect the scanner this replaces had. Set it when you have a threshold of your own. In kcal/mol. |
| `max_results` | number |  | `50` | 1–500 | how many to return, strongest (most negative) first. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `promoters` | any |  | the configurations, strongest (most negative) first, each with its six motif sequences, their positions and the per-motif energies that sum to its total |
| `count` | number |  | how many are reported (`max_results`, or fewer if the sequence is short or `max_dg` was set) |
| `strongest` | any |  | the most negative ΔG_total, or null when the sequence is too short to hold one |
| `strongestDg` | number or null |  | that hit's ΔG_total on its own, for a threshold downstream, or null when there is no hit |
| `offset` | number |  | where the scanned stretch starts in the sequence: add it to every position above for sequence coordinates. 0 unless a region was given |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_sigma70_promoters",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### scan_splice_sites

**Scan splice sites**: _Which splice donors and acceptors does this sequence spell, by maximum-entropy strength and by typicality against measured Arabidopsis sites?_

Find the splice sites a sequence accidentally spells - the check a codon-optimised CDS needs before it goes into a plant or any other eukaryotic host, because a synonymous swap chosen for codon usage or GC can spell a donor or acceptor that was not there before, and the transcript is then spliced somewhere nobody intended. Every GT and AG is scored two ways that are NOT on one scale and are never combined: `maxEnt` is strength under Yeo & Burge's published maximum-entropy model, and `typicality` is log-odds against base frequencies MEASURED at the annotated splice sites of Arabidopsis thaliana TAIR10 (Ensembl Plants 63). IT RETURNS NO VERDICT and has no default threshold: neither model publishes a cutoff, so this RANKS candidates and what counts as dangerous is your call, with both numbers in front of you.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- MaxEnt is Yeo and Burge's published model with their trained tables.
- Typicality is log-odds against base frequencies measured at TAIR10's annotated sites, so it speaks for a plant host.

**Does not:**
- No verdict and no threshold: neither model publishes a cutoff, so it ranks and the call is yours.
- The two numbers are on different scales and are never combined.
- The Arabidopsis matrices have no upstream to grade them: the claim is that re-running their generator against Ensembl Plants 63 reproduces them exactly.

**Not read from this result:** The ranked splice sites with their MaxEnt bits; the Optimize panel lists them against the annotated introns and writes no sentence over them. The optimizer's reading is on optimize_sequence.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA to scan - leave unset to use the open record. |
| `strand` | `"both"` · `"forward"` · `"reverse"` |  | `"both"` |  | which strand to read. Both by default: an antisense site still splices a transcript made from the other strand, and in a construct both may be transcribed. Name the gene's own strand when you know it, and the other strand's candidates stop crowding the ranking. |
| `min_maxent` | number |  |  | -30–20 | report only sites at or above this MaxEntScan score, in bits. UNSET BY DEFAULT and deliberately so - MaxEntScan publishes no significance cutoff and the measured matrices are a description rather than a classifier, so a default here would be a decision boundary nobody has published. Set it when you have a threshold of your own. In bits. |
| `max_results` | number |  | `50` | 1–500 | how many to return, strongest first. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sites` | any |  | the candidates, strongest MaxEnt first, each with its kind, position on the strand you passed, the window that was scored, and both scores |
| `count` | number |  | how many are reported |
| `strongest` | any |  | the highest-scoring candidate, or null when the sequence is too short to hold a window |
| `strongestMaxEnt` | number or null |  | that candidate's MaxEntScan score on its own, for a comparison downstream, or null when there is no candidate: 0 is a real MaxEntScan score |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_splice_sites",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### score_spectrum

**Score spectrum**: _How well does this MS/MS spectrum match this peptide, by X!Tandem HyperScore?_

Score how well an MS/MS spectrum matches a peptide with the X!Tandem HyperScore (validated against OpenMS): b and y ions are generated for the peptide, matched to the observed peaks within a tolerance, and scored as ln(1 + dot product) + ln(matched b!) + ln(matched y!).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- b and y ions explain the spectrum; peaks match within the tolerance given.

**Does not:**
- A score, not a probability: a q-value needs target_decoy_qvalues over a whole set.
- Only b and y series are scored.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `peptide` | string | **yes** |  |  | candidate peptide, one-letter residues with optional ProForma tags (a signed mass, a Unimod name, or UNIMOD:accession). |
| `mz` | number[] | **yes** |  |  | observed peak m/z values. |
| `intensity` | number[] | **yes** |  |  | observed peak intensities, one per m/z. |
| `precursorCharge` | number |  | `2` |  | precursor charge; fragments are generated at charges 1 to max(1, charge - 1). |
| `tolerance` | number |  | `0.02` |  | fragment match tolerance. |
| `toleranceUnit` | `"Da"` · `"ppm"` |  | `"Da"` |  | unit of the tolerance. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `score` | number or null |  | HyperScore (natural log scale; higher is a better match) |
| `detail` | any |  | matched b and y ion counts, mean match error, theoretical peak count |
| `matches` | any |  | one row per matched ion: ion name, theoretical and observed m/z, intensity, error in the tolerance unit |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "score_spectrum",
  "arguments": {
    "peptide": "<string>",
    "mz": [],
    "intensity": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### size_fragments

**Size fragments**: _What size in bases is each peak of this fragment run, against its own size standard?_

Size the peaks of a fragment-analysis run (.fsa / .hid) against its own size standard, and hand them on as lengths in bases. A fragment run carries no sequence at all (dye channels and a ladder) so this is the node that turns one into numbers a pipeline can act on: allele sizes, a peak table, and the ladder's own measured accuracy beside them.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The size standard and sizing method named, as GeneMapper and PeakScanner define them.

**Does not:**
- Sizes peaks; allele calls follow the tolerance and the kit given.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which fragment file to read: its name (`ladder.fsa`) or its project file id. A file id is project-specific, so a template ships this unset. |
| `method` | `"local-southern"` · `"global-southern"` · `"least-squares-2"` · `"least-squares-3"` · `"cubic-spline"` |  | `"local-southern"` |  | the sizing curve. Local methods use the standard fragments nearest each peak and are the more accurate on a real ladder; the global reciprocal fit is less affected by one standard fragment running anomalously. Applied Biosystems, DNA Fragment Analysis by Capillary Electrophoresis, Ch. 5. Values: local-southern (Local Southern), global-southern (Global Southern), least-squares-2 (Least squares (2nd order)), least-squares-3 (Least squares (3rd order)), cubic-spline (Cubic spline). |
| `threshold` | number |  | `100` | 0–30000 | minimum peak height, in the channel's own units. |
| `min_size` | number |  | `0` | 0–2000 | ignore peaks sized below this. In bases. |
| `max_size` | number |  | `1000` | 1–2000 | ignore peaks sized above this. In bases. |
| `ladder_dye` | number |  |  | 1–8 | which dye carries the size standard. Left unset it is MEASURED, by matching the standard's own scans against each channel's peaks: the copy of the table in the file says nothing about which channel it ran in. Advanced. |
| `kit` | `"none"` · `"file"` · `"cordisplus"` · `"cofiler"` · `"geneprint10"` · `"globalfiler"` · `"identifilerlessils250"` · `"identifilerpluslessils250"` · `"identifilerplus"` · `"identifiler"` · `"microreaderyprime"` · `"minifiler"` · `"ngmselect"` · `"ngm"` · `"niddkfragilex1"` · `"netbioflexplex"` · `"ppfusion6c"` · `"ppfusion-v2-6"` · `"ppfusion"` · `"ppgeneprint24"` · `"pplexy23-v2-6"` · `"pplexy23"` · `"powerplex1-2"` · `"powerplex16"` · `"powerplex18d-v2-6"` · `"powerplex18d"` · `"powerplex21-v2-6"` · `"powerplex21"` · `"powerplexs5"` · `"powerplexy"` · `"powerplex-esi16-v2-6"` · `"powerplex-esi16"` · `"powerplex-esi17-v2-6"` · `"powerplex-esi17"` · `"powerplex-esx16-v2-6"` · `"powerplex-esx16"` · `"powerplex-esx17-v2-6"` · `"powerplex-esx17"` · `"profilerplus"` · `"q-investigator24plex"` · `"q-investigatorargusx12"` · `"q-investigatorargusx12-qs"` · `"ryanclarkecannabis"` · `"sefilerplus"` · `"sgmplus"` · `"yfilerplus"` · `"yfiler"` · `"iplexstrliz500less250"` · `"iplexstr"` |  | `"none"` |  | name each peak's locus and allele from a marker kit's own ladder definition. Left unset the node reports sizes, which is a complete measurement: a genotype needs a kit. Values: none (No kit · sizes only), file (A kit definition in this project), cordisplus (COrDIS Plus), cofiler (Cofiler), geneprint10 (GenePrint 10), globalfiler (GlobalFiler), identifilerlessils250 (Identifiler Less ILS250), identifilerpluslessils250 (IdentifilerPlus Less ILS250), identifilerplus (IdentifilerPlus), identifiler (Identifiler), microreaderyprime (Microreader Y Prime), minifiler (Minifiler), ngmselect (NGMSElect), ngm (NGM), niddkfragilex1 (NIDDKFragileX1), netbioflexplex (NetBio_FlexPlex), ppfusion6c (PowerPlex Fusion 6C), ppfusion-v2-6 (PowerPlex Fusion (v2.6)), ppfusion (PowerPlex Fusion), ppgeneprint24 (PowerPlex GenePrint24), pplexy23-v2-6 (PowerPlex Y23 (v2.6)), pplexy23 (PowerPlex Y23), powerplex1-2 (PowerPlex 1.2), powerplex16 (PowerPlex 16), powerplex18d-v2-6 (PowerPlex 18D (v2.6)), powerplex18d (PowerPlex 18D), powerplex21-v2-6 (PowerPlex 21 (v2.6)), powerplex21 (PowerPlex 21), powerplexs5 (PowerPlexS5), powerplexy (PowerPlex Y), powerplex-esi16-v2-6 (PowerPlex ESI16 (v2.6)), powerplex-esi16 (PowerPlex ESI16), powerplex-esi17-v2-6 (PowerPlex ESI17 (v2.6)), powerplex-esi17 (PowerPlex ESI17), powerplex-esx16-v2-6 (PowerPlex ESX16 (v2.6)), powerplex-esx16 (PowerPlex ESX16), powerplex-esx17-v2-6 (PowerPlex ESX17 (v2.6)), powerplex-esx17 (PowerPlex ESX17), profilerplus (ProfilerPlus), q-investigator24plex (QiagenInvestigator24plex), q-investigatorargusx12 (QiagenArgusX12), q-investigatorargusx12-qs (QiagenArgusX12_QS), ryanclarkecannabis (Cannabis), sefilerplus (SEfilerPlus), sgmplus (SGM Plus), yfilerplus (Yfiler Plus), yfiler (Yfiler), iplexstrliz500less250 (iPLEXSTRLIZ500less250), iplexstr (iPLEXSTR). |
| `kit_file` | string |  | `""` |  | which kit definition in this project, by file name or file id: for a kit this build does not bundle, which is the ordinary case for a regional or in-house panel. An OSIRIS `*_LadderInfo.xml`. Left empty when the project holds exactly one, it is used. Only read when `kit` is `file`. Only applies when kit is file. |
| `lane_standard` | string |  | `""` |  | the internal lane standard this run used, by its name (`ABI-LIZ-600-60-TO-460`, `Promega-ILS-600`, …). Only read when the FILE records no size standard of its own, which is every 3500 `.hid`: there the ruler has to be named because it was never written down. A `.fsa` carries its own table, which is a measurement of that run and always wins. NCBI OSIRIS's library, 133 standards across 24 families. |
| `ladder_run` | string |  | `""` |  | an ALLELIC LADDER of the same kit, in this project, to call against instead of the kit file's nominal sizes: its name (`identifiler-ladder.fsa`) or its file id. A kit's sizes are the manufacturer's own reference run, and yours reads them systematically long or short by length: measured on the bundled pairs, a ladder sits 0.27 bases from nominal at 175-200 and 1.40 at 300-325, and the sample beside it is off by the same amount, so comparing the two cancels what comparing to the table does not. Graded on the published 9947A profile over four kits: 24 of 42 loci exact against nominal, 35 of 44 against the ladder. A locus whose ladder does not produce all its declared alleles keeps its nominal sizes and says so rather than being labeled partly. Only applies when kit is file or cordisplus or cofiler or geneprint10 or globalfiler or identifilerlessils250 or identifilerpluslessils250 or identifilerplus or identifiler or microreaderyprime or minifiler or ngmselect or ngm or niddkfragilex1 or netbioflexplex or ppfusion6c or ppfusion-v2-6 or ppfusion or ppgeneprint24 or pplexy23-v2-6 or pplexy23 or powerplex1-2 or powerplex16 or powerplex18d-v2-6 or powerplex18d or powerplex21-v2-6 or powerplex21 or powerplexs5 or powerplexy or powerplex-esi16-v2-6 or powerplex-esi16 or powerplex-esi17-v2-6 or powerplex-esi17 or powerplex-esx16-v2-6 or powerplex-esx16 or powerplex-esx17-v2-6 or powerplex-esx17 or profilerplus or q-investigator24plex or q-investigatorargusx12 or q-investigatorargusx12-qs or ryanclarkecannabis or sefilerplus or sgmplus or yfilerplus or yfiler or iplexstrliz500less250 or iplexstr. |
| `require_resolvable` | boolean |  | `false` |  | leave a peak unnamed when the neighboring allele is closer than twice THIS RUN's own sizing error at that length, instead of naming the nearest. Off by default: the error is measured with each size-standard fragment withheld, which is harsher than sizing a peak with all of them present, so in a sparsely anchored region it is pessimistic. On a run whose standard has a wide gap it is what stops a confident wrong allele; on an evenly anchored one it changes nothing. Every call carries the number either way. |
| `allele_tolerance` | number |  | `2` | 0.1–4 | how far a peak may sit from a ladder allele and still be called it. Above half the repeat unit (4 bases for most STR loci) a peak reaches two alleles and is reported as ambiguous rather than guessed. In bases. Only applies when kit is file or cordisplus or cofiler or geneprint10 or globalfiler or identifilerlessils250 or identifilerpluslessils250 or identifilerplus or identifiler or microreaderyprime or minifiler or ngmselect or ngm or niddkfragilex1 or netbioflexplex or ppfusion6c or ppfusion-v2-6 or ppfusion or ppgeneprint24 or pplexy23-v2-6 or pplexy23 or powerplex1-2 or powerplex16 or powerplex18d-v2-6 or powerplex18d or powerplex21-v2-6 or powerplex21 or powerplexs5 or powerplexy or powerplex-esi16-v2-6 or powerplex-esi16 or powerplex-esi17-v2-6 or powerplex-esi17 or powerplex-esx16-v2-6 or powerplex-esx16 or powerplex-esx17-v2-6 or powerplex-esx17 or profilerplus or q-investigator24plex or q-investigatorargusx12 or q-investigatorargusx12-qs or ryanclarkecannabis or sefilerplus or sgmplus or yfilerplus or yfiler or iplexstrliz500less250 or iplexstr. Advanced. |
| `min_peak_spacing` | number |  | `0.5` | 0–2 | two maxima closer than this in one channel are one peak with a noisy top rather than two fragments: the separation is by length and no two fragments differ by less than one base. The taller is kept. 0 reports every maximum the detector finds. In bases. Advanced. |
| `adenylation_threshold` | number |  | `0.3333` | 0–1 | a peak within one base of a taller one in the same locus, below this fraction of its height, is an incompletely adenylated shoulder of it rather than an allele. 0.3333 is NCBI OSIRIS's own AdenylationThreshold default. 0 calls every peak. Only applies when kit is file or cordisplus or cofiler or geneprint10 or globalfiler or identifilerlessils250 or identifilerpluslessils250 or identifilerplus or identifiler or microreaderyprime or minifiler or ngmselect or ngm or niddkfragilex1 or netbioflexplex or ppfusion6c or ppfusion-v2-6 or ppfusion or ppgeneprint24 or pplexy23-v2-6 or pplexy23 or powerplex1-2 or powerplex16 or powerplex18d-v2-6 or powerplex18d or powerplex21-v2-6 or powerplex21 or powerplexs5 or powerplexy or powerplex-esi16-v2-6 or powerplex-esi16 or powerplex-esi17-v2-6 or powerplex-esi17 or powerplex-esx16-v2-6 or powerplex-esx16 or powerplex-esx17-v2-6 or powerplex-esx17 or profilerplus or q-investigator24plex or q-investigatorargusx12 or q-investigatorargusx12-qs or ryanclarkecannabis or sefilerplus or sgmplus or yfilerplus or yfiler or iplexstrliz500less250 or iplexstr. Advanced. |
| `stutter_threshold` | number |  | `0.15` | 0–1 | the same test one repeat below rather than one base. 0.15 is OSIRIS's own StutterThreshold default, and the repeat unit is read off each locus's own ladder rather than typed in. 0 disables it. Only applies when kit is file or cordisplus or cofiler or geneprint10 or globalfiler or identifilerlessils250 or identifilerpluslessils250 or identifilerplus or identifiler or microreaderyprime or minifiler or ngmselect or ngm or niddkfragilex1 or netbioflexplex or ppfusion6c or ppfusion-v2-6 or ppfusion or ppgeneprint24 or pplexy23-v2-6 or pplexy23 or powerplex1-2 or powerplex16 or powerplex18d-v2-6 or powerplex18d or powerplex21-v2-6 or powerplex21 or powerplexs5 or powerplexy or powerplex-esi16-v2-6 or powerplex-esi16 or powerplex-esi17-v2-6 or powerplex-esi17 or powerplex-esx16-v2-6 or powerplex-esx16 or powerplex-esx17-v2-6 or powerplex-esx17 or profilerplus or q-investigator24plex or q-investigatorargusx12 or q-investigatorargusx12-qs or ryanclarkecannabis or sefilerplus or sgmplus or yfilerplus or yfiler or iplexstrliz500less250 or iplexstr. Advanced. |
| `pullup_threshold` | number |  |  | 0–1 | a peak whose top sits inside the saturated top of a taller peak in ANOTHER dye, at or below this fraction of it, is named pull-up rather than called. Omitted, the kit's own published sample value from NCBI OSIRIS (0.2 for most kits; off where OSIRIS publishes none). 0 disables it. Only applies when kit is file or cordisplus or cofiler or geneprint10 or globalfiler or identifilerlessils250 or identifilerpluslessils250 or identifilerplus or identifiler or microreaderyprime or minifiler or ngmselect or ngm or niddkfragilex1 or netbioflexplex or ppfusion6c or ppfusion-v2-6 or ppfusion or ppgeneprint24 or pplexy23-v2-6 or pplexy23 or powerplex1-2 or powerplex16 or powerplex18d-v2-6 or powerplex18d or powerplex21-v2-6 or powerplex21 or powerplexs5 or powerplexy or powerplex-esi16-v2-6 or powerplex-esi16 or powerplex-esi17-v2-6 or powerplex-esi17 or powerplex-esx16-v2-6 or powerplex-esx16 or powerplex-esx17-v2-6 or powerplex-esx17 or profilerplus or q-investigator24plex or q-investigatorargusx12 or q-investigatorargusx12-qs or ryanclarkecannabis or sefilerplus or sgmplus or yfilerplus or yfiler or iplexstrliz500less250 or iplexstr. Advanced. |
| `include_ladder_channel` | boolean |  | `false` |  | also report the size standard's own peaks. They are the ruler, so they are excluded by default. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `peaks` | any |  | every sized peak: size in bases, dye, height, scan, and whether it saturated |
| `sizes` | any |  | just the lengths in bases, ascending: the list a downstream gate reads |
| `bands` | any |  | the sized peaks as `[bp, form]` gel bands, every one linear: wire into `run_gel_plate` to draw this measured run beside a digest or PCR lane predicted from a sequence. Their uncertainty is `accuracy`, which no band carries |
| `peakCount` | number |  | how many peaks were sized |
| `accuracy` | any |  | this run's own sizing error in bases, measured by leaving each standard fragment out and sizing it from the others. A difference smaller than this is not one the run can resolve |
| `sizeStandard` | any |  | the ladder the sizes rest on: its fragments, the channel it was found in, and how that channel was chosen |
| `alleles` | any |  | each peak's locus and allele under the chosen kit, with the ones that could not be named and WHY. Null when no kit was named |
| `genotype` | any |  | the alleles called per locus: the readout a downstream step compares. Null when no kit was named |
| `run` | any |  | what the FILE says about itself: sample, instrument, polymer, dye names, scan count. Not the channels, which cannot ride a wire |
| `ladder_calibration` | any |  | when a ladder run was named: which loci it labeled, at what spacing correlation, which it refused and why, and how many alleles were re-expressed in this instrument's own sizes. Null when the kit's nominal sizes were used |
| `lane_standard_fit` | any |  | how a NAMED lane standard was fitted, when one was used: the peaks it matched, the correlation it reached and the threshold that had to be cleared, so a caller can see why the sizes are trusted. Null for a run whose file records its own standard |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "size_fragments",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### summarize_rows

**Summarize rows**: _What is this table column's summary: its largest, smallest, median, mean or spread, overall or per group?_

Reduce a whole TABLE column to one number: the largest band, the median guide score, the spread of a set of melting temperatures. This is what makes a CROSS-ROW check expressible: `check_rows` can only assert the same thing of every row, so "the largest fragment is at least twice the smallest" needed two summaries and a comparison and had nowhere to come from. Name a `group_field` and it summarizes each group instead of the whole table (the mean product size per template), emitting a table a gate can then check group by group; pick a pairwise operation and it relates two columns of the same rows.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The column holds comparable numbers.

**Does not:**
- A summary of the rows given, not of a population: no standard error or inference.

**No scientific claim:** Reduces a column with named arithmetic so a cross-row check can be expressed.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `items` | string[] | **yes** |  |  | the rows to summarize. Wire a json/list output (bands, guides, assays, amplicons). |
| `field` | string |  |  |  | which field of each row to reduce (e.g. `size`, `score`). Leave empty when the rows are plain numbers; a tuple row is indexed by number, so `0` is the first column. |
| `operation` | `"sum"` · `"min"` · `"max"` · `"absmin"` · `"absmax"` · `"range"` · `"count"` · `"first"` · `"last"` · `"mode"` · `"antimode"` · `"unique"` · `"collapse"` · `"countunique"` · `"mean"` · `"geomean"` · `"harmmean"` · `"trimmean"` · `"median"` · `"q1"` · `"q3"` · `"iqr"` · `"perc"` · `"pstdev"` · `"sstdev"` · `"pvar"` · `"svar"` · `"ms"` · `"rms"` · `"mad"` · `"madraw"` · `"sskew"` · `"pskew"` · `"skurt"` · `"pkurt"` · `"jarque"` · `"dpo"` · `"scov"` · `"pcov"` · `"spearson"` · `"ppearson"` |  | `"max"` |  | which summary to take. The vocabulary is GNU datamash's, so a number here is the number `datamash <op>` gives for the same column. The last four relate TWO columns and need a `second_field`. Values: sum (sum), min (minimum), max (maximum), absmin (smallest by magnitude), absmax (largest by magnitude), range (range (max − min)), count (count of values), first (first value), last (last value), mode (most common value), antimode (least common value), unique (the distinct values, sorted), collapse (every value, in order), countunique (count of distinct values), mean (mean), geomean (geometric mean), harmmean (harmonic mean), trimmean (trimmed mean), median (median), q1 (lower quartile), q3 (upper quartile), iqr (interquartile range), perc (percentile), pstdev (standard deviation (population)), sstdev (standard deviation (sample)), pvar (variance (population)), svar (variance (sample)), ms (mean square), rms (root mean square), mad (median absolute deviation, scaled), madraw (median absolute deviation, unscaled), sskew (skewness (sample)), pskew (skewness (population)), skurt (excess kurtosis (sample)), pkurt (excess kurtosis (population)), jarque (Jarque–Bera normality p-value), dpo (D'Agostino–Pearson normality p-value), scov (covariance (sample)), pcov (covariance (population)), spearson (Pearson correlation (sample)), ppearson (Pearson correlation (population)). |
| `group_field` | string |  |  |  | split the rows by this field first and summarize each group: `template` on a multiplex screen, `strand` on a guide table. Leave empty to summarize the whole table. |
| `second_field` | string |  |  |  | the second column for the pairwise operations, the one this field is related TO (e.g. `gc` against `size`). Only applies when operation is scov or pcov or spearson or ppearson. |
| `trim` | number |  | `0` | 0–0.5 | the fraction to drop from EACH end before averaging, 0-0.5. datamash's own bound: 0.5 keeps only the middle value. Only applies when operation is trimmean. |
| `percentile` | number |  | `50` | 0–100 | which percentile to take, 0–100. In %. Only applies when operation is perc. |
| `label` | string |  |  |  | what this summary IS, in your words. It becomes the message the run reports. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `value` | any |  | the summary itself. Wire it into a gate's `value` or its `against`; with a `group_field` this is the first group's value, and `groups` is the table you want |
| `number` | number or null |  | the same answer as a number, so it can drive a numeric port directly. Absent for the text summaries (`first`, `unique`, …) |
| `groupCount` | number or null |  | how many distinct groups the split found. Absent when nothing was grouped: an ungrouped summary has no group count, and a 0 would read as one |
| `count` | number |  | how many rows went into it: a summary of three bands and a summary of thirty are different claims |
| `used` | number |  | how many of those rows actually carried a number. Lower than `count` means the column has gaps, and the summary says so rather than implying it read them all |
| `groups` | any |  | one row per group (`{ group, value, count, used }`) when a `group_field` is set. Wire it into `check_rows` to gate every group at once |
| `message` | string |  | what was summarized, in words |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "summarize_rows",
  "arguments": {
    "items": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### synthesize_flow_cytometry

**Synthesize flow cytometry**: _What does this file support, read before any question is asked?_

What an FCS file supports before any question (dynamic synthesis): channel roles, the events at each channel's storable maximum, the logicle flowCore estimateLogicle fits to each fluorescence channel's instrument range, flowDensity deGate's density valleys per scaled channel, and every population's share of its parent with its exact (Clopper–Pearson, R binom.test) interval.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Each reading is the graded function it names, run on the same events.

**Does not:**
- Flow-rate anomalies and time drift are the Quality tools (check_flow_cytometry_quality), not repeated here.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the FCS file in the project, by name or id. |
| `gating` | string |  | `""` |  | a Gating-ML or FlowJo .wsp in the project; empty for none. |
| `compensation` | `"auto"` · `"file"` · `"none"` · `"custom"` |  | `"auto"` |  | as analyze_flow_cytometry. |
| `compensation_method` | `"flowkit"` · `"flowcore"` |  | `"flowkit"` |  | as analyze_flow_cytometry. |
| `derived` | string |  | `""` |  | as analyze_flow_cytometry. |
| `scale` | `"logicle"` · `"fasinh"` · `"arcsinh"` · `"hyperlog"` · `"flowcore-logicle"` · `"wsp-biex"` · `"flin"` · `"flowcore-arcsinh"` · `"boxcox"` · `"linlog"` · `"flowcore-biex"` |  | `"logicle"` |  | as analyze_flow_cytometry. |
| `T` | number |  |  | ≥ 1 | as analyze_flow_cytometry. |
| `W` | number |  | `0.5` | 0–5 | as analyze_flow_cytometry. |
| `M` | number |  | `4.5` | 0.5–10 | as analyze_flow_cytometry. |
| `A` | number |  | `0` | -5–5 | as analyze_flow_cytometry. |
| `cofactor` | number |  | `150` | ≥ 0.001 | the c in asinh(x / c). |
| `biex_width` | number |  | `-10` | ≤ -1 | as analyze_flow_cytometry. |
| `biex_negative` | number |  | `0` | ≥ 0 | as analyze_flow_cytometry. |
| `asinh_a` | number |  | `1` |  | the a in asinh(a + b·x) + c. |
| `asinh_b` | number |  | `1` |  | the b in asinh(a + b·x) + c. |
| `asinh_c` | number |  | `0` |  | the c in asinh(a + b·x) + c. |
| `lambda` | number |  | `1` |  | λ of Box-Cox or linlog. |
| `biexp_a` | number |  | `0.5` |  | flowCore biexponential a. |
| `biexp_b` | number |  | `1` |  | flowCore biexponential b. |
| `biexp_c` | number |  | `0.5` |  | flowCore biexponential c. |
| `biexp_d` | number |  | `1` |  | flowCore biexponential d. |
| `biexp_w` | number |  | `0` |  | flowCore biexponential w. |
| `conf_level` | number |  | `0.95` | 0.5–0.999 | the confidence level of every population interval. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `channels` | any |  | per channel: role, events at maximum, the fitted logicle and the density valleys |
| `populations` | any |  | per population: count, % of parent and that share's exact interval |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "synthesize_flow_cytometry",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### target_decoy_qvalues

**Target decoy qvalues**: _What q-value does each peptide-spectrum match get by target-decoy competition, and how many pass a threshold?_

False discovery rate and q-values for peptide-spectrum matches by target-decoy competition (validated against pyteomics): give each match's score and whether it hit a decoy; returns every match's q-value, the whole set's FDR, and how many targets pass a q-value threshold. Supports the +1 and finite-sample corrections of Levitsky et al. 2017.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Decoys are a fair null for the targets, and the search was the same for both.

**Does not:**
- An FDR is a property of the whole set at a threshold, not a probability for one match.
- The +1 and finite-sample corrections change the numbers, and the answer says which was used.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `scores` | number[] | **yes** |  |  | one score per match. |
| `isDecoy` | boolean[] | **yes** |  |  | one flag per match: true when it is a decoy hit. |
| `higherIsBetter` | boolean |  | `true` |  | true for scores like HyperScore; false for e-values and PEPs. |
| `formula` | `1` · `2` |  | `2` |  | 1: decoys / targets. 2: (decoys + estimated false targets) / all matches. |
| `ratio` | number |  | `1` |  | decoy-to-target database size ratio. |
| `correction` | number |  | `0` |  | 0 none; 1 the +1 correction; 2 finite-sample expectation; a value in (0, 1) is a confidence level. |
| `threshold` | number |  | `0.01` |  | q-value cut-off for the accepted count. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `q` | any |  | q-value per match, in input order |
| `fdr` | number or null |  | FDR of the whole set |
| `accepted` | number or null |  | target matches at or under the q-value threshold |
| `threshold` | number or null |  | the q-value cut-off `accepted` was counted at |
| `targets` | number or null |  | how many target matches were scored |
| `decoys` | number or null |  | how many decoy matches were scored; the FDR estimate stands on this count |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "target_decoy_qvalues",
  "arguments": {
    "scores": [],
    "isDecoy": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### test_against_shuffles

**Test against shuffles**: _Is this motif, fold, reading frame or repeat more, or less, than this sequence's own composition gives by chance?_

Ask whether one property of a DNA or RNA sequence is more or less than its own composition gives by chance: how often a motif occurs, how stably it folds as RNA, its longest reading frame, repeat or hairpin, its strongest promoter or splice site. The sequence is shuffled many times with every k-letter word count kept exactly, the property is measured on each shuffle, and the p-value is the share of shuffles as extreme. Also returns the shuffled sequences themselves, to order as negative controls. For many records or many restriction sites at once, use discover_flag_rates or discover_site_avoidance, which correct for the number of tests.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed</sub>

**Assumes:**
- A random sequence with the same k-letter word counts is the right comparison: whatever else is known to shape the sequence (coding, a gene's position) is not held fixed.
- One property of one sequence was chosen before looking. Trying many motifs and reporting the best needs a correction this p-value does not carry.

**Does not:**
- RNA folding takes at most 600 nt, and its cost grows with the cube of the length; a run estimated to take over three minutes is refused with the number of shuffles that fits.
- A motif is at most 31 nt and must be longer than the words the shuffles keep.
- Shuffles do not keep codons, so a signal inside a gene may come from the protein it encodes.
- The smallest p-value a run can give is 1 / (shuffles + 1).

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `sequence` | string |  |  |  | the DNA or RNA to test. Without it the open record is tested. |
| `statistic` | `"motif"` · `"rna-fold"` · `"longest-orf"` · `"sigma70-strongest"` · `"splice-donor"` · `"splice-acceptor"` · `"homopolymer"` · `"tandem-repeat"` · `"long-repeat"` · `"inverted-repeat"` |  | `"motif"` |  | the property measured on the sequence and on every shuffle. Values: motif (Motif count), rna-fold (RNA folding energy), longest-orf (Longest open reading frame), sigma70-strongest (Strongest σ70 promoter), splice-donor (Strongest splice donor), splice-acceptor (Strongest splice acceptor), homopolymer (Longest homopolymer), tandem-repeat (Longest tandem repeat), long-repeat (Longest repeated stretch), inverted-repeat (Longest hairpin arm). |
| `motif` | string |  |  |  | the motif to count, in IUPAC letters (N any base, W A or T, R A or G). Only applies when statistic is motif. |
| `start` | number |  |  | ≥ 1 | first base of the stretch to test (1-based). Left unset, the whole sequence. In bp. |
| `end` | number |  |  | ≥ 1 | last base of the stretch to test (1-based, inclusive); below `start` on a circular record it runs across the origin. Left unset, the whole sequence. In bp. |
| `strand` | `"auto"` · `"both"` · `"forward"` · `"reverse"` |  | `"auto"` |  | which strands are read. Automatic: both for a motif or a reading frame, the sequence as written for a fold. Values: auto (Automatic), both (Both), forward (Forward), reverse (Reverse). Only applies when statistic is motif or rna-fold or longest-orf. |
| `alternative` | `"auto"` · `"two.sided"` · `"greater"` · `"less"` |  | `"auto"` |  | which direction counts as a finding. Automatic: either for a motif, more stable for a fold, longer or stronger for the rest. Values: auto (Automatic), two.sided (More or less), greater (Higher values), less (Lower values). |
| `topology` | `"auto"` · `"circular"` · `"linear"` |  | `"auto"` |  | whether a motif or reading frame may cross the end of the sequence: the open record's own topology, or as given. A stretch is always linear. Values: auto (The record's own), circular (Circular), linear (Linear). Only applies when statistic is motif or longest-orf. |
| `k` | number |  | `2` | 1–6 | the shuffles keep the count of every word this long: 1 the bases, 2 the dinucleotides (what a folding energy needs), 3 the trinucleotides. |
| `shuffles` | number |  | `999` | 19–99999 | how many shuffles to draw; more give a finer p-value. |
| `controls` | number |  | `5` | 0–100 | how many of the shuffles to hand back as control sequences. |
| `seed` | number |  | `1` | ≥ 0 | the same seed draws the same shuffles. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `p` | number or null |  | p-value on the chosen side or sides: (1 + shuffles as extreme) / (1 + shuffles) |
| `observed` | number or null |  | the property on the sequence itself, in the statistic's own unit |
| `expected` | number or null |  | its mean over the shuffles |
| `z` | number or null |  | how many standard deviations of the shuffles the sequence lies from their mean; empty when every shuffle gave the same value |
| `hits` | any |  | where the motif matches, or the longest reading frame lies: 0-based start, end one past the last base, strand; empty for the other statistics |
| `controls` | string or null |  | the first shuffled sequences as FASTA, each named with its k, seed and draw |
| `null` | any |  | the property on every shuffle, in the order drawn |
| `interval` | any |  | 95% exact interval on the share of shuffles as low or lower, and as high or higher |
| `structure` | string or null |  | the minimum free energy structure in dot-bracket form (RNA folding only) |
| `plot` | object or null |  | how many shuffles gave each value, as a histogram; the sequence's own value is in its title |
| `plot.x` | number[] |  |  |
| `plot.series` | object[] |  |  |
| `plot.series[].name` | string |  |  |
| `plot.series[].y` | (number or null)[] |  |  |
| `plot.xLabel` | string |  |  |
| `plot.yLabel` | string |  |  |
| `plot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `plot.title` | string |  |  |
| `plot.rules` | object[] |  |  |
| `plot.rules[].y` | number |  |  |
| `plot.rules[].label` | string |  |  |
| `explanation` | any |  | the derivation chain: conclusion, interpretation, cautions and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "test_against_shuffles",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### test_cytometry_spatial_interactions

**Test cytometry spatial interactions**: _Which cell types sit next to each other more, or less, often than a random arrangement of the same cells?_

imcRtools' testInteractions on a project single-cell table (imaging mass cytometry, CODEX, MIBI): per image, a k-nearest or radius neighbor graph on the cell centroids, then for every ordered pair of cell types a neighborhood statistic (classic, histoCAT conditional, patch or interaction share) against permutations of the cell-type labels within the image; p (smaller side), z-score and the interaction or avoidance call.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed · long-running</sub>

**Assumes:**
- Cells are exchangeable within an image: the null keeps every position and permutes the labels.

**Does not:**
- The neighbor graph is exact brute force; BiocNeighbors' tie order in kNN is not reproduced. p-values are not corrected across pairs.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `table` | string |  | `""` |  | the project cell table (CSV or TSV, one row per cell). |
| `image` | string |  | `""` |  | the image column; empty to guess it. |
| `x` | string |  | `""` |  | the centroid X column; empty to guess it. |
| `y` | string |  | `""` |  | the centroid Y column; empty to guess it. |
| `label` | string |  | `""` |  | the cell-type column; empty to guess it. |
| `graph` | `"knn"` · `"expansion"` |  | `"knn"` |  | k nearest cells, or every cell within a radius. |
| `neighbours` | number |  | `3` | ≥ 1 | neighbors per cell. |
| `radius` | number |  | `20` | ≥ 0 | the expansion radius, in position units. |
| `interaction_statistic` | `"classic"` · `"conditional"` · `"patch"` · `"interaction"` |  | `"classic"` |  | the neighborhood statistic. |
| `patch_size` | number |  | `3` | ≥ 1 | patch: to-type neighbors a cell needs. |
| `permutations` | number |  | `1000` | ≥ 1 | label permutations. |
| `interaction_p` | number |  | `0.01` | ≥ 0 | significance threshold. |
| `spatial_seed` | number |  | `123` |  | the R seed. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `pairs` | any |  | per image and ordered type pair: statistic, p, z and the call |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "test_cytometry_spatial_interactions",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### test_rna_covariation

**Test RNA covariation**: _Which column pairs of this RNA alignment covary beyond what the phylogeny explains, and which base pairs of its structure do they support?_

Test whether an RNA alignment supports a secondary structure: which pairs of columns change together more than their shared ancestry explains. Compensatory changes (G·C to A·U) are evidence that two positions pair, but related sequences share changes by descent, so each score is compared with alignments simulated along the tree without any pairing. Give a Stockholm file with an SS_cons line to test that structure base pair by base pair and look for covarying pairs outside it; without a structure every column pair is tested. Use it to judge a proposed riboswitch, ribozyme or lncRNA structure, or to find tertiary contacts and pseudoknots. It does not fold or predict a structure.

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed</sub>

**Assumes:**
- The alignment is right: homologous bases share a column.
- Substitutions follow the tree, inferred by BIONJ from the alignment unless one is given.

**Does not:**
- A pair with few substitutions cannot be tested; its counts are reported, its statistical power is not.
- Reads aligned sequences. It does not align, fold or improve the structure.
- Takes at most 1,000 sequences.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string |  |  |  | the alignment file's contents: Stockholm (its SS_cons line is the structure tested), aligned FASTA, CLUSTAL, PHYLIP or MSF. Or wire `rows`. |
| `rows` | object[] |  |  |  | the ALIGNED rows, each {name, aligned}, in place of `text`. Wire `alignedSequences` from align_sequences. |
| `structure` | string |  |  |  | consensus structure to test, one character per column (dot-bracket or WUSS; letters mark pseudoknots). Leave unset to use the file's own SS_cons line. |
| `use_structure` | boolean |  | `true` |  | test the structure's pairs as a set of their own, which gives them a far lighter correction. Off, every column pair is tested alike. |
| `e_value` | number |  | `0.05` | 1e-06–10 | expected false positives a reported pair may carry. |
| `max_gap_percent` | number |  | `75` | 1–100 | a column with more gaps than this is left out. In %. |
| `classes` | `"auto"` · `"sixteen"` · `"two"` |  | `"auto"` |  | how two columns are compared. Automatic uses the 16 combinations, or canonical against other pairs when there are at most 8 sequences or 50 columns. Values: auto (Automatic), sixteen (16 base combinations), two (Canonical or not). Advanced. |
| `null_alignments` | number |  | `0` | 0–1000 | simulated alignments without pairing. 0 picks enough for the alignment's width. Advanced. |
| `seed` | number |  | `42` | 0–4294967295 | seed of the simulation. The same seed gives the same answer. Advanced. |
| `tree` | string |  |  |  | a Newick tree whose tips are the row names, in place of the inferred one. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `covarying` | any |  | column pairs at or under the E-value cutoff, best score first: 0-based columns, score, p-value, E-value, substitutions, how often the two bases can pair, the pairs seen, and how each sits beside the structure |
| `count` | number |  | how many pairs covary |
| `structurePairs` | any |  | every tested base pair of the structure in column order, with the same fields. Empty without a structure |
| `structureSupported` | number |  | how many base pairs of the structure covary |
| `stems` | any |  | the structure's stems: outer and inner columns, pairs, how many covary and how many never changed |
| `strongest` | any |  | the best-scoring covarying pair, or null when none passed |
| `substitutionPlot` | object or null |  | substitutions the tree needs in each compared column (1-based). A pair of quiet columns could not have covaried |
| `substitutionPlot.x` | number[] |  |  |
| `substitutionPlot.series` | object[] |  |  |
| `substitutionPlot.series[].name` | string |  |  |
| `substitutionPlot.series[].y` | (number or null)[] |  |  |
| `substitutionPlot.xLabel` | string |  |  |
| `substitutionPlot.yLabel` | string |  |  |
| `substitutionPlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `substitutionPlot.title` | string |  |  |
| `substitutionPlot.rules` | object[] |  |  |
| `substitutionPlot.rules[].y` | number |  |  |
| `substitutionPlot.rules[].label` | string |  |  |
| `explanation` | any |  | the reading of this run: conclusion, what it means, what to check next, interpretation, cautions and machinery |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "test_rna_covariation",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### test_stratified_counts

**Test stratified counts**: _Do these two factors go together within groups, and not only because the groups differ in both?_

Test whether two yes/no (or many-valued) factors go together once a third is held fixed, from a table of observations: a variant and a phenotype within ancestry groups, a treatment and an outcome within batches, a motif and a gene class within genomes. Runs the Cochran–Mantel–Haenszel test (asymptotic or exact) and returns the common odds ratio with its interval, every group's own table and odds ratio, the odds ratio with the groups ignored, and the Breslow–Day, Tarone and Woolf tests of whether the groups agree. The gap between the pooled and the within-group odds ratio is the confounding.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Observations are independent: related samples, repeated measures or clones counted separately make the p-value too small.
- The groups are the confounder. One that is not in the table is not held fixed.
- The common odds ratio means something only when the groups share one, which the homogeneity test is there to say.

**Does not:**
- The factors are read as unordered categories, at most 50 values each; there is no trend test and no covariate that is a number.
- A group in which everyone shares one value of either factor adds nothing, and is named.
- The odds ratio, the exact test and the homogeneity tests need two values in each factor.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `table` | string | **yes** |  |  | the observations: a header line, then one line per observation, or per combination with a count column. Tab- or comma-separated. |
| `row` | string |  |  |  | the column of the exposure: a genotype, a treatment. Left unset, the first column. |
| `column` | string |  |  |  | the column of the outcome. Left unset, the next column. |
| `stratum` | string |  |  |  | the column held fixed: ancestry, batch, species. Left unset, the next column. |
| `count` | string |  |  |  | a column saying how many observations each line stands for. Left unset, each line is one. |
| `row_level` | string |  |  |  | the value of the first factor the odds ratio is for. Left unset, the first in sorted order. Advanced. |
| `column_level` | string |  |  |  | the value of the second factor whose odds are compared. Left unset, the first in sorted order. Advanced. |
| `exact` | boolean |  | `false` |  | the exact conditional test, for small counts; the common odds ratio is then the conditional maximum likelihood estimate. |
| `alternative` | `"two.sided"` · `"greater"` · `"less"` |  | `"two.sided"` |  | whether an odds ratio on either side of 1 counts, or only one side. Values: two.sided (Either side of 1), greater (Above 1), less (Below 1). Advanced. |
| `correct` | boolean |  | `true` |  | subtract a half before squaring, as R does by default; it makes the test slightly more cautious. Only applies when exact is false. Advanced. |
| `conf_level` | number |  | `0.95` | 0.5–0.999 | the level of every interval; one minus it is also where a p-value is read as a finding. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `p` | number or null |  | p-value of the Cochran–Mantel–Haenszel test |
| `oddsRatio` | number or null |  | the common odds ratio within groups; empty when a factor has more than two values |
| `interval` | any |  | its confidence interval: low, high |
| `pooled` | any |  | the same comparison with the groups ignored: table, odds ratio with interval, chi-squared and p |
| `groups` | any |  | every group: its table, size, odds ratio with interval, and why it adds nothing when it does not |
| `agreement` | any |  | whether the groups share one odds ratio: Breslow–Day, Tarone's correction and Woolf; empty when fewer than two groups can say |
| `test` | any |  | the test in full: method, statistic, degrees of freedom, p, common odds ratio and interval |
| `explanation` | any |  | the derivation chain: conclusion, interpretation, cautions and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "test_stratified_counts",
  "arguments": {
    "table": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### translate_sequence

**Translate sequence**: _What protein does this DNA encode, under the genetic code chosen?_

Translate the subject DNA to protein (Biopython `Bio.Seq.translate` semantics). The SUBJECT is the selection when there is one, the named feature when `feature` is given, and the whole record otherwise: the `region` output says which, so never paste bases in to scope it.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The region translated is in frame, as the `region` output states.
- Biopython's translate semantics for ambiguity, stops and partial codons.

**Does not:**
- Translates what it is given; it does not find the reading frame or the start codon.

**Not read from this result:** A transform: the protein a reading frame encodes under the genetic code given, with nothing inferred.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `table` | number |  | `1` | 1–33 | NCBI genetic-code table id (1 = standard). |
| `to_stop` | boolean |  | `false` |  | stop at the first stop codon instead of emitting the stop symbol. |
| `cds` | boolean |  | `false` |  | strict CDS: require a length multiple of 3, a start codon and a terminal stop (errors otherwise). Advanced. |
| `feature` | string |  |  |  | translate this annotated coding feature by NAME instead of the selection (e.g. "ADH1"). A name the record does not annotate is refused with the names it does. |
| `reverse` | boolean |  |  |  | read the region as the reverse complement. Stated explicitly this always wins; left out, the selection's or the feature's own strand decides. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `protein` | string |  | the translated protein |
| `length` | number |  | protein length in residues |
| `region` | string |  | what was translated, and on which strand |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "translate_sequence",
  "arguments": {
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---
