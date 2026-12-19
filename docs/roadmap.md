# Coming to Cadet: nine new domains

Opened on 2026-12-18. **None of them are served by `https://cadet.by-pm.workers.dev/mcp` yet.** The
[tool reference](tools/README.md) lists only what the live server serves, and it gains each domain's tools
on the first daily refresh after that domain deploys. This page says what is coming, why, and how far
along each domain is.

## Why these nine

We counted every tool, database and method used by the 270 published
[Claude Conjectures](https://conjectures.claude.com) experiments, then ranked the capabilities Cadet lacked
by how many of those experiments need them. These nine came out on top and can be built to Cadet's
standard: each engine is a faithful port of the field's reference program, graded against that program's
own output before it ships.

## Status at a glance

| Domain | Question it answers | Experiments that need it | State | First tool |
|---|---|---|---|---|
| [Genetic code inference](#genetic-code-inference) | Which amino acid does each codon actually encode in this organism? | 64 of 270 | 🟢 Engine built | — |
| [Base modification](#base-modification) | What fraction of reads carry a modified base at each position? | 57 of 270 | 🟡 Being built | `call_base_modifications` |
| [Structure comparison](#structure-comparison) | Do two structures share a fold, how much of it, and which residues correspond? | 44 of 270 | 🟡 First engine built | `align_structures` |
| [Selection (dN/dS)](#selection-dnds) | Is this gene under purifying, neutral or positive selection? | 45 of 270 | ⚪ Planned | — |
| [Repeats & mobile elements](#repeats--mobile-elements) | What repeats does this sequence carry, and where does a mobile element begin and end? | 48 of 270 | ⚪ Planned | — |
| [Splice junctions](#splice-junctions) | Which introns are spliced out, how often, and joined to what? | 37 of 270 | ⚪ Planned | — |
| [Ribosome profiling](#ribosome-profiling) | Where are ribosomes on this transcript, and in which frame? | 30 of 270 | ⚪ Planned | — |
| [Gene finding](#gene-finding) | Where are the protein and tRNA genes on this unannotated contig? | 20+ of 270 | ⚪ Planned | — |
| [RNA editing](#rna-editing) | Where does the RNA differ from the DNA that encodes it? | 17 of 270 | ⚪ Planned | — |

🟢 engine built and graded, not deployed yet · 🟡 partly built · ⚪ specified, not started.
A tool name listed above is the one the engine uses now. It is final once it appears in the
[tool reference](tools/README.md).

## Genetic code inference

**The question:** which amino acid does each codon decode as in *this* organism?

Every tool that translates a sequence, optimizes codons or predicts a variant's protein effect takes the
genetic code as given: the code you choose, or the standard code by default. For a mitochondrion, a
ciliate, *Mycoplasma*, a phage or a metagenome contig, that is a guess, and a wrong code gives a different
protein. This domain reads the code from the sequence itself, by aligning its proteins to conserved
protein families and seeing which amino acid each codon lines up with. It then hands that code to every
downstream tool.

**Method:** a faithful port of Codetta (Shulgina & Eddy, *eLife* 2021), which aligns the translated
sequence to Pfam profile HMMs with HMMER 3, then scores each codon against all 27 published NCBI codes.

## Base modification

**The question:** at each position of a reference, what fraction of the reads that cover it carry a
modified base (5mC, 5hmC, 6mA, 4mC and others), on which strand, and how confident is each call?

This reads the modification tags that nanopore and PacBio basecallers write into BAM files (`MM`, `ML`,
`MN`), on both strands, and reports per-site frequencies. It complements Cadet's existing bisulfite primer
design and restriction-enzyme methylation sensitivity, which work before sequencing. This works on the
reads afterwards.

**Graded against:** the SAMtags specification and htslib's own modification tests, and minimod's
frequency output.

## Structure comparison

**The question:** do two protein structures share a fold, how much of it, and which residues correspond?

This gives the TM-score (normalized by each chain), the RMSD over the aligned core, the residue-by-residue
structural alignment, and the rotation and translation that superpose one chain on the other. It works
on structures you have or fetch (PDB, mmCIF, or a predicted model). It does not predict structures. Fold
search against structure databases is planned as a later step.

**Graded against:** the TM-align program. Pairwise protein alignment is built.

## Selection (dN/dS)

**The question:** is this coding sequence under purifying, neutral or positive selection?

This estimates the ratio of non-synonymous to synonymous substitution rates (dN/dS, Ka/Ks, pN/pS) between
two sequences, across a codon alignment, along the branches of a tree, or within a population. It will
offer both counting methods (Nei–Gojobori) and maximum likelihood, so the two can be compared.

## Repeats & mobile elements

**The question:** what repeated structure does this sequence carry, and where does a mobile element begin
and end?

This finds tandem arrays, inverted repeats and palindromes, and direct repeats flanking an insertion. It
also marks transposon ends: terminal inverted repeats and the target-site duplication they left behind.
Genome-wide masking against large repeat libraries is out of scope for now.

## Splice junctions

**The question:** from RNA reads aligned to a locus, which introns are spliced out, how often, and joined
to what?

This counts junction reads, detects trans-splicing (an exon or spliced leader joined to another gene), and
measures exon inclusion and intron retention. It works per locus on reads that are already aligned.

## Ribosome profiling

**The question:** where are ribosomes on this transcript, in which frame, and does the pattern show a
frameshift, read-through or an unannotated ORF?

This builds a per-codon occupancy track from footprint reads, with P-site offsets and 3-nt periodicity.
It also covers the read-end analyses that small-RNA and tRNA-seq data share (cut sites, ping-pong pairs).

## Gene finding

**The question:** where are the protein-coding and tRNA genes on an unannotated prokaryotic or viral
contig, with what start codon, frame and confidence, and under which genetic code?

This is the step that turns a raw contig into something every other Cadet tool can work on (BLAST,
domains, codon usage, dN/dS). It pairs naturally with genetic code inference.

## RNA editing

**The question:** at which positions do RNA reads disagree with the DNA in a consistent, strand-specific
way that is not a SNP, a sequencing error or a mapping artefact, and what does each edit do to the
protein?

This calls C-to-U, U-to-G, A-to-I and insertion editing from RNA reads, compared against DNA from the
same sample where it is available.
