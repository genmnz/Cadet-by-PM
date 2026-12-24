# What do you want to do? A task-to-tool index

Every row is something a scientist says at the bench, the tool that answers it, and what that tool
needs from you. The tool names are the ones the live server serves, checked against its own
`tools/list` on 2026-12-24; nothing here was written from memory.

Tools take the molecule as `_subject` (one of `sequence`, `accession` + `source`, `sample` or
`file`), except where the row says otherwise.

**A row that asks for several records, or for a trace, still works without a project.** Pass them in
`_files`, each with a `name`, and name them in the argument that wants them — `fragments`, `parts`,
`cds`, `sequences`, `design`, `result`, or `document` for a chromatogram. Worked examples are under
[More records: `_files`](protocol.md#more-records-_files). A refusal saying no project is open means
no file was named, not that the endpoint cannot do it.

**Before you compare a coordinate or a unit with another tool's**, read
[Coordinates, units and the conventions behind them](protocol.md#coordinates-units-and-the-conventions-behind-them).
Cut sites and features are 0-based, a fragment's `end` is exclusive where a feature's is inclusive,
alignment spans are 1-based, `gc_content` reports a fraction where `record_composition` reports a
percentage, and `convert_mass_moles` answers in picomoles unless told otherwise. Each of those was
established by calling the tool on an input whose answer was known in advance.

The calling contract is in
[protocol.md](protocol.md); every argument and output is in [tools/](tools/README.md); three worked
examples are in [quickstart.md](quickstart.md).

## Look something up

| I want to … | Tool | What it needs |
|---|---|---|
| Get a plasmid or gene by its accession | `fetch_record` | `accession` plus the archive in `source` |
| Find an accession when I only know the name | `search_records` | `query` as free text |
| Look up a gene record, its coordinates or its expression | `lookup_gene` | `query` and a `source` such as `ncbi-gene` or `ensembl` |
| Look up a protein, its domains or its structure | `lookup_protein` | `query` and a `source` such as `uniprot` |
| Look up a variant's frequency or clinical call | `lookup_variant` | `query` and a `source` such as `clinvar` or `gnomad` |
| Find papers on a question | `search_literature` | `query` and a `source` such as `pubmed` |
| Read a paper's full text | `fetch_article` | `id`, a PMCID or PMID; Europe PMC's open-access subset only |
| See which databases are reachable | `list_databases` | nothing |

## Read a sequence

| I want to … | Tool | What it needs |
|---|---|---|
| Reverse-complement it | `reverse_complement` | the record in `_subject` |
| Translate it to protein | `translate_sequence` | the record; `feature` or a selection scopes it |
| Get its GC content, whole or in a window | `gc_content` | the record |
| See what it is made of, base by base | `record_composition` | the record |
| Find its open reading frames | `find_orfs` | the record; both strands, origin-spanning when circular |
| Find genes on a raw contig | `find_genes` | the record; prokaryotic, Prodigal plus tRNA models |
| Name the known features on it | `auto_annotate` | the record; exact match, local alignment or both |
| Find its repeats, inverted repeats and tandem arrays | `find_repeats` | the record |
| Compare it with itself or another as a dot plot | `dot_plot` | the record |
| Work out which genetic code it uses | `infer_genetic_code` | the record |

## Cut and clone

| I want to … | Tool | What it needs |
|---|---|---|
| Find where my enzymes cut | `find_restriction_sites` | the record and `enzymes` |
| Count cuts per enzyme, to find the single cutters | `enzyme_cut_counts` | the record and `enzymes` |
| Get the real fragments, with their overhangs | `digest_fragments` | the record and `enzymes` |
| Check the host's methylation will not block the cut | `check_methylation_block` | the record and `enzymes` |
| Check for star-activity sites under the wrong buffer | `find_star_sites` | the record and `enzymes` |
| Pick the buffer and temperature for the digest | `digest_reaction_conditions` | `enzymes` |
| Run the fragments out on a gel | `run_gel_plate` | `lanes`, each one a list of `[bp, form]` bands |
| Ligate fragments by their overhangs | `ligate_fragments` | the fragments in `_files` |
| Assemble by Gibson, NEBuilder or In-Fusion | `gibson_assemble` | fragments that already share terminal homology |
| Design the primers that create that homology | `design_gibson_primers` | the `fragments`, in assembly order |
| Assemble with a Type-IIS enzyme (Golden Gate, MoClo) | `golden_gate_assemble` | the parts in `_files` |
| Check my parts for internal Type-IIS sites first | `check_golden_gate_parts` | the parts and the enzyme |
| Remove an internal site without changing the protein | `domesticate_part` | `cds_start`, `cds_end`, and a codon table as `table_tsv` (a host name is refused here) |
| Design a high-fidelity overhang set | `design_overhang_set` | `size`, and a `dataset` such as `BsaI-HFv2` |
| Score the overhang set I already have | `score_overhang_fidelity` | `overhangs` |
| Recombine by Gateway, Cre/loxP or an integrase | `recombine` | the molecules and the method |
| Cut and ligate in one pot | `restriction_ligate` | the inputs and the enzymes |
| Compare every assembly chemistry against my parts | `rank_strategies` | the parts |

## Primers and PCR

| I want to … | Tool | What it needs |
|---|---|---|
| Design a primer pair to amplify this | `design_primers` | the record; `target_tm` optional |
| Search the record for the best pairs in a window | `design_primer_pairs` | the record and the size, Tm and GC windows |
| Get an oligo's melting temperature, with the working | `melting_temperature` | `oligo`; set `conditions` to your buffer |
| Check where a primer anneals on my plasmid | `primer_check` | the record and `primer` |
| Check my primers do not bind elsewhere | `check_primer_specificity` | the primer pair, and your own contact email, which EBI requires |
| Check for SNPs under my primers | `find_primer_snps` | `assembly` (`hg38`, `mm39` …) and `position` as `chr:pos`, a string, plus `forward` and `reverse` |
| Simulate the PCR | `pcr_amplify` | the template record, `forward` and `reverse` |
| Join fragments by overlap-extension PCR | `fusion_pcr` | fragments sharing terminal homology |
| Plan the cycling programme for a named enzyme | `plan_thermocycler_program` | `amplicon_bp`, `gc_percent`, `anneal_c` |
| Scale one reaction into a master mix | `plan_master_mix` | `reactions` and `reaction_volume` |
| Fold my oligos and check them against each other | `screen_oligo_structure` | `oligos` |
| Screen a whole primer pool for dimers and off-products | `multiplex_pcr` | the pool and the templates |
| Design primers for a point mutation | `design_mutagenesis_primers` | `cds` and `mutation`, such as `K3A` |
| Design primers that delete, insert or replace residues | `design_indel_primers` | the CDS and the edit |
| Design a walk of sequencing primers over a region | `design_sequencing_primers` | the record and the region |
| Design degenerate primers from an alignment | `design_degenerate_primers` | an alignment, not a single sequence |
| Design LAMP primer sets | `design_lamp_primers` | the record |

## Design a construct

| I want to … | Tool | What it needs |
|---|---|---|
| Optimise a sequence under real constraints | `optimize_sequence` | the record and the constraints or objectives |
| Give me expression variants of one protein | `design_expression_variants` | `cds`, `postures` (`max_cai`, `match_usage`, `harmonize` …) and a whole codon table as `host_table_tsv`, covering every amino acid |
| Back-translate a protein for a host | `back_translate` | `protein` and a `host` |
| Score the codon usage of a CDS | `codon_usage_analysis` | the record, in frame |
| Fetch a real codon-usage table for an organism | `codon_table_fetch` | the organism |
| Remove forbidden sites by silent edits | `scrub_restriction_sites` | `dna`, `protein`, and a codon table as `table_tsv`; it takes no `enzymes` |
| Design a ribosome-binding site to a target strength | `design_rbs` | the CDS and `target_strength` |
| Score the RBS already in front of my start codon | `score_rbs` | the record and `start_pos` |
| Stack several CDSs into an operon | `assemble_operon` | the CDSs in `_files`, named in `cds` in order |
| Check a cryptic promoter has not appeared | `scan_sigma70_promoters` | the record |
| Check I have not spelled a splice site | `scan_splice_sites` | the record |
| Check a vendor can actually synthesise it | `check_manufacturability` | the record and the vendor |
| Design a genetic circuit from a logic function | `design_genetic_circuit` | the function, as a gate, truth table or Verilog |

## CRISPR

| I want to … | Tool | What it needs |
|---|---|---|
| Design and score guides | `crispr_design_guides` | the record; `nuclease` defaults to SpCas9 |
| Count every guide's off-targets in one pass | `survey_off_targets` | the spacers and the sequence |
| Look at one guide's off-target sites | `search_off_targets` | the spacer and the sequence |
| Screen spacers before accepting them | `screen_guides` | the spacers |
| Fold the guide against its scaffold | `fold_guide` | the spacer and the scaffold |
| Build the whole knockout package | `design_knockout_package` | the target record, `target_start`, `target_end`, `arm_length` and `screen_flank`, with enough flank either side |
| Turn targets into an orderable oligo pool | `crispr_design_library` | the annotated record and the vector overhangs |
| Quantify an edit from Sanger traces | `crispr_quantify_edits` | both traces in `_files`, named in `control` and `edited`, plus `guides` |
| Quantify base editing from one trace | `quantify_base_editing` | the trace in `_files`, named in `document`, plus the `guide` |
| Call hits from a pooled screen | `crispr_analyze_screen` | the per-guide `read_counts`, the two gene lists, and `control_columns` naming the T0 column |

## Sanger and reads

| I want to … | Tool | What it needs |
|---|---|---|
| Call the bases from a trace | `call_bases_from_trace` | the .ab1 in `_files`, named in `document` |
| Call mixed bases, for a second allele | `call_mixed_bases_from_trace` | the trace, as above |
| Trim the low-quality ends | `trim_trace` | the trace, as above |
| Merge reads into a consensus | `consensus_from_traces` | one or two traces in `_files`, named in `forward` and `reverse` |
| Assemble a contig from several reads | `assemble_sanger_contig` | the reads, named with the forward and reverse suffixes it expects (`_F`, `_R`) |
| Check a sequencing result against my design | `verify_construct` | both records in `_files`, named in `design` and `result` |
| Draw the trace as a figure | `draw_trace` | the trace, as above, and the window |
| Check reads for an indel | `detect_trace_indel` | the trace, as above |
| Map reads to a reference | `map_reads` | the reads and the reference |
| Trim adapters off FASTQ reads | `trim_reads` | the FASTQ |
| Run FastQC on my reads | `fastq_qc` | the FASTQ |

## qPCR and dPCR

| I want to … | Tool | What it needs |
|---|---|---|
| Fold change between treated and control | `relative_expression` | `ct_table`, `groups`, `reference_group`, and `reference_gene` unless you set `model: delta_ct` |
| Read Cq off the amplification curves | `call_cq` | `curves`, one row per reaction |
| Which reference gene is actually stable | `rank_reference_genes` | `cq_table` with Target, Sample and Cq columns |
| Absolute concentration from a dPCR run | `quantify_dpcr` | `wells` as a table of text, one row per well |
| Classify ddPCR droplets myself | `classify_droplets` | two amplitude columns, Ch1 then Ch2, one row per droplet |
| Melt curves to a melting temperature | `analyze_melt_curves` | the curves |
| Design a qPCR assay with a probe | `design_qpcr_assay` | the record |
| Can these assays share a tube | `check_qpcr_multiplex` | the assays |
| Read my instrument's RDML or EDS export | `read_rdml_run` | the file |
| Propagate the uncertainty properly | `propagate_uncertainty` | `expression`, and `variables` as text, each with its mean and SD |
| Fill in the MIQE checklist | `miqe_checklist` | your answers |

## Protein

| I want to … | Tool | What it needs |
|---|---|---|
| Molecular weight, pI and stability | `protein_properties` | `protein` |
| Digest it in silico | `protein_digest` | `protein` and the protease |
| Mass and m/z of a peptide | `peptide_mass` | the peptide in `sequence`, optionally with ProForma tags |
| Transmembrane topology | `protein_topology` | `protein`, but the HMM-TM model loads only in the workbench, so this one refuses over the endpoint |
| Domains and families | `scan_protein_domains` | `protein`, and your own `email`, which EBI requires as an abuse contact |
| Signal peptide cleavage site | `protein_signal_peptide` | `protein` |
| Disorder along the sequence | `protein_disorder_metapredict` | `protein` |
| Number an antibody and name its CDRs | `number_antibody` | the variable-domain sequence |
| Humanise an antibody | `humanize_antibody` | the variable domain |
| Score a substitution with a protein language model | `score_variant_effect` | the protein and the substitutions |

## Trees and populations

| I want to … | Tool | What it needs |
|---|---|---|
| Align several sequences | `align_sequences` | `sequences`, two or more |
| Build a tree from the alignment | `build_tree` | three or more aligned records, in `_files` and named in `sequences` |
| Pick the substitution model first | `select_substitution_model` | `sequences`, the aligned sequences as plain strings |
| Compare two trees, or make a consensus | `compare_trees` | the trees |
| Draw the tree | `draw_tree` | the tree |
| Re-root, prune or ladderize it | `transform_tree` | the tree |
| Estimate dN/dS | `estimate_dn_ds` | `sequences`, already aligned in frame, or `alignment_fasta` |
| Test for positive selection at sites | `codon_site_models` | the codon alignment, as `alignment_fasta` or records named in `sequences` |
| Diversity and Tajima's D along a chromosome | `population_diversity` | the `vcf` as text, with its genotype columns |
| Differentiation between populations | `population_fst` | the `vcf`, and `populations` as a table whose header starts with `sample` |

## Barcodes and pools

| I want to … | Tool | What it needs |
|---|---|---|
| Design a barcode set with a distance guarantee | `design_barcodes` | `length` and `min_distance` |
| Check the set I already have | `audit_barcodes` | `barcodes` |
| Will this pool actually sequence | `check_index_pool` | `pool`, and the `instrument` or `kit` |
| Will the sequencer see these indexes | `check_color_balance` | the indexes and the chemistry |
| Assign reads to their index | `demultiplex_reads` | the reads and the index set |
| Write the set out as an order sheet | `export_barcodes` | the set and the format |

## Assays and curves

| I want to … | Tool | What it needs |
|---|---|---|
| Get an IC50 or EC50 with its interval | `fit_dose_response` | `table`: dose, response and, for several compounds, a name column |
| Get Km, Vmax or the inhibition mechanism | `fit_enzyme_kinetics` | `table` of initial rates |
| Get a growth rate, lag and doubling time | `fit_growth_curves` | `table` of time and optical density |
| Read ELISA concentrations off a standard curve | `quantify_standard_curve` | `table` of standards and samples |
| See whether a ligand shifts a protein's melting point | `fit_thermal_shift` | `table` of temperature and fluorescence |

## Images

| I want to … | Tool | What it needs |
|---|---|---|
| See what a microscope file holds | `describe_microscopy_image` | the image in `_files`, named in `image` |
| Count nuclei and measure each cell | `analyze_microscopy_image` | the image in `_files`, named in `image` |
| Compare images measured the same way | `compare_microscopy_images` | the images in `_files`, named in `images` |
| Measure a z-stack in 3-D | `analyze_microscopy_volume` | the stack in `_files`, named in `image` |
| Follow cells through a movie | `track_microscopy_movie` | the movie in `_files`, named in `image` |
| Size the bands on a gel photograph | `read_gel_image` | the photo in `_files`, named in `document`; the ladder and its lane |

## Single cells, metabolites and variant scans

| I want to … | Tool | What it needs |
|---|---|---|
| See what a single-cell file holds | `describe_single_cell_file` | the matrix in `_files`, named in `document` |
| Cluster cells and name the cell types | `analyze_single_cells` | the matrix in `_files`, named in `document` |
| Turn LC-MS runs into a feature table | `find_metabolite_features` | centroided mzML files in `runs` |
| Find the ions that differ between groups | `compare_metabolite_groups` | the feature `table` and `groups` |
| Name an ion by its mass, or by its MS/MS spectrum | `annotate_metabolite_masses`, `match_metabolite_spectrum` | `mz`; for a spectrum also `intensity` and `precursor_mz` |
| See which pathways changed | `score_metabolite_pathways` | the tested `ions` |
| Score every variant of a mutational scan | `score_variant_scan` | `counts` per variant and timepoint |
| Combine the replicates of a scan | `combine_scan_replicates` | `replicates`: the score tables one after another, separated by `---`, each with `variant`, score and standard-error columns |
| Check a library against its design | `check_library_coverage` | `design` and `scores` |
| Group proteins into families | `cluster_proteins` | `proteins` as FASTA |

## At the bench

| I want to … | Tool | What it needs |
|---|---|---|
| Solve C1V1 = C2V2 | `solve_dilution` | leave the unknown of the four empty |
| Plan a serial dilution | `plan_serial_dilution` | `stock_concentration` and `tube_volume` |
| Nanograms to femtomoles, or back | `convert_mass_moles` | the record and either `mass` or `amount` |
| Make a buffer at the pH it will be used at | `plan_buffer` | the buffer, pH and temperature |

## Show it and hand it on

| I want to … | Tool | What it needs |
|---|---|---|
| Export the map as an SVG | `export_map_svg` | the record |
| Draw the gel as a photograph | `draw_gel` | `lanes`, each `{name, lengths: [bp, …]}` |
| Draw a block of the alignment | `draw_alignment` | the alignment and the block |
| Convert a tree between formats | `export_tree` | the tree and the target format |
| Fill in Addgene's deposit sheet | `build_addgene_deposit` | `genbank`, and your `answers` for its drop-downs |
| Build an ENA or GenBank submission | `build_genbank_submission` | the record and its source modifiers |
| Chain several tools into one call | `run_workflow` | the graph of nodes and wires |
| See the starter workflows | `list_workflow_templates` | nothing |

## How much of this was checked by running it

**All 157 rows have been called against the live server.** The 21 under *Assays and curves*, *Images* and
*Single cells, metabolites and variant scans* were added on 2026-12-24 and each ran on real published data. Of the
other 136, 23 went first — every sixth row, counted
down the table in the order above, chosen that way before any of them was run so the sample could
not be picked for being easy — and the remaining 113 followed, each with the arguments its own input
schema declares. The point of the second pass was not a real answer from every tool, which several
cannot give without real data, but confirmation that the arguments in the row are the ones the
server accepts, and that someone with no open project can get that far.

**39 rows were wrong and have been corrected: 11 of the first 23, and 28 of the other 113.** The
first 23 are accounted for in the commit that added this file: six named the wrong argument, three
claimed an open project was needed, one needed a contact email, and in one the test input was wrong
rather than the row. The 28 from the second pass:

| what was wrong | rows | examples |
|---|---|---|
| **the row wrongly implied an open project** | 12 | every Sanger trace tool, and the rows that take several records. Pass the .ab1 in `_files` and name it in `document` and they all run: `trim_trace`, which the first pass recorded as unreachable, returns a trimmed read. That correction is the second pass's own, against the first pass's claim |
| the row was short of a required argument | 6 | `relative_expression` also needs `reference_gene`; `crispr_analyze_screen` needs `control_columns`; `design_knockout_package` needs its target span and arm length; `scrub_restriction_sites` needs a codon table and takes no `enzymes` |
| the row named the wrong argument or the wrong type | 4 | `find_primer_snps` wants `position` as the string `chr:pos`; `select_substitution_model` wants plain sequences, not records; `draw_gel` wants `{name, lengths}` objects where `run_gel_plate` wants lists |
| the row did not say what shape the table must be | 3 | `rank_reference_genes` needs Target, Sample and Cq columns; `classify_droplets` needs Ch1 then Ch2, one row per droplet; `population_fst` needs a `sample` header |
| the tool needs something only you can give | 1 | `check_primer_specificity` needs a contact email, which EBI requires as an abuse contact |
| the tool cannot run here at all | 1 | `protein_topology`, below |
| the wording was loose | 1 | `peptide_mass` takes a peptide, with ProForma tags allowed |

**Two rows cannot be run over this endpoint at all, and say so rather than being dropped:**
`protein_topology`, whose HMM-TM model is fetched by the workbench and never by the server, and
`fetch_article` for anything outside Europe PMC's open-access subset.

**What this does and does not tell you.** Every tool name resolves against the live catalogue and
every row's arguments have now been put to the server and accepted, bar the two named above, so no
row sends you at a tool that does not exist or an argument it does not take. What a passing call does not prove is that the tool
answers the task in the left-hand column well, or that the defaults suit your molecule: for that,
read the tool's own page under [tools/](tools/README.md).
