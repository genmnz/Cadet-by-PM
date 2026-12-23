# Cadet

**A research and discovery engine for the life sciences, inside Claude. Free and private.**

Claude reasons well, but a melting temperature, a Gibson overlap or a ΔΔCq recalled from memory can be
fluent, confident and wrong. Cadet gives Claude <!-- COUNT:START -->394<!-- COUNT:END --> scientific
tools across <!-- DOMAINS:START -->61<!-- DOMAINS:END --> domains, <!-- VALIDATED:START -->343<!-- VALIDATED:END -->
of them validated against their field's reference software, so it computes the answer,
shows how it got there, and helps you find the question worth asking next.

## Discovery first

Cadet does more than run the tool you name. Its discovery tools flag what is unusual in a corpus
(restriction sites a genome avoids, genes whose codon usage their own genome does not explain, gene trees
that reject the species tree, published assay oligos drifting away from circulating genomes). They then
register each finding as a hypothesis and test it by falsification, with the false discovery rate
controlled. They also rank the next experiment by what it would teach, and check whether a paper already
reported the result.

## Proofreading built in

Every answer arrives as the synthesis block Cadet's experts designed for its workbench: **the
conclusion**, **what would undermine it**, and **how it was derived**, with every input and setting.
Every tool also declares its contract: its assumptions, its limits, what it was validated against, and
whether it uses the network or randomness. Claude checks its own story against the engine's before it
answers you. When a request cannot be answered (an unknown enzyme, a missing record), Cadet refuses by
name instead of returning an empty result that reads as an answer.

## Free and private

- No account, no API key, no price.
- What you send is used to compute that answer and is not kept.
- Tool arguments and results are never logged.
- No ads, no data sales, no training on your work.

## Every domain, and what it does in a day's work

<!-- PLUGIN:START -->

**🔬 Discovery & research**

- **Novelty discovery** (`/mcp/novelty-discovery`): Turn a hunch into a pre-registered test: flag what is unusual (restriction sites a genome avoids, codon-usage outliers, discordant gene trees, assay oligos drifting away from circulating genomes, annotations a predictor contradicts), run falsification programmes with the false discovery rate controlled, rank the next experiment by what it would teach, and check whether a paper already reported the finding.
- **Experimental design** (`/mcp/experimental-design`): Before the experiment: how many samples a t-test, ANOVA, proportion or RNA-seq design needs for the power you want, the effect size a pilot supports, and which candidates are best across competing objectives.
- **Public data & literature** (`/mcp/bio-connectors`): Pull the evidence in: search and fetch records from NCBI, EMBL-EBI, UCSC and UniProt; look up genes, variants, proteins, compounds, trials, ontologies and expression; search and screen the literature; extract the accessions and values a paper reports, verbatim.
- **BLAST & EMBL-EBI services** (`/mcp/ebi-remote-services`): BLAST your sequences or run EMBL-EBI aligners, then turn the hits into a tree or a similarity network; search and cluster your own protein set with no remote service.
- **Planning & decision support**: Decide what to do next: whether a target is worth pursuing and on whose evidence, which assembly chemistry to use and at what cost and risk, a complete knockout or knock-in package, the variants an expression trial needs, and a memory of the polymerase, primer window and host your lab uses.

**🌳 Evolution & genome biology**

- **Phylogenetics** (`/mcp/phylogenetics`): Build a tree the way a paper does: choose the substitution model, infer maximum-likelihood, Bayesian, distance or parsimony trees with support, test which candidate topologies the data reject, then compare, reroot, annotate and export them.
- **Selection (dN/dS)** (`/mcp/selection-dnds`): Measure selection on coding sequences: pairwise dN/dS, codon site and branch-site models that name the codons under positive selection, and the McDonald-Kreitman test within and between species.
- **Repeats & mobile elements** (`/mcp/repeats-mobile-elements`): Find what a sequence repeats and where a mobile element ends: tandem arrays, inverted repeats and palindromes, direct repeats, transposon ends with their target-site duplication, whether reads show the element present or excised, and telomeric ends.
- **Genetic code inference** (`/mcp/genetic-code`): Read which genetic code a genome really uses off its own sequence (mitochondria, ciliates, Mycoplasma, metagenomes) before translating, optimising or calling variant effects with the wrong one.
- **Gene finding** (`/mcp/gene-finding`): Annotate a raw prokaryotic or viral contig: protein-coding, tRNA, tmRNA and other non-coding RNA genes, ready for every other tool.
- **Population genetics** (`/mcp/population-genetics`): From a VCF and a population map: per-site statistics, linkage disequilibrium, Fst, nucleotide diversity, genotype PCA and ancestry proportions.
- **Codon pattern test**: Before reading meaning into CpG content, a motif or a run of rare codons in a gene: is it beyond what the gene's own protein and codon usage already explain?

**🧬 Cloning & construct design**

- **Plasmid map** (`/mcp/plasmid-editor`): See how often each enzyme cuts the map you are editing, to pick single and double cutters at a glance.
- **Digests & gels** (`/mcp/digest-gel`): Plan the diagnostic digest: sites (with star activity and methylation blocking), NEB buffer and temperature, the fragments, and a virtual gel lane or a whole plate before you pour one.
- **Ligation** (`/mcp/ligation`): Simulate a ligation or a one-pot restriction–ligation and see which products the ends allow.
- **Gibson & LIC** (`/mcp/gibson`): Plan Gibson, multi-insert and ligation-independent cloning: primers with Tm-matched overlaps, the assembled product, and combinatorial libraries member by member.
- **Golden Gate & MoClo** (`/mcp/golden-gate`): Golden Gate end to end: domesticate internal sites, add fusion-site primers, choose high-fidelity overhang sets or split points, check the parts, simulate the assembly and report it.
- **Recombination** (`/mcp/recombination`): Gateway BP/LR, Cre/loxP, integrases and homology arms: the product before the reaction is set up.
- **Assembly plans** (`/mcp/assembly-plan`): Simulate a multi-level assembly plan, each level's products becoming the next level's parts.
- **Annotation** (`/mcp/auto-annotate`): Find the known parts a sequence carries (origins, markers, tags, lox and att sites) and the iGEM part that matches it exactly.
- **Feature files** (`/mcp/file-format-compatibility`): Lay a GTF's features onto a record and see which ones do not fit.
- **Construct provenance** (`/mcp/provenance`): Recover what a construct was built from, compare two builds step by step, and write the build as a numbered bench protocol.
- **Submission & export** (`/mcp/interoperability`): Get a record out the door: NCBI GenBank and ENA submission sets, an Addgene deposit sheet, a publication-ready map.

**🔥 Primers, PCR & qPCR**

- **Primer design** (`/mcp/primer-designer`): Primers for every kind of PCR (standard, sequencing, bisulfite, degenerate and CODEHOP, LAMP), checked for structure, SNPs under the 3' end and specificity, laid out as a plate order.
- **PCR simulation** (`/mcp/pcr`): Run the PCR on paper: product, RT-PCR, fusion and multiplex PCR, and the thermocycler program to run it.
- **Melting temperature** (`/mcp/tm-conditions`): An oligo's Tm in your buffer, step by step, and a molecule's full melt profile with its HRM peaks.
- **qPCR & digital PCR** (`/mcp/qpcr`): From assay design to the figure: TaqMan and Scorpion checks, Cq calling, ΔΔCq with propagated uncertainty, reference-gene ranking, melt curves, RDML and EDS runs, ddPCR droplet gating and a MIQE checklist.
- **Fragment analysis** (`/mcp/fragment-analysis`): Size each peak of a capillary fragment run against its own size standard.

**✂️ Genome editing & mutagenesis**

- **CRISPR** (`/mcp/crispr`): Design and score guides (DeepHF, DeepSpCas9), survey off-targets, fold the guide, plan pooled libraries, analyse screens, and quantify edits from traces with TIDE-style decomposition.
- **Mutagenesis** (`/mcp/mutagenesis`): Primers for point, multi-site, indel, codon-tiling and saturation mutagenesis, and the predicted effect of the change.

**🎛️ Expression & synthetic biology**

- **Sequence optimisation** (`/mcp/optimize`): Make a gene synthesizable and expressible: optimise under constraints, scrub restriction sites and cryptic splice sites, check every invariant still holds, and plan the gene-fragment order.
- **Codon usage** (`/mcp/codon-usage`): Score CAI and rare codons against a host, compare codon usage, fetch or build a codon table from your own CDSs.
- **Back-translation** (`/mcp/back-translate`): Turn a protein into DNA for a chosen host.
- **RBS & operons** (`/mcp/rbs-operon`): Score the RBS in front of a start codon, design a 5'UTR for a target strength, lay out an operon, and find G-quadruplexes in a promoter or UTR.
- **Genetic circuits** (`/mcp/circuits`): Compile a logic function (named gate, truth table or Verilog) into characterised repressor gates with predicted dynamics.
- **DNA origami & nanotech** (`/mcp/dna-origami`): Route scaffolds and staples for rectangles and wireframes, export to oxDNA and simulate, and model strand equilibria and strand-displacement networks.
- **Barcodes & indexes** (`/mcp/barcode-design`): Design index sets with guaranteed error correction, check color balance and hopping risk, demultiplex reads, and export the order sheet or SampleSheet.
- **In-situ probes** (`/mcp/ish-probes`): Probe sets for FISH, HCR v3.0, padlock, MERFISH and Xenium panels, screened for off-target binding.

**📈 Sequencing, reads & verification**

- **Sanger traces** (`/mcp/chromatogram`): Read the chromatogram: trim, re-call bases and mixed bases, build a contig or consensus, find indels, and measure base editing.
- **Verification & lab notebook** (`/mcp/splicecraft`): Verify a clone against its design read by read, tell a bad clone from a bad run, classify grammar parts, and keep the notebook and enzyme collections.
- **Alignment** (`/mcp/msa-and-sanger-compare`): Pairwise and multiple alignment, reads against a reference, redundancy and PCA of an alignment, profile HMMs built and searched, and whether an RNA alignment's covariation supports its structure.
- **Read mapping** (`/mcp/read-mapping`): Trim reads, map them to a reference, or assemble them with no reference.
- **BAM & SAM** (`/mcp/alignment-bam`): Open a window of a BAM or SAM: reads, depth, pairing, and how well they agree with the reference.
- **Contamination screen** (`/mcp/contamination-screen`): Screen for vector, adapter and primer contamination against UniVec, and mask what a search should not seed on.
- **Methylation & base modification** (`/mcp/base-modification`): Methylation from every kind of read: nanopore and PacBio MM/ML tags by strand and haplotype, bisulfite and EM-seq with read-position bias checks, PacBio kinetics (m6A, m4C, 5mC), per-molecule patterns, and the motifs a genome's methyltransferases mark.
- **Dot plots** (`/mcp/dotplot`): Compare two sequences, or many, at a glance for repeats, inversions and rearrangements.
- **Sequence properties** (`/mcp/sequence-properties`): Molecular weight under the record's own topology, GC and AT, and the per-symbol census.
- **cgMLST typing** (`/mcp/cgmlst`): Call a strain's core-genome MLST allelic profile against a scheme, for outbreak typing.

**🧫 Genomics & transcriptomics**

- **Variants** (`/mcp/vcf`): Read a VCF, summarise it, predict each variant's consequence, and apply a call to the sequence.
- **Copy number** (`/mcp/cytogenomics-array`): Segment copy number, call gains and losses, LOH, mosaicism and somatic changes, split alleles, and annotate and browse the regions.
- **RNA-seq & enrichment** (`/mcp/rnaseq-de`): Differential expression, then over-representation, GSEA and CAMERA on gene sets you can resolve by name.
- **Splice junctions** (`/mcp/splice-junctions`): Which introns RNA reads splice out, which compete, and which clusters change between groups.
- **RNA editing** (`/mcp/rna-editing`): Positions where the RNA reads differently from the genome, and what each change does to the protein.
- **Ribosome profiling** (`/mcp/ribosome-profiling`): P-site offsets, 3-nt periodicity, the ORFs a transcript actually translates, frameshifts, stop-codon read-through and short ORFs, and the ping-pong signature of small RNAs.

**🧩 Proteins, structures & proteomics**

- **Protein properties** (`/mcp/protein-analysis`): Mass, pI, charge and hydropathy profiles, signal peptides, transmembrane topology and disorder.
- **Domains & motifs** (`/mcp/protein-domains`): Domains by CDD, SMART, Pfam-style HMMs and DELTA-BLAST, short linear motifs, membrane profile and annotated residue sites.
- **Protease digest** (`/mcp/protease-digest`): Which peptides an enzyme (trypsin and dozens more) leaves, with masses and coverage.
- **Proteomics** (`/mcp/proteomics`): Peptide and fragment masses, isotope envelopes, spectrum scoring from MGF and mzML, protein inference (including Bayesian) and target-decoy q-values.
- **Antibodies** (`/mcp/antibody`): Number and type a chain, find CDR canonical classes and liabilities, humanise or graft CDRs, compare antibodies and read position frequencies.
- **Structure comparison** (`/mcp/structure-comparison`): Do two chains or complexes share a fold (TM-score), what core a whole family shares, whether a model complex docks like the native one (CAPRI), and which known structures share a chain's fold.
- **Structure files & complexes**: Read a PDB or mmCIF file, and see which antibody residues touch which antigen residues, how close, and how.

**⚗️ Chemistry**

- **Cheminformatics** (`/mcp/cheminformatics`): Assess, compare and cluster molecules; tautomers, protonation states and conformers; scaffolds, R-groups, matched pairs and activity cliffs; reactions with atom maps; library search and chemical-space maps.

**🧪 Cells & the bench**

- **Flow & mass cytometry** (`/mcp/flow-cytometry`): From FCS to answer: QC, compensation and spectral unmixing, auto-gating, FlowSOM clustering, batch normalisation, CyTOF bead normalisation and debarcoding, cell cycle, proliferation and differential abundance.
- **Bench calculations** (`/mcp/bench`): Dilutions, serial dilutions, mass to moles and copies, master mixes, and buffers with their pH at your temperature.

**🧰 Everyday work, pipelines & figures**

- **Everyday sequence work**: The small things asked fifty times a day: translate, reverse-complement, GC, ORFs, RNA folding, bacterial promoters and terminators, FASTQ QC.
- **Pipelines & checks**: Chain tools into one reproducible call, and put the checks inside it: a value against a threshold, every row against a rule, filters, summaries and branches.
- **Figures**: An alignment, a gel or a tree drawn by the engine, ready for a slide.
- **Getting data in**: Bring records into a call: the bundled samples, the files you sent, and what each holds.
<!-- PLUGIN:END -->

## What this plugin contains

- The Cadet MCP server: `https://cadett.vercel.app/mcp` (Streamable HTTP, no authentication)
- A skill that teaches Claude to name the molecule each tool works on, find the right tool, use the
  discovery tools, and report results with their conclusion, caveats and method

## Only need one field?

The plugin connects the full server. To give Claude one field's tools instead, point the connector at
that domain's endpoint, for example `https://cadett.vercel.app/mcp/novelty-discovery`,
`https://cadett.vercel.app/mcp/qpcr` or `https://cadett.vercel.app/mcp/crispr`.

The MIT licence in this folder covers the plugin itself — this manifest and skill. The engine behind
the URL is proprietary software by Project Melad, offered as the hosted service above.

Every tool, with the question it answers: https://github.com/genmnz/Cadet-by-PM#-every-domain-every-tool ·
Documentation: https://cadet.by-pm.workers.dev/docs/api/mcp ·
Privacy: https://cadet.by-pm.workers.dev/privacy ·
Support: https://github.com/genmnz/Cadet-by-PM/issues
