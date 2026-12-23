# 📈 Sanger, sequencing & verification

_Trace reading, base calling, construct verification, read QC and alignment to a reference._

29 tools. Generated from the live server by `scripts/catalogue.py`; do not edit by hand. How to call any of them: [protocol](../protocol.md). All sections: [index](README.md).

## Contents

| Tool | What it answers |
|---|---|
| [`adopt_trace_calls`](#adopt_trace_calls) | Replace the open read's calls with TraceTuner's. |
| [`analyze_splice_junctions`](#analyze_splice_junctions) | Which introns do these RNA reads splice out, how often, on which strand, are they annotated, which ones compete for a splice site, which alternative-splicing events does the annotation hold, for full-length reads, whi… |
| [`call_base_modifications`](#call_base_modifications) | How modified is each CpG (or other context) in this region, on each strand and haplotype, according to these reads' MM/ML calls? |
| [`call_bases_from_trace`](#call_bases_from_trace) | What bases does the signal call, independent of the instrument's calls? |
| [`call_bisulfite_methylation`](#call_bisulfite_methylation) | What fraction of reads reads each cytosine of this region as methylated, per context and strand, in this bisulfite or EM-seq library? |
| [`call_mixed_bases_from_trace`](#call_mixed_bases_from_trace) | Where does a second allele sit under the primary call? |
| [`call_rna_editing`](#call_rna_editing) | Which positions does the RNA read differently from the genome, and what does each change do to the protein? |
| [`compare_reads_to_reference`](#compare_reads_to_reference) | Where do this set of reads, aligned in one frame, differ from the reference, and what does each change do to the protein? |
| [`consensus_from_traces`](#consensus_from_traces) | What is the consensus of these one or two reads? |
| [`demultiplex_reads`](#demultiplex_reads) | Which index did each read come from, and how many cannot be assigned reliably? |
| [`detect_kinetic_modifications`](#detect_kinetic_modifications) | Which bases of this reference make the polymerase pause longer than unmodified DNA would according to these PacBio subreads' kinetics, which modification (m6A, m4C, 5mC) explains each pause, and in what fraction of th… |
| [`draw_trace`](#draw_trace) | Draw this window of the read as a figure. |
| [`fastq_qc`](#fastq_qc) | Is this FASTQ run fit to use, module by module, the way a FastQC report would grade it? |
| [`map_reads`](#map_reads) | Where on the reference does each read or contig align, with what MAPQ, as SAM? |
| [`profile_methylation_bias`](#profile_methylation_bias) | Does the methylation level depend on the position along the read in this bisulfite library, and which read ends should be left out of calling? |
| [`profile_ribosome_footprints`](#profile_ribosome_footprints) | Where in these footprints is the ribosome's P site, are they 3-nt periodic, and which ORFs on this transcript are translated? |
| [`read_sequencing_qc`](#read_sequencing_qc) | Is a disappointing read the clone's fault or the run's, from the provider's coverage table or summary? |
| [`read_structure_consensus`](#read_structure_consensus) | Which base pairs does a Stockholm alignment's consensus structure state, and how many aligned rows actually form each one? |
| [`recompute_trace_quality`](#recompute_trace_quality) | What Phred quality does each of this trace's calls earn, measured from its peaks? |
| [`restore_trace_file_calls`](#restore_trace_file_calls) | Put the open read back on its file's own calls. |
| [`scan_noncanonical_translation`](#scan_noncanonical_translation) | Does a ribosome change frame, read through a stop codon, or translate a short ORF on any of these transcripts? |
| [`scan_read_end_periodicity`](#scan_read_end_periodicity) | Do these reads end at regular intervals, at which period and in which register, and do they end at a fixed distance from a motif? |
| [`scan_small_rna_signature`](#scan_small_rna_signature) | Do these small RNAs show a 10-nt ping-pong overlap, and how are their lengths and strands distributed? |
| [`summarise_read_methylation`](#summarise_read_methylation) | Is each molecule over this region methylated as a whole, unmethylated as a whole, or partly, and do the reads fall into separate populations? |
| [`trace_raw_signal`](#trace_raw_signal) | What did the instrument record before processing: scans, baselines and peak values per channel? |
| [`trim_reads`](#trim_reads) | What do these FASTQ reads look like after the adapters and low-quality ends are trimmed, and how much was removed? |
| [`trim_trace`](#trim_trace) | Where should this read's low-quality ends be cut, by the method named? |
| [`verify_construct`](#verify_construct) | Where does the sequencing result differ from the designed construct, and what does each difference land in? |
| [`verify_read`](#verify_read) | Does a sequencing read verify the reference, and which differences does it show? |

---

### adopt_trace_calls

**Adopt trace calls**: _Replace the open read's calls with TraceTuner's._

Replace a Sanger read's own base calls with TraceTuner's, on the trace that is open, so the rest of the editor works from the re-called read: its sequence, its consensus, its verification against a reference, and every export. The signal is untouched (this is the same electropherogram with a second opinion about where the bases are) and every coordinate already on the read is carried across the peaks it sits on, so a trim window, a hand-corrected call and an annotation all follow. Reports what moved and what could not be placed. Use `call_bases_from_trace` instead to ASK what the re-call says without changing the read.

<sub>returns new records · runs locally on the engine</sub>

**Assumes:**
- TraceTuner's calls under the table and mode given.

**Does not:**
- Writes to the open read; restore_trace_file_calls undoes it.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `mode` | `"rescore"` · `"denovo"` · `"het"` · `"mix"` |  | `"rescore"` |  | which reading to adopt. `rescore` keeps the instrument's bases and only re-measures their confidence; `denovo` derives the bases from the signal and can return a different read LENGTH; `het` and `mix` derive them and write a two-base IUB code where a second allele is present, differing only in whether the two are assumed equal in amount. |
| `table` | `"3700pop5"` · `"3700pop6"` · `"3100pop6"` · `"3730pop7"` |  | `"3730pop7"` |  | the instrument and polymer the quality scale was calibrated on. There is no universal default: a base scores differently under a different table. |
| `min_ratio` | number |  | `0.1` | 0.05–0.9 | for `het` and `mix` only: how tall a second peak must be, as a fraction of the called one, to be called as a second allele. Ignored by the other two modes. Only applies when mode is het or mix. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bases` | number |  | how many bases the read carries after the adoption |
| `basesBefore` | number |  | how many it carried before it, so a gate can see the read change length |
| `sequence` | string |  | the read the document now carries, trimmed and with manual calls applied |
| `everythingPlaced` | boolean |  | false when any annotation end sat on a call the new reading does not make, so it was placed at its nearest neighbor. Wire it into a gate before trusting a boundary |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "adopt_trace_calls",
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

### analyze_splice_junctions

**Analyze splice junctions**: _Which introns do these RNA reads splice out, how often, on which strand, are they annotated, which ones compete for a splice site, which alternative-splicing events does the annotation hold, for full-length reads, which whole isoforms do the reads carry, given a donor sequence, which acceptors is it trans-spliced to, and, given genomic DNA reads, which gaps are deletions rather than splicing?_

Find every exon-exon junction in spliced RNA-seq alignments (the N operations of each read's CIGAR), count the reads that support it, give its strand and splice motif, and, with a GTF, mark it known or novel and list the exons it skips; group junctions that share a splice site into leafcutter clusters with each junction's share of the cluster's reads; and, with a GTF, list SUPPA2's alternative-splicing events (skipped exon, alternative 5′ and 3′ sites, mutually exclusive exons, retained intron, alternative first and last exon), with each event's PSI when transcript TPMs are given. For long reads (long_reads), classify each read's whole intron chain against the GTF with gffcompare's class codes (full match, contained, novel junction, retained intron, opposite strand, intronic, intergenic) and collapse reads into their distinct chains. For trans-splicing (donor), find reads that start with a donor's 3′ end (a spliced leader such as SL1, or a donor exon), place the first base after it on the genome as the acceptor, check for the genomic AG before it, name the transcript it feeds, and repeat the search with the junction shifted into the donor as a control. With genomic DNA reads (dna_sam), count for each junction the DNA reads carrying the same gap and those reading straight through its edges.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads were aligned by a splice-aware aligner (STAR, HISAT2, TopHat, minimap2 -x splice), so introns appear as N operations, and RNAME names the same contig as the reference.
- The strand rule matches the library: XS needs an aligner that writes it; RF is a dUTP first-strand library; FR a second-strand one; intron-motif reads the strand from the reference's splice motif.
- The GTF and the TPM table describe the same transcripts (same ids), on the same assembly as the reads.

**Does not:**
- One sample: clusters are leafcutter's; the differential test between groups of samples is test_differential_splicing.
- Long-read chains are collapsed by identical intron chain only; reads without a strand (no XS or ts tag) are not classified, where gffcompare would orient them from overlaps.
- Event PSI comes from transcript abundances (SUPPA2), not from the junction reads; reads give the junction and cluster usage.
- Trans-splicing is found from the acceptor side only: the donor is a sequence you give, matched at the start of reads aligned to this window; reads split across two loci as a supplementary alignment are not paired up.
- Strict event boundaries only; SUPPA2's variable-boundary events and gene pooling are not available.

**Validated:** against the reference implementation by 8 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the spliced RNA-seq alignments as SAM (samtools view -h of the region). Reads without an N operation count as unspliced. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the reads were aligned to, or of a window of it whose header names the window (>1:22370001-22505000). Without it the open record is the reference. |
| `annotation_gtf` | string |  |  |  | a GTF of the transcripts on that reference (Ensembl or GENCODE exon lines with gene_id and transcript_id). Marks each junction known or novel and yields the splicing events. |
| `dna_sam` | string |  |  |  | genomic DNA reads from the same organism over the same window, as SAM: for each junction, the DNA reads carrying the same gap (a deletion, not splicing) and reading straight through each edge. Advanced. |
| `expression_tsv` | string |  |  |  | transcript TPMs for event PSI: a header of sample names, then one line per transcript id and its TPMs, as SUPPA2's psiPerEvent reads. Advanced. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header when it names a window. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a chr:start-end header when the reference carries one. Advanced. |
| `strand_mode` | `"intron-motif"` · `"XS"` · `"RF"` · `"FR"` |  | `"intron-motif"` |  | how each junction's strand is decided: intron-motif reads the reference's splice motif (then the read flags as RF); XS the aligner's XS tag; RF a first-strand (dUTP) library's flags; FR a second-strand library's. Values: intron-motif (Splice motif on the reference), XS (Aligner's XS tag), RF (First-strand library (RF, dUTP)), FR (Second-strand library (FR)). |
| `min_anchor` | number |  | `8` | ≥ 0 | bases a read must cover on each side of the intron; any read may supply each side (regtools -a). |
| `min_intron` | number |  | `70` | ≥ 0 | shortest intron counted, bp (regtools -m). |
| `max_intron` | number |  | `500000` | ≥ 1 | longest intron counted, bp (regtools -M). |
| `min_cluster_reads` | number |  | `30` | ≥ 0 | reads a leafcutter cluster, and each intron in it, needs (leafcutter -m). Advanced. |
| `min_cluster_ratio` | number |  | `0.001` | 0–1 | smallest share of its cluster's reads an intron may have and stay in it (leafcutter -p). Advanced. |
| `cluster_max_intron` | number |  | `100000` | ≥ 1 | longest intron leafcutter clusters, bp (leafcutter -l). Advanced. |
| `total_filter` | number |  | `0` | ≥ 0 | an event's total TPM below this gives PSI nan (SUPPA2 psiPerEvent -f). Advanced. |
| `donor` | string |  | `""` |  | trans-splicing: the donor's bases up to the junction, 5′→3′ (a spliced leader such as C. elegans SL1 GGTTTAATTACCCAAGTTTGAG, or a donor exon's 3′ end); empty = off. |
| `donor_min_overlap` | number |  | `8` | ≥ 1 | fewest donor bases a read must start with (cutadapt -O). |
| `donor_error_rate` | number |  | `0` | 0–0.5 | errors allowed per donor base (cutadapt -e); 0 is exact matching. Advanced. |
| `donor_controls` | number |  | `6` | 0–20 | shifted-donor controls: the search repeated with the junction moved 1…n bases into the donor. Advanced. |
| `donor_partner_reach` | number |  | `2000` | ≥ 0 | an acceptor outside every transcript is named by the nearest same-strand transcript whose 5′ end lies at most this far downstream, bp. In bp. Advanced. |
| `long_reads` | boolean |  | `false` |  | the reads are full-length transcripts (PacBio Iso-Seq, ONT cDNA or direct RNA): classify each read's whole intron chain against the GTF with gffcompare's class codes, and collapse reads that share a chain. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `junctions` | any |  | one row per junction: 0-based start and end of the intron, 1-based intronStart/intronEnd, reads, strand, motif, canonical, annotation (class DA/NDA/D/A/N, skipped exons, genes, transcripts), leafcutter cluster and usage, placement (the repeat it can slide in and STAR's motif code and shift there), and strength (the 9-nt donor and 23-nt acceptor windows on the junction's strand and their MaxEntScan scores in bits; null without a strand) |
| `junctionCount` | number |  | junctions reported |
| `clusters` | any |  | leafcutter clusters: strand, introns and reads |
| `events` | any |  | SUPPA2 events from the GTF: type, id, alternative and total transcripts |
| `psi` | any |  | per event and sample, PSI and the event's total TPM (null when a transcript is missing from the table) |
| `bed` | string or null |  | the junctions as regtools' BED12 (thick span = read span, blocks = anchors) |
| `tally` | any |  | reads seen, split reads, and junction pieces dropped as too short, too long or unanchored |
| `isoforms` | any |  | with long_reads: per-read gffcompare class counts, the collapsed intron chains (exons, reads, class code, reference transcript and gene) and the reads matching each annotated transcript's whole chain; null otherwise |
| `transSplice` | any |  | with a donor: reads scanned, the donor run (reads that carry it, placed, gaps, AG reads, and each acceptor's position, strand, reads, motif and partner transcript with its offset from the annotated 5′ end) and each shifted-donor control run, and the AG background of the span; null otherwise |
| `dnaReads` | any |  | primary DNA reads on the contig when dna_sam was given; each junction then carries dna: {gap, donorEdge, acceptorEdge} |
| `record` | object or null |  | the open record with the run written on, what the panel's add buttons write: an intron feature per junction, and with long_reads an mRNA per collapsed chain (its exons as parts), and with a donor a feature at each trans-splice acceptor. Empty when a reference_fasta was given (the open record is not the reference) or nothing lands on it |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "analyze_splice_junctions",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### call_base_modifications

**Call base modifications**: _How modified is each CpG (or other context) in this region, on each strand and haplotype, according to these reads' MM/ML calls?_

Count base modifications (5mC, 5hmC, 6mA or any code a basecaller wrote) per reference position from aligned long reads that carry MM/ML tags: each read's per-base probabilities are thresholded into modified and unmodified calls, kept where the reference has the requested context (CpG by default), and tallied per site and strand, optionally split by haplotype (HP tag). Returns minimod-style rows and bedMethyl, with a summary per code, strand and haplotype.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads were aligned to this reference, and RNAME names the same contig the reference is.
- The basecaller's ML probabilities are calibrated well enough that the threshold separates modified from unmodified calls.
- For a haplotype split, the HP tag was written by a haplotagger such as WhatsHap.

**Does not:**
- Calls between the two thresholds are counted neither way; the result says how many.
- No differential test between samples or haplotypes, and no segmentation into regions.
- Bisulfite and enzymatic-conversion reads carry no MM/ML tags and are not read here.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the aligned reads as SAM, with their MM and ML tags (samtools view -h of the region). Reads without MM contribute nothing and are counted as such. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the reads were aligned to, or of a window of it whose header names the window (>chr11:1973331-2025614). Without it the open record is the reference. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header when it names a window. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a chr:start-end header when the reference carries one. Advanced. |
| `codes` | string |  | `"m[CG]"` |  | modification codes, each with an optional reference context: m[CG] is 5mC at CpG, h[CG] 5hmC, a[A] 6mA, *[*] every code in every read. Comma-separated, as minimod -c. |
| `thresholds` | string |  | `"0.8"` |  | probability at or above which a call counts as modified (and at or below 1 − it, unmodified): one value for every code, or one per code, comma-separated, as minimod -m. |
| `haplotypes` | boolean |  | `false` |  | split every site by the reads' HP tag, adding a row per haplotype beside the all-reads row. |
| `allow_secondary` | boolean |  | `false` |  | count secondary alignments too. Advanced. |
| `skip_supplementary` | boolean |  | `false` |  | leave out supplementary alignments. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sites` | any |  | one row per position, strand, code (and haplotype): calls, modified calls and frequency; 0-based position on the contig |
| `summary` | any |  | per code, strand and haplotype: sites, calls, modified calls, mean per-site and pooled frequency |
| `siteCount` | number |  | rows returned |
| `tsv` | string or null |  | the rows as minimod's freq TSV |
| `bedMethyl` | string or null |  | the rows as bedMethyl (0-based half-open, frequency in percent) |
| `tally` | any |  | where every read and call went: used, unmapped, secondary, supplementary, without MM, on another contig, and calls between the thresholds |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_base_modifications",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### call_bases_from_trace

**Call bases from trace**: _What bases does the signal call, independent of the instrument's calls?_

Call the bases of a Sanger trace from the signal, discarding the instrument's calls and deriving the bases, their positions and their quality from the peaks. The read can come back a DIFFERENT LENGTH than the file's. This ANSWERS the question; `adopt_trace_calls` is what puts the answer onto the read.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- TraceTuner's base caller and the calibration table named.

**Not read from this result:** The answer is the called read itself (bases, positions, Phred), which the outputs carry; the Recompute quality section shows it as a track to adopt and writes its reading only on adoption, which adopt_trace_calls returns.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace to run on: a file name (`read_F.ab1`) or its project file id. Leave unset to use the trace tab on screen. A file id is project-specific, so a template ships this unset. |
| `table` | `"3700pop5"` · `"3700pop6"` · `"3100pop6"` · `"3730pop7"` |  | `"3730pop7"` |  | the instrument/polymer calibration table to score against. The same signal scores differently under each, so a quality value is only interpretable with the table named. Defaults to ABI 3730 POP-7. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bases` | number |  | how many bases the reading called |
| `instrumentBases` | number |  | how many the FILE carries, so a gate can see a de-novo reading change the read's length |
| `meanQuality` | number |  | the mean Phred of the reading, on the calibration table it names |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_bases_from_trace",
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

### call_bisulfite_methylation

**Call bisulfite methylation**: _What fraction of reads reads each cytosine of this region as methylated, per context and strand, in this bisulfite or EM-seq library?_

Call cytosine methylation per reference position from bisulfite or enzymatic-conversion (EM-seq) short-read alignments, as MethylDackel extract does: a C read on a top-strand alignment (or a G on a bottom-strand one) is methylated, a T (or A) unmethylated. Reports CpG, CHG and CHH sites per strand or merged per CpG/CHG, with M-bias inclusion bounds, variant exclusion, a non-CpG conversion filter and mate-overlap resolution. Returns per-site rows, a summary per context and strand, bedGraph, methylKit or a Bismark-style cytosine report.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads were aligned by a bisulfite-aware aligner (Bismark, bwa-meth, gemBS) to this reference, and RNAME names the same contig.
- The library is directional: read #1 comes from the original top or bottom strand (non-directional libraries need Bismark's XG/XR tags).
- Unconverted unmethylated cytosines are rare; the non-CpG level bounds how rare.

**Does not:**
- No differential test between samples, no smoothing and no region segmentation.
- The bigWig mappability filter and BED region lists of MethylDackel are not offered; cut the window instead.
- Reads carrying MM/ML modification tags are read by call_base_modifications, not here.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the bisulfite alignments as SAM (samtools view -h of the region), coordinate-sorted. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the reads were aligned to, or of a window of it whose header names the window (>chr11:2695001-2705000). Without it the open record is the reference. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header when it names a window. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a chr:start-end header when the reference carries one. Advanced. |
| `cpg` | boolean |  | `true` |  | report cytosines in a CpG context. |
| `chg` | boolean |  | `false` |  | report cytosines in a CHG context (H is A, C or T). |
| `chh` | boolean |  | `false` |  | report cytosines in a CHH context. |
| `merge_context` | boolean |  | `false` |  | merge the two strands of each CpG (and CHG) into one site, as --mergeContext. |
| `cytosine_report` | boolean |  | `false` |  | report every cytosine of the window, covered or not, with its trinucleotide context (Bismark's cytosine report); incompatible with merging. Advanced. |
| `min_mapq` | number |  | `10` | 0–255 | minimum MAPQ of a read. |
| `min_phred` | number |  | `5` | 1–93 | minimum Phred quality of a base. |
| `min_depth` | number |  | `1` | ≥ 1 | minimum calls for a site to be reported (per merged site with merging). |
| `min_opposite_depth` | number |  | `0` | ≥ 0 | exclude likely SNPs: minimum reads on the strand opposite a C needed to judge it (0 turns the check off). Advanced. |
| `max_variant_frac` | number |  | `0` | 0–1 | with min_opposite_depth: the fraction of non-G calls opposite a C at which it is excluded as a variant. Advanced. |
| `min_conversion` | number |  | `0` | 0–1 | drop reads whose non-CpG conversion is below this fraction (0 keeps all; use with care). Advanced. |
| `bounds_ot` | string |  |  |  | M-bias inclusion bounds for original-top reads: read #1 first,last then read #2 first,last (1-based; 0 = the read's end), as --OT. Advanced. |
| `bounds_ob` | string |  |  |  | the same for original-bottom reads, as --OB. Advanced. |
| `bounds_ctot` | string |  |  |  | the same for complementary-to-original-top reads, as --CTOT. Advanced. |
| `bounds_ctob` | string |  |  |  | the same for complementary-to-original-bottom reads, as --CTOB. Advanced. |
| `keep_dupes` | boolean |  | `false` |  | count reads marked as duplicates. Advanced. |
| `keep_singleton` | boolean |  | `false` |  | count paired reads whose mate did not align. Advanced. |
| `keep_discordant` | boolean |  | `false` |  | count pairs not flagged properly paired. Advanced. |
| `ignore_nh` | boolean |  | `false` |  | ignore NH tags (by default NH > 1 drops a read as a multimapper). Advanced. |
| `min_insert` | number |  | `0` | ≥ 0 | minimum insert size of a paired read. Advanced. |
| `max_insert` | number |  | `2000` | ≥ 0 | maximum insert size of a paired read. Advanced. |
| `regions_bed` | string |  |  |  | restrict to these regions: BED text, contig names as the SAM's RNAME spells them (MethylDackel -l); empty uses the whole window. Advanced. |
| `keep_strand` | boolean |  | `false` |  | with a BED, honour its strand column: a + region keeps only top-strand reads, a - region only bottom-strand ones (--keepStrand). Advanced. |
| `mappability_bedgraph` | string |  |  |  | per-base mappability over the reads' spans as bedGraph (a Bismap or Umap bigWig's values, or a MethylDackel .bbm's as value/100; contig names as the SAM spells them); reads with too few mappable bases are dropped (MethylDackel -M). Empty applies no filter. Advanced. |
| `mappability_cutoff` | number |  | `0.01` | 0–1 | a base counts as mappable at or above this value (-t). Advanced. |
| `min_mappable_bases` | number |  | `15` | ≥ 0 | a read is kept when it, or its mate's span, has at least this many mappable bases (-b); above 127 MethylDackel's counter can never reach it. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sites` | any |  | one row per cytosine (or merged CpG/CHG): context, 0-based position, width, strand, methylated and unmethylated calls, fraction |
| `summary` | any |  | per context and strand: sites, calls, methylated calls, mean per-site and pooled fraction |
| `siteCount` | number |  | rows returned |
| `files` | any |  | MethylDackel's outputs: bedGraph and methylKit per context, or the cytosine report |
| `tally` | any |  | where every read went: used, or the filter that dropped it |
| `variantPositions` | number or null |  | positions excluded as likely variants |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_bisulfite_methylation",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### call_mixed_bases_from_trace

**Call mixed bases from trace**: _Where does a second allele sit under the primary call?_

Call the bases of a Sanger trace AND ask at every position whether a second allele is present, writing a two-base IUB code (R, Y, S, W, K, M) where it is. `mode: het` assumes the two alleles are present in equal amounts, which is the diploid heterozygote case; `mode: mix` assumes nothing about their ratio, for a mixed template, a contaminated read or a pooled sample. The two disagree: on this repo's own corpus they differ on 348 of 5,605 calls. Also returns the ALTERNATIVE calls the search considered and rejected.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- TraceTuner's mixed-base caller at the ratio given.

**Not read from this result:** The answer is the called read and its mixed positions, which the outputs carry; the Recompute quality section shows them as a track to adopt and writes its reading only on adoption, which adopt_trace_calls returns.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace to run on: a file name (`read_F.ab1`) or its project file id. Leave unset to use the trace tab on screen. A file id is project-specific, so a template ships this unset. |
| `table` | `"3700pop5"` · `"3700pop6"` · `"3100pop6"` · `"3730pop7"` |  | `"3730pop7"` |  | the instrument/polymer calibration table to score against. The same signal scores differently under each, so a quality value is only interpretable with the table named. Defaults to ABI 3730 POP-7. |
| `mode` | `"het"` · `"mix"` |  | `"het"` |  | het = the two alleles are assumed present 1:1 (a diploid heterozygote); mix = no assumption is made about their ratio. |
| `min_ratio` | number |  | `0.1` | 0–1 | how tall a second peak must be, as a fraction of the called peak, before the search will consider it as a second allele. Lowering it widens what is considered, which is not the same as calling more mixed bases. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bases` | number |  | how many bases the reading called |
| `instrumentBases` | number |  | how many the FILE carries, so a gate can see a de-novo reading change the read's length |
| `meanQuality` | number |  | the mean Phred of the reading, on the calibration table it names |
| `mixedBases` | number |  | how many positions were called as carrying two alleles. Reported as 0 rather than omitted when none were, because a missing field is not an answer |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_mixed_bases_from_trace",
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

### call_rna_editing

**Call RNA editing**: _Which positions does the RNA read differently from the genome, and what does each change do to the protein?_

Find RNA editing sites (C-to-U, A-to-I and any other change, and inserted or deleted bases such as kinetoplastid U insertion) from aligned RNA-seq reads: each position where the RNA carries another base is scored with JACUSA2's Dirichlet-multinomial test against DNA reads of the same sample (call-2) or, without DNA, against the reference (call-1). A site is an edit when enough RNA reads carry the base, it is a large enough share of the RNA, the DNA does not carry it (so it is not a SNP), the score clears the cut-off and the library's own miscall rate does not explain it. Each edit is read on its gene's strand and framed in its CDS: the codon and residue before and after, and whether it is synonymous, missense, creates a start codon (ACG to AUG) or a stop. Also gives the library strand, the bases around the edits, and for messages with insertions or deletions the edited sequence and its reading frame.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The RNA and DNA reads were aligned to this reference, and RNAME names the contig the reference is or a window of it.
- Base qualities are Phred scores the sequencer calibrated: JACUSA2 spreads each base's error over the other three.
- With unstranded reads, an edit is read on the strand of the CDS or gene it falls in; outside every gene it is read on the + strand.
- The miscall rate is counted over positions of this window that nobody edits, by three-base context, so a window of a few hundred bases gives a rough one.

**Does not:**
- Insertions and deletions are looked for only when indel_mode asks. As the aligner wrote them, heavily edited reads are missing; with the base left out, only one base's insertion and deletion is read.
- The edited message takes each gap's commonest change, so it is a consensus, not a molecule that was read end to end.
- JACUSA2's score is a likelihood gain, not a p-value. The false-discovery rate tests against sequencing miscalls only, not against mapping errors.
- A CDS clipped at its 5′ end by the reference cannot be framed: its edits carry no codon.

**Validated:** against the reference implementation by 5 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `rna_sam` | string | **yes** |  |  | the RNA-seq reads as SAM (samtools view -h of the region), aligned to the reference. |
| `dna_sam` | string |  |  |  | DNA reads of the same sample as SAM, aligned the same way. Without them the RNA is compared with the reference, and a SNP cannot be told from an edit. |
| `reference` | string |  |  |  | the reference as FASTA, or as GenBank so its CDS frame the edits and its genes give their strand. Without it the open record is the reference, with its features. |
| `contig` | string |  |  |  | the contig the reads name (SAM RNAME). Read from the reference's name, a chr:start-end header, or the one SAM contig as long as the reference. Advanced. |
| `origin` | number |  |  | ≥ 1 | contig coordinate of the reference's first base, when the reference is a window of the contig. Read from a chr:start-end header. Advanced. |
| `min_edited_reads` | number |  | `3` | ≥ 1 | fewest RNA reads that must carry the edited base. |
| `min_rna_fraction` | number |  | `0.1` | 0–1 | least share of the RNA reads carrying it (0–1). |
| `max_dna_fraction` | number |  | `0.05` | 0–1 | most share of the DNA reads that may carry it before the site reads as a genomic variant (0–1). |
| `library` | `"auto"` · `"unstranded"` · `"first_strand"` · `"second_strand"` |  | `"auto"` |  | which strand the RNA reads report. Auto works it out from the reads over annotated genes, as RSeQC infer_experiment does, and falls back to unstranded when they do not settle it. Values: auto (Work it out from the reads), unstranded (Unstranded), first_strand (First-strand (dUTP, RF)), second_strand (Second-strand (FR)). |
| `indel_mode` | `"off"` · `"aligned"` · `"tract"` |  | `"off"` |  | how inserted and deleted bases are looked for: not at all, as the aligner wrote them, or with one base left out of reads and genome and counted back at every gap, for U-insertion editing in kinetoplastids. Values: off (Do not look), aligned (As aligned), tract (One base left out (U editing)). |
| `tract_base` | `"U"` · `"A"` · `"C"` · `"G"` |  | `"U"` |  | the base the enzyme adds and removes, on the transcript. Only applies when indel_mode is tract. |
| `min_message_share` | number |  | `0.5` | 0–1 | an edit is written into the edited message when at least this share of the reads carries it (0–1). Only applies when indel_mode is aligned or tract. |
| `max_error_q` | number |  | `0.05` | 0–1 | largest false-discovery rate against this library's own miscall rate in the same three-base context; 1 turns the rule off. |
| `near_filters` | (`"read_ends"` · `"indels"` · `"splice_sites"`)[] |  | `[]` |  | JACUSA2 feature filters: drop a site when its variant calls lie mostly near read ends (B), indels (I) or splice sites (S). |
| `filter_distance` | number |  | `6` | ≥ 1 | aligned bases counted on each side by those filters. In nt. Advanced. |
| `filter_min_ratio` | number |  | `0.5` | 0–1 | a site is dropped when at most this share of its variant calls lies away from the feature (0–1). Advanced. |
| `homopolymer_length` | number |  | `0` | ≥ 0 | drop a site inside a run of this many equal bases or more (JACUSA2 filter Y, whose default is 7); 0 keeps them. Advanced. |
| `max_alleles` | number |  | `0` | 0–4 | drop a site showing more different bases than this (JACUSA2 filter M, whose default is 2); 0 sets no limit. Advanced. |
| `homozygous_dna` | boolean |  | `false` |  | drop a site whose DNA reads show more than one base (JACUSA2 filter H). Advanced. |
| `known_sites` | string |  |  |  | positions never to call, such as known SNPs, as BED text: contig, 0-based start, end. Advanced. |
| `context_flank` | number |  | `5` | 1–20 | how many bases on each side of the edits are compared with unedited positions. In nt. Advanced. |
| `indel_margin` | number |  | `10` | ≥ 1 | bases a read must span on each side of an aligned indel; a substitution this close to an indel edit is not believed. In nt. Only applies when indel_mode is aligned or tract. Advanced. |
| `tract_min_aligned` | number |  | `30` | ≥ 12 | aligned bases a read needs with the edited base left out. In nt. Only applies when indel_mode is tract. Advanced. |
| `tract_max_mismatches` | number |  | `2` | 0–5 | mismatches allowed among them. Only applies when indel_mode is tract. Advanced. |
| `tract_min_bits` | number |  | `50` | ≥ 0 | least information in the aligned bases, so a purine-only stretch cannot place a read by chance. In bits. Only applies when indel_mode is tract. Advanced. |
| `tract_anchor` | number |  | `5` | ≥ 1 | aligned bases a read needs on each side of a gap before it counts there. In nt. Only applies when indel_mode is tract. Advanced. |
| `min_score` | number |  | `0` | ≥ 0 | least JACUSA2 DirMult score (log-likelihood gained by fitting RNA and DNA apart). |
| `min_mapq` | number |  | `20` | 0–255 | reads below this mapping quality are dropped (JACUSA2 -m). Advanced. |
| `min_base_quality` | number |  | `20` | 0–93 | base calls below this Phred quality do not count (JACUSA2 -q); 0 counts every call. Advanced. |
| `min_coverage` | number |  | `5` | ≥ 1 | base calls every alignment needs at a site (JACUSA2 -c). Advanced. |
| `max_depth` | number |  | `-1` | ≥ -1 | stop counting at a position once it holds this many calls (JACUSA2 -d); −1 counts all. Advanced. |
| `filter_flags` | number |  | `0` | ≥ 0 | drop reads with any of these SAM FLAG bits (JACUSA2 -F), e.g. 1024 for duplicates. Advanced. |
| `max_nm` | number |  |  | ≥ 0 | drop reads whose NM tag (edit distance) exceeds this (JACUSA2 -filterNM); empty keeps all. Advanced. |
| `genetic_code` | number |  | `11` | 1–33 | NCBI genetic code for a CDS that names none (/transl_table) and for genes without a CDS: 11 for plastids and bacteria, 4 for kinetoplastid mitochondria, 1 for the standard nuclear code. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `edits` | any |  | every site meeting the rules: position (0-based on the contig), reference and edited base, edit type on the transcribed strand, RNA and DNA reads and shares, score, and the codon change |
| `editCount` | number |  | edits found |
| `indelEdits` | any |  | every insertion or deletion meeting the rules: position (0-based on the contig: the first base after an insertion, the first one deleted), change on the transcribed strand, gene, RNA and DNA reads and shares, every allele, JACUSA2's indel score and p-value |
| `messages` | any |  | per message with an indel edit: bases inserted, deleted and substituted, the genomic and the edited sequence, and the longest reading frame of each |
| `contexts` | any |  | per edit type, the bases at each offset around the edits against unedited positions of the same base: counts, log2 enrichment, Fisher p and false-discovery rate, and the matrix in JASPAR text |
| `library` | any |  | the strand rule used, and what the reads over annotated genes say of it |
| `indelSites` | any |  | every gap or indel site some RNA read changes, with the first rule each failed |
| `types` | any |  | edit type → how many edits (C>U, A>G …) |
| `sites` | any |  | every site JACUSA2 reported, with the first rule each failed |
| `bed` | string |  | JACUSA2's own BED6 result, header first |
| `record` | object or null |  | the reference (the open record, or the GenBank or FASTA given) with every edit written on as misc_difference features: a substitution is one base named by its gene, edit type, residue change and RNA share, and a gene's insertions and deletions are one feature joined over their sites, what the panel's Annotate edits writes. Empty when no edit was found |
| `tally` | any |  | where every read went, per alignment: counted, or dropped by mapping quality, flag, tag, contig or missing qualities |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "call_rna_editing",
  "arguments": {
    "rna_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### compare_reads_to_reference

**Compare reads to reference**: _Where do this set of reads, aligned in one frame, differ from the reference, and what does each change do to the protein?_

Compare a SET of sequencing reads against one reference in ONE shared frame: align every read to the reference, vote a consensus column by column, and report the positions where the reads differ from it, each with the change it makes to the protein. This is the whole-plate answer that grading reads one at a time cannot give: a variant is accepted only when every covering read agrees, so a single bad call does not become a mutation. Reads arrive as records or bases; the reference is the record this step runs on.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- A variant is accepted only when every covering read agrees.
- The genetic code named.

**Does not:**
- Reads that do not align are reported, not forced; indels in low-quality ends are trimmed by the filter given.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `reads` | string[] |  |  |  | the reads to compare: wire a batch of trace RECORDS in (their names come with them, and the per-read table is keyed by name), wire plain sequences, or name project documents. |
| `quality_filter` | boolean |  | `false` |  | mask low-quality bases before the vote. Off by default, deliberately: a comparison shows what the FILES say before it shows what a filter says. |
| `min_phred` | number |  | `20` | 0–60 | mask any single base below this phred score. Only applies when quality_filter is true. |
| `end_phred` | number |  | `20` | 0–60 | end trimming: the read becomes readable where three consecutive bases reach this score, and everything outside is masked. A Sanger read is unreliable at both ends by construction, which is why the ends are trimmed by RUN rather than per base. Only applies when quality_filter is true. |
| `genetic_code` | number |  | `1` | 1–33 | NCBI genetic-code table id, used to say what a variant does to the protein of a CDS on the reference. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `consensus` | string |  | the voted consensus as a sequence, gaps and unresolved insertions removed: the sequence to hand on |
| `alignmentFigure` | string or null |  | the reference and every read in the shared frame, 80 columns around the first ACCEPTED change (else the first difference, else the start), shaded by column identity; draw_alignment draws any other window of `alignedReads` |
| `variants` | any |  | one row per column where a read differs from the reference: its position, the reference base, the voted base, whether the vote ACCEPTED it, the coverage behind it and the consequence for the protein |
| `accepted` | number |  | how many of those the vote accepted: every covering read agreed |
| `coveragePct` | number | % | how much of the reference any read covers at all |
| `identityPct` | number | % | of the covered columns, how many match the reference |
| `perRead` | any |  | each read's own coverage, identity and substitution / deletion / insertion counts, plus how often it disagrees with the accepted consensus: the row that says WHICH read is the problem |
| `gaps` | any |  | stretches of the reference no read covers, as 1-based inclusive runs. A clean comparison over 60% of a construct is not a verified construct, and this is the half that says so |
| `conclusion` | string |  | the run's headline in one sentence, generated from THIS result and identical to the words the panel shows |
| `cautions` | any |  | every caution this comparison raises, each naming its own subject: uncovered stretches, reads that reach across only part of the frame, reads that dissent from the accepted consensus, insertions the reads could not resolve, mixed peaks |
| `derivation` | any |  | the chain behind the numbers: what identity was measured over (and that an indel does not lower it), the unanimity rule, how one frame came out of N pairwise alignments, the quality gate, the genetic code and the inputs |
| `record` | object |  | the consensus as a linear record, ready for any downstream step |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "compare_reads_to_reference",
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

### consensus_from_traces

**Consensus from traces**: _What is the consensus of these one or two reads?_

Merge one or two Sanger reads into a consensus with the validated SeqTrace caller. With two reads (typically a forward and a reverse of the same amplicon) an IUPAC ambiguity code marks a position the two DISAGREE about; with one read there is nothing to disagree with and a code marks a position where no single base cleared the confidence bar. Returns the consensus, how many positions are ambiguous, and how many the consensus's own trimming stage cut from the ends.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The consensus algorithm and confidence threshold named.

**Does not:**
- At most two reads.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | the first read: its name or its project file id. |
| `second_document` | string |  |  |  | the second read, usually the reverse of the same amplicon. Leave empty for a single-read consensus, which is a different question and is reported as one. |
| `reverse_complement_second` | boolean |  | `true` |  | reverse-complement the second read before merging. A reverse read of the same amplicon needs this; two forward reads do not. |
| `algorithm` | `"Bayesian"` · `"legacy"` |  | `"Bayesian"` |  | Bayesian converts each base's Phred to a posterior and combines the reads position by position; legacy lets the higher-confidence base win each position outright. They are different callers, not settings of one. |
| `min_conf` | number |  | `20` | 1–61 | the confidence a base must clear to be called rather than written as a code. SeqTrace range 1-61. |
| `quality_trim` | boolean |  | `false` |  | trim the consensus's own ends by quality. Note this is the stage primer trimming lives inside, so primer trimming does nothing without it. |
| `trim_window` | number |  | `10` | ≥ 1 | how many consensus bases the quality-trim mean is taken over. Wider is more forgiving of a single bad base and slower to stop at a genuinely bad end. Advanced. |
| `trim_min_good` | number |  | `8` | ≥ 1 | how many of those bases must clear `min_conf` for the window to be kept. It cannot exceed `trim_window` and is clamped to it rather than refused. Advanced. |
| `trim_end_gaps` | boolean |  | `false` |  | also cut the gap runs at each end, where only one read reached. With two reads those stretches are single-read consensus and read as agreement when they are not. Advanced. |
| `trim_primers` | boolean |  | `false` |  | cut the primers off the consensus ends. It runs INSIDE the quality-trim stage, so turning it on turns that stage on too. |
| `forward_primer` | string |  |  |  | the forward primer to cut, 5→3. Only applies when trim_primers is true. |
| `reverse_primer` | string |  |  |  | the reverse primer to cut, 5→3. Only applies when trim_primers is true. |
| `primer_match` | number |  | `0.8` | 0–1 | the fraction of a primer that must match for it to be cut. 1 is exact; lower tolerates the mismatches a real read carries at its noisy start. Only applies when trim_primers is true. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `consensus` | string |  | the consensus, compact (no spacers): what you would export or align |
| `length` | number |  | its length in bases |
| `ambiguousPositions` | number |  | positions written as an IUPAC code. Wire it into a gate, but read `readsUsed` first, because the number means two different things |
| `readsUsed` | number |  | how many reads went in. With 1, an ambiguity is low confidence; with 2, it is disagreement |
| `trimmedFromEnds` | number |  | positions the consensus's own trimming stage removed |
| `reading` | string |  | the same sentence the editor shows for this run, generated from it |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "consensus_from_traces",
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

### demultiplex_reads

**Demultiplex reads**: _Which index did each read come from, and how many cannot be assigned reliably?_

Assign reads to the index each one came from, and say how many could NOT be assigned reliably: a hit further from a barcode than the set's guaranteed correction radius is not that barcode, and counting it as one is how a demultiplexing report hides a failed run.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The index set's guaranteed correction radius bounds what may be corrected.

**Does not:**
- A hit further from a barcode than that radius is not assigned, which is what keeps a failed run visible.
- Index reads only: it does not detect index hopping.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `barcodes` | string[] | **yes** |  |  | the index set the reads were tagged with. |
| `reads` | string[] | **yes** |  |  | the observed index reads to assign. |
| `metric` | `"hamming"` · `"seqlev"` · `"levenshtein"` |  | `"seqlev"` |  | must match the error model the set was designed under. Values: hamming (Hamming (substitutions)), seqlev (Sequence-Levenshtein (indels)), levenshtein (Levenshtein). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | each read with the barcode it was assigned to and the distance |
| `assigned` | number |  | reads assigned within the guaranteed correction radius |
| `ambiguous` | number |  | reads whose nearest barcode is further than the set can correct: these are NOT that sample |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "demultiplex_reads",
  "arguments": {
    "barcodes": [],
    "reads": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### detect_kinetic_modifications

**Detect kinetic modifications**: _Which bases of this reference make the polymerase pause longer than unmodified DNA would according to these PacBio subreads' kinetics, which modification (m6A, m4C, 5mC) explains each pause, and in what fraction of the molecules?_

Detect DNA base modifications from PacBio polymerase kinetics, as kineticsTools ipdSummary does: every subread's interpulse durations (the ip tag) are normalised, averaged per reference base and strand, and compared with the IPD an in-silico control model predicts for unmodified DNA in the same 15-base context. With identify set, a Viterbi decoder over each strand also names which bases are m6A, m4C or (after Tet1 conversion) 5mC, with a phred-scaled identificationQv, and marks the neighbouring peaks each one explains. With methyl_fraction set, each identified base (or, without identify, each detected site) also gets the fraction of molecules carrying the modification and a 95% bootstrap interval, from ipdSummary's two-exponential mixture fit. With control_sam (subreads of whole-genome-amplified DNA aligned to the same reference) the in-silico model is replaced by ipdSummary's case-control test: a one-sided Welch test of case against control IPDs at every base both measured. HiFi reads made with ccs --hifi-kinetics (per-strand fi/ri tags under a CCS read group, aligned or not) are read too: each read is split into one record per strand as ccs-kinetics-bystrandify does, and each strand is aligned to the reference (minimap2 map-hifi with =/X CIGARs) before the same test. Returns per-base IPD ratios with a Student-t detection score, the bases that pass (the GFF calls, typed by modification when identified), a summary per template base, and ipdSummary's CSV and GFF.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Subreads were aligned with =/X CIGARs (pbmm2) to this reference and keep their raw ip tag; HiFi reads keep ccs's per-strand kinetics tags (fi, fp, fn, ri, rp, rn).
- The control model matches the sequencing chemistry: by default it is picked from the read groups' binding kit, sequencing kit and basecaller version as ipdSummary picks it (pbcore's chemistry table, then kineticsTools' loader: SP2-C2 for Sequel S/P1 and S/P2, SP3-C3 for later Sequel kits); RS II P6-C4 and the generic unknown model are read only when named, and a chemistry with no model (Revio, or one missing from the table) is refused unless a model is named.
- Coverage per strand is enough for a t-test on the per-base IPDs; an uncalled base at low coverage is weak evidence of no modification.

**Does not:**
- Identification names only m6A, m4C and Tet1-converted 5mC (read as 5caC); native 5mC, 4mC variants and other modifications are not named.
- Case-control needs a control of the same strain without modifications (whole-genome amplified); identification is switched off against a control, as in ipdSummary.
- The modified fraction assumes each site's IPDs are a two-component exponential mixture; at low coverage its interval routinely spans 0 to 1.
- HiFi reads are re-aligned per strand with minimap2's map-hifi preset, where PacBio's workflow uses pbmm2; a base's IPDs can differ where the two aligners place an indel differently. Secondary, supplementary and hard-clipped HiFi records are left out.

**Validated:** against the reference implementation by 5 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `control_sam` | string |  |  |  | optional: a control sample's subreads (whole-genome-amplified DNA, so unmodified) aligned to the same reference, as SAM with ip tags and @RG, as ipdSummary --control. Given, each base is tested against the control instead of the in-silico model. Advanced. |
| `alignment_sam` | string | **yes** |  |  | the aligned PacBio subreads as SAM with their ip tag and @RG header (its DS carries FRAMERATEHZ): samtools view -h of the region; or HiFi reads, aligned or unaligned, carrying ccs's fi/fp/fn/ri/rp/rn kinetics tags under a READTYPE=CCS read group. |
| `hifi_min_coverage` | number |  | `1` | ≥ 1 | HiFi reads only: a strand becomes a record when it has at least this many full passes (fn or rn), as ccs-kinetics-bystrandify --min-coverage. Advanced. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the subreads were aligned to, or of a window of it whose header names the window (>contig:start-end). Without it the open record is the reference. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a contig:start-end header when the reference carries one. Advanced. |
| `model` | `"auto"` · `"SP2-C2"` · `"SP3-C3"` · `"P6-C4"` · `"unknown"` |  | `"auto"` |  | the in-silico control model: auto picks it from the read groups' chemistry (binding kit, sequencing kit and basecaller version, decoded by pbcore's chemistry table) as ipdSummary does, SP2-C2 for Sequel S/P1 and S/P2 kits and SP3-C3 for later Sequel, Sequel II and IIe kits (HiFi included); or name one: SP2-C2, SP3-C3, P6-C4 (RS II P6-C4) or unknown (kineticsTools' fallback, which ipdSummary reads only as --ipdModel). |
| `pvalue` | number |  | `0.01` | 1e-12–1 | a base is called when its one-sided t-test p-value is below this (score above −10·log10 p), as ipdSummary --pvalue. |
| `min_coverage` | number |  | `3` | ≥ 0 | a call needs MORE than this many IPDs at the base, as ipdSummary --minCoverage. |
| `max_coverage` | number |  | `-1` |  | IPDs used per base, first n after sorting, as ipdSummary --maxCoverage. The default −1 is ipdSummary's own, which drops the last IPD at every base. Advanced. |
| `cap_percentile` | number |  | `99` | 50–100 | percentile at which each window's IPDs are capped before averaging, as ipdSummary --cap_percentile. Advanced. |
| `reference_stride` | number |  | `1000` | ≥ 100 | window size the reference is processed in (the cap and read sampling are per window), as ipdSummary --referenceStride. Advanced. |
| `max_alignments` | number |  | `1500` | ≥ 1 | subreads used per window; more are sampled down to this, as ipdSummary --maxAlignments. Advanced. |
| `min_mapq` | number |  | `-1` | -1–255 | minimum mapping quality, as ipdSummary --mapQvThreshold. Advanced. |
| `identify` | (`"m6A"` · `"m4C"` · `"m5C_TET"`)[] |  | `[]` |  | modifications to name, as ipdSummary --identify: m6A, m4C, and m5C_TET for DNA Tet1-converted before sequencing. Empty detects only (ipdSummary itself defaults to m6A,m4C). |
| `identify_min_coverage` | number |  | `5` | ≥ 0 | the decoder reads only bases with MORE than this many IPDs, as ipdSummary --identifyMinCov. Advanced. |
| `methyl_fraction` | boolean |  | `false` |  | also estimate the fraction of molecules carrying the modification, with a 95% bootstrap interval, as ipdSummary --methylFraction: at identified bases with identify set, otherwise at every site with p below the threshold. |
| `methyl_min_coverage` | number |  | `10` | ≥ 0 | a fraction is estimated only at bases with MORE than this many IPDs, as ipdSummary --methylMinCov; a detected site with fewer reports nan. Advanced. |
| `model_trees` | number |  | `0` | ≥ 0 | trees of the model to use, as ipdSummary --modelIters; 0 uses every tree. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sites` | any |  | one row per base and strand with three or more IPDs: 0-based position, strand (0 forward), base, score, trimmed mean IPD, its standard error, model prediction, IPD ratio, IPDs used; against a control, caseControl holds both samples' means, deviations and IPD counts (the control mean then stands in the prediction's place) |
| `calls` | any |  | the sites that pass the score and coverage filters, plus every identified modification (ipdSummary's GFF records); identified rows carry modification, identificationQv and llr |
| `identified` | any |  | the calls the decoder named (identify mode): position, strand, modification, identificationQv |
| `fractions` | any |  | the bases with a modified-fraction estimate: position, strand, modification when identified, frac with its 95% interval fracLow–fracUp (NaN where a detected site had too few IPDs) |
| `control` | any |  | case-control mode: the control sample's read group and how many of its alignments were used or set aside |
| `hifi` | any |  | HiFi input: reads read, records left out (secondary, supplementary, hard-clipped), strand records written and those dropped (too few passes, a zero pulse width), and how many strands aligned to the reference |
| `callCount` | number |  | bases called |
| `summary` | any |  | per template base: sites measured, calls, mean IPD ratio |
| `csv` | string or null |  | ipdSummary's CSV (1-based positions), with frac, fracLow and fracUp columns when the fraction is estimated |
| `gff` | string or null |  | ipdSummary's GFF: modified_base records, or m6A/m4C/m5C records with identificationQv when identified; frac, fracLow and fracUp attributes when the fraction is estimated |
| `tally` | any |  | subreads, windows sampled, sites, bases with too few IPDs, reads filtered |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "detect_kinetic_modifications",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### draw_trace

**Draw trace**: _Draw this window of the read as a figure._

Draw a window of a Sanger read as an SVG figure: the four dye traces over their called bases, the per-base Phred bars and a base ruler. The same geometry the Chromatogram tab draws with, so the figure and the tab put every peak in the same place. Name the window around whatever you are asking about (a mutation site, a trim bound, an ambiguous call) because a whole 1,000-base read drawn at once shows nothing.

<sub>read-only · runs locally on the engine · long-running</sub>

**No scientific claim:** Draws a figure of the trace; computes no quantity.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace file to draw: its name (`read_F.ab1`) or its project file id. A file id is project-specific, so a template ships this unset. |
| `from` | number |  | `1` | ≥ 1 | first base drawn, 1-based and inclusive. Clamped into the read. |
| `bases` | number |  | `60` | 5–500 | how many bases to draw. Keep it to a window you can read: past about 120 the peaks are narrower than the letters over them. |
| `width` | number |  | `900` | 200–4000 | figure width. It SETS the per-base zoom for the window asked for, never crops it. In px. |
| `trace_height` | number |  | `180` | 60–800 | height of the peak band, under the ruler, quality and base rows. In px. Advanced. |
| `palette` | `"classic"` · `"cvd"` · `"print"` |  | `"print"` |  | which ink each dye is drawn in. `print` is the default here because the figure travels outside the app and onto white; `cvd` is the color-vision-deficiency-safe set. Values: classic (Classic (ABI)), cvd (Color-blind safe), print (Print (on white)). |
| `quality` | boolean |  | `true` |  | print the per-base Phred bars. A file with no confidence (many SCFs) draws none whatever this says. |
| `bases_row` | boolean |  | `true` |  | print the called bases between the ruler and the peaks. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `svg` | string or null |  | the trace window as an SVG figure |
| `width` | number | px | figure width in px |
| `height` | number | px | figure height in px |
| `read` | string |  | the read drawn |
| `firstBase` | number |  | first base drawn, 1-based inclusive, AFTER clamping into the read |
| `lastBase` | number |  | last base drawn, 1-based inclusive |
| `sequence` | string |  | the calls in the window drawn, so the picture and the string cannot disagree |
| `meanQuality` | number |  | mean Phred over the window drawn, or 0 when the file carries no confidence: read `hasQuality` beside it rather than reading 0 as bad calls |
| `hasQuality` | boolean |  | whether this file carries per-base confidence at all |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "draw_trace",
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

### fastq_qc

**FASTQ QC**: _Is this FASTQ run fit to use, module by module, the way a FastQC report would grade it?_

FastQC's report on FASTQ reads, every module a default FastQC run reports: per-base quality boxes, per-tile quality (when the headers carry a tile), per-sequence quality, per-base sequence content, per-sequence GC against FastQC's theoretical normal, per-base N content, sequence length distribution, duplication levels, overrepresented sequences with their possible source, and adapter content, each with FastQC's own pass/warn/fail grade and the limit it was graded on. The numbers are FastQC 0.13.0's, checked against the real program, including its quirks: a read's mean quality is the integer mean of its characters, GC is counted on the read cut to a whole 100 (or 1,000) bases, duplication is counted on the first 50 bases, and an adapter found at a position counts at every position after it, so the curve is cumulative. FastQC does not detect the encoding: Phred+33 unless you say 64. It does not trim or filter anything.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Quality scores are Phred at the stated offset; FastQC does not infer it.
- The adapter list is the one the library could carry (FastQC's own list unless one is given).

**Does not:**
- No k-mer module: FastQC's own defaults switch it off.
- Grades use FastQC's default limits.

**Not read from this result:** FastQC's own answer is a pass, warn or fail grade per module, which the outputs carry; the FASTQ canvas draws those grades and writes no sentence over them.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `reads` | string | **yes** |  |  | the reads, as FASTQ: four lines per record, quality line required. |
| `grouping` | `"linear"` · `"none"` · `"exponential"` |  | `"linear"` |  | how read positions pool into one group: FastQC's default (the first 9 bases one by one, then groups sized to stay under 75), none (one per base, --nogroup) or exponential (--expgroup). |
| `phred_offset` | number |  | `33` | 33–64 | quality encoding: 33 for every modern FASTQ, 64 only for pre-1.8 Illumina (FastQC's --phred64). Advanced. |
| `adapters` | string |  |  |  | adapters to search for, in FastQC's --adapters format (a name, a tab, a sequence, one per line). Unset searches FastQC's own list. Advanced. |
| `contaminants` | string |  |  |  | sequences an overrepresented read is matched against for its possible source, in FastQC's --contaminants format (a name, a tab, a sequence, one per line). Unset uses FastQC's own list. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `report` | any |  | every module's table and grade: perBaseQuality (boxes), perTileQuality (null without tiles), perSequenceQuality, perBaseContent, perSequenceGc (counts, theoretical, mode, stdev, deviationPercent), nContent, lengthDistribution, duplication (percentOfTotal, percentRemaining), overrepresented (sequences with count, percentage, possibleSource), adapterContent |
| `grades` | any |  | module name to pass, warn or fail |
| `failed` | number |  | how many modules FastQC would fail |
| `gcDeviationPercent` | number | % | how far the per-read GC distribution sits from FastQC's normal, as a percent of reads |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fastq_qc",
  "arguments": {
    "reads": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### map_reads

**Map reads**: _Where on the reference does each read or contig align, with what MAPQ, as SAM?_

Map sequencing reads (FASTQ or FASTA) or assembled contigs onto a reference and return the alignment as SAM, the file a pileup viewer, a variant caller or `samtools` reads next. This is minimap2 (minimizer seeds, chaining, banded dual-affine extension with inversion detection, MAPQ), ported and checked record for record against the minimap2 2.31 CLI under every `preset` it offers: Illumina short reads (`sr`, the default), RNA-seq across introns (`splice:sr` for short reads, `splice` and `splice:hq` for long RNA or cDNA, which also report every splice junction with its read support), Nanopore, PacBio HiFi and CLR, accurate long reads, Illumina Complete Long Reads, assemblies at three divergence levels, and all-vs-all read overlaps (`ava-pb`, `ava-ont`, where the reads are their own reference and the output is PAF). Give `mates` to map read pairs (`sr` and `splice:sr`): the two inputs pair record for record, mate 2 facing mate 1 (FR), and pairing lifts a mate placed in a repeat by its uniquely placed partner. Leave `reference` unset to map against the record this step runs on; a multi-record FASTA maps against every record.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The preset matches the read type (short reads, long reads, assemblies).

**Does not:**
- A read in a repeat is placed once with a low MAPQ, not at every copy.
- Mapping only: variant calling is a separate step.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `reads` | string | **yes** |  |  | the reads: FASTQ (quality kept in the SAM) or FASTA (QUAL written as `*`). |
| `mates` | string |  |  |  | mate-2 reads, pairing record for record with `reads`. Empty maps the reads single-end. |
| `reference` | string |  |  |  | what to map against: bases, or a FASTA with one or more records. Unset, it is the record this step runs on. |
| `preset` | `"sr"` · `"splice:sr"` · `"splice"` · `"splice:hq"` · `"map-ont"` · `"lr:hq"` · `"map-hifi"` · `"map-pb"` · `"map-iclr"` · `"lr:hqae"` · `"asm5"` · `"asm10"` · `"ava-pb"` · `"ava-ont"` · `"asm20"` |  | `"sr"` |  | what is being mapped (`-x`): it sets every option below to minimap2's values for that data. The defaults shown are the short-read preset's; an option left unset takes the chosen preset's own value. Values: sr (Short reads), splice:sr (Short RNA-seq reads), splice (Long RNA reads, cDNA), splice:hq (Accurate long RNA reads), map-ont (Nanopore), lr:hq (Accurate long reads), map-hifi (PacBio HiFi), map-pb (PacBio CLR), map-iclr (Illumina Complete Long Reads), lr:hqae (Assembly evaluation), asm5 (Assembly, ~0.1% divergent), asm10 (Assembly, ~1% divergent), ava-pb (PacBio all-vs-all overlaps), ava-ont (Nanopore all-vs-all overlaps), asm20 (Assembly, several % divergent). |
| `homopolymer_compressed` | boolean |  | `false` |  | seed on homopolymer-compressed sequence (`-H`), so runs of one base count once: the PacBio CLR preset's answer to its length errors in homopolymers. Advanced. |
| `k` | number |  | `21` | 1–28 | k-mer size of the minimizer seeds (`-k`). Advanced. |
| `w` | number |  | `11` | 1–255 | minimizer window (`-w`): one seed kept per this many consecutive k-mers. Advanced. |
| `max_seed_occurrence` | number |  | `1000` | ≥ 1 | seeds occurring more often than this in the reference are skipped (`-f`); the query length they cover is what `rep_len` reports, and it lowers MAPQ. Advanced. |
| `min_minimizers` | number |  | `2` | ≥ 1 | fewest seeds a chain may have (`-n`). Advanced. |
| `bandwidth` | number |  | `100` | ≥ 1 | band of the chaining and alignment dynamic programming (`-r`, first value): the most the two sequences may drift against each other inside one chain. In bp. Advanced. |
| `bandwidth_long` | number |  | `100` | ≥ 1 | wider band for the long join (`-r`, second value): when the best chain leaves much of a long read unexplained, its seeds are re-chained in this band. No effect under the short-read preset. In bp. Advanced. |
| `max_gap` | number |  | `100` | ≥ 1 | a chain stops at a gap longer than this between seeds (`-g`). In bp. Advanced. |
| `min_chain_score` | number |  | `25` | ≥ 0 | lowest chaining score kept (`-m`), roughly the number of matching bases the seeds cover. |
| `match_score` | number |  | `2` | 1–127 | score per matching base (`-A`). Advanced. |
| `mismatch_penalty` | number |  | `8` | 0–127 | penalty per mismatch (`-B`). Advanced. |
| `transition_penalty` | number |  | `0` | 0–127 | penalty for a transition (A↔G, C↔T) mismatch (`-b`); 0 scores it as any mismatch. Illumina Complete Long Reads use 4. Advanced. |
| `gap_open` | number |  | `12` | 0–127 | gap-open penalty of the short-gap cost (`-O`, first value). Advanced. |
| `gap_open_long` | number |  | `24` | 0–127 | gap-open penalty of the long-gap cost (`-O`, second value); a gap costs the cheaper of the two. Advanced. |
| `gap_extend` | number |  | `2` | 1–127 | per-base extension of the short-gap cost (`-E`, first value). Advanced. |
| `gap_extend_long` | number |  | `1` | 1–127 | per-base extension of the long-gap cost (`-E`, second value). Advanced. |
| `zdrop` | number |  | `100` | ≥ 0 | Z-drop (`-z`): stop extending when the score falls this far below its best, which clips a read at a junction instead of forcing it through. Advanced. |
| `noncanonical_penalty` | number |  | `9` | 0–127 | cost of a splice site that is not GT..AG, GC..AG or AT..AC (`-C`). Only the splice presets align across introns. Only applies when preset is splice or splice:hq or splice:sr. Advanced. |
| `max_intron` | number |  | `200000` | ≥ 1 | longest intron an alignment may span (`-G`); it also sets the reference gap and both chaining bands, as minimap2 does. In bp. Only applies when preset is splice or splice:hq or splice:sr. Advanced. |
| `zdrop_inversion` | number |  | `100` | ≥ 0 | Z-drop at which a stalled long alignment is tested for an inversion (`-z`, second value); an inverted segment found there is written as its own record. Advanced. |
| `end_bonus` | number |  | `10` | ≥ 0 | bonus for reaching the read's end (`--end-bonus`); higher prefers end-to-end alignment over soft-clipping. Advanced. |
| `min_dp_score` | number |  | `40` | ≥ 0 | lowest peak alignment score kept (`-s`). |
| `max_fragment_length` | number |  | `800` | ≥ 1 | longest fragment (insert) two mates may span and still pair (`--frag`/`-I`). In bp. Only applies when mates is set. |
| `secondary_ratio` | number |  | `0.5` | 0–1 | a secondary placement is kept when its score is at least this fraction of the primary's (`-p`). |
| `max_secondary` | number |  | `20` | ≥ 0 | most secondary placements kept per read (`-N`). |
| `output_format` | `"sam"` · `"paf"` |  |  |  | SAM (`-a`, every read with its alignment) or PAF (minimap2's default: one line per hit, no read sequence). Unset: PAF for the all-vs-all presets, SAM otherwise. Values: sam (SAM), paf (PAF). |
| `base_alignment` | boolean |  | `false` |  | in PAF, align base by base (`-c`): exact ends, CIGAR as `cg:Z`, NM. Off, a hit's coordinates are its chain's ends, which is much faster. SAM always aligns. Only applies when output_format is paf. |
| `write_secondary` | boolean |  | `false` |  | also write secondary records to the SAM (`--secondary=yes`); off, they are counted but not written, as minimap2 does for short reads. |
| `mark_duplicates` | boolean |  | `false` |  | mark PCR and optical duplicates (`samtools fixmate -m`, `sort`, `markdup`): reads whose 5′ ends, strands and mate position match are copies of one fragment; the best by base quality is kept and the rest flagged 0x400. The SAM comes back sorted by coordinate, and flagstat, coverage and depth then count the flags. |
| `markdup_mode` | `"t"` · `"s"` |  | `"t"` |  | what makes two reads duplicates (`-m`): the template's two outer ends (samtools' default, as Picard), or each read's start by strand. Values: t (Template ends), s (Read starts). Only applies when mark_duplicates is true. |
| `markdup_optical_distance` | number |  | `0` | ≥ 0 | also call a duplicate optical when its Illumina tile x/y lies within this many pixels of the original's (`-d`); 0 is off. Illumina suggests 100 for unpatterned flow cells and 2,500 for patterned ones. In px. Only applies when mark_duplicates is true. |
| `markdup_remove` | boolean |  | `false` |  | remove the duplicates from the SAM instead of flagging them (`-r`). Only applies when mark_duplicates is true. |
| `markdup_supplementary` | boolean |  | `false` |  | also flag the supplementary, secondary and unmapped records of a duplicate (`-S`). Only applies when mark_duplicates is true. |
| `markdup_tag` | boolean |  | `false` |  | tag each duplicate with the name of the read it copies (`do:Z`, `-t`). Only applies when mark_duplicates is true. |
| `depth` | `"none"` · `"covered"` · `"all"` |  | `"none"` |  | per-base read depth of the SAM written (`samtools depth`): off; every position inside some read's span (an intron or deletion inside a read prints 0); or every position of each reference a read landed on (`-a`). Reads that are unmapped, secondary, QC-failed or duplicate are not counted. Values: none (Off), covered (Covered positions), all (Every position (-a)). |
| `depth_count_deletions` | boolean |  | `false` |  | count a read's deletions toward the depth under them (`-J`); off, a deleted base is not covered by that read. Only applies when depth is covered or all. |
| `depth_remove_overlaps` | boolean |  | `false` |  | count the overlap of a read pair once (`-s`): the second mate starts counting where the first ended. Only applies when depth is covered or all. |
| `depth_min_base_quality` | number |  | `0` | 0–93 | a base below this quality does not count (`-q`). Only applies when depth is covered or all. |
| `depth_min_mapping_quality` | number |  | `0` | 0–255 | a read below this mapping quality does not count (`-Q`). Only applies when depth is covered or all. |
| `depth_min_read_length` | number |  | `0` | ≥ 0 | a read with fewer aligned bases than this (soft clips excluded) does not count (`-l`). In bp. Only applies when depth is covered or all. |
| `md_tag` | boolean |  | `false` |  | write MD tags (`--MD`); the consensus uses them to trust reads with edits nearby less. |
| `consensus` | `"off"` · `"fasta"` · `"fastq"` · `"pileup"` |  | `"off"` |  | the sample's sequence called from the reads over the reference (`samtools consensus`); N where no call is confident. Values: off (Off), fasta (FASTA), fastq (FASTQ (with quality)), pileup (Pileup (every column)). |
| `consensus_mode` | `"bayesian"` · `"bayesian_p"` · `"bayesian_m"` · `"bayesian_116"` · `"simple"` |  | `"bayesian"` |  | how a column is called (`-m`). Values: bayesian (Bayesian), bayesian_p (Bayesian, precise), bayesian_m (Bayesian, blended), bayesian_116 (Bayesian (samtools 1.16)), simple (Simple counting). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_profile` | `"none"` · `"hiseq"` · `"hifi"` · `"r10.4_sup"` · `"r10.4_dup"` · `"ultima"` |  | `"none"` |  | a platform's quality calibration and tuned parameters (`-X`). Values: none (None), hiseq (Illumina HiSeq), hifi (PacBio HiFi), r10.4_sup (Nanopore R10.4 simplex (sup)), r10.4_dup (Nanopore R10.4 duplex), ultima (Ultima Genomics). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_positions` | `"covered"` · `"reference"` · `"all"` |  | `"covered"` |  | which positions are written. Values: covered (Covered span), reference (Whole reference (-a)), all (Every reference (-aa)). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_fill_reference` | boolean |  | `false` |  | the reference's base where no read gives one (`-T`), instead of N. Only applies when consensus is fasta or fastq or pileup. |
| `consensus_region` | string |  | `""` |  | one region (`-r`): name or name:start-end, 1-based. Only applies when consensus is fasta or fastq or pileup. |
| `consensus_show_deletions` | boolean |  | `false` |  | write a deletion as `*` (`--show-del`). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_show_insertions` | boolean |  | `true` |  | write inserted bases (`--show-ins`). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_ambiguity` | boolean |  | `false` |  | a heterozygous call as its IUPAC code (`-A`). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_min_depth` | number |  | `1` | ≥ 1 | fewer usable reads than this is N (`-d`). Only applies when consensus is fasta or fastq or pileup. |
| `consensus_args` | string |  | `""` |  | further `samtools consensus` options, applied last (e.g. `--min-MQ 20 -t :hiseq`); all but files and threads. Only applies when consensus is fasta or fastq or pileup. |
| `variants` | boolean |  | `false` |  | call SNVs and indels from the SAM written (`bcftools mpileup \| bcftools call -mv`): genotype, quality, allelic depths and strand counts per site, as VCF. |
| `variants_indels` | boolean |  | `true` |  | call indels too, with bcftools' default indel model (off is `-I`, SNVs only). Only applies when variants is true. |
| `variants_baq` | boolean |  | `true` |  | recalibrate base qualities by their alignment uncertainty near indels (BAQ, bcftools' default; off is `-B`). Only applies when variants is true. |
| `variants_full_baq` | boolean |  | `false` |  | run BAQ on every read at a column with an indel, not only the reads it is likely to change (`-D`; nothing with BAQ off). Only applies when variants is true. |
| `variants_adjust_mq` | number |  | `0` | 0–255 | cap the mapping quality of reads with many high-quality mismatches (`-C`; 50 for BWA reads, 0 is off, values up to 10 do nothing). Only applies when variants is true. |
| `variants_min_mapping_quality` | number |  | `0` | 0–255 | skip reads below this mapping quality (`-q`). Only applies when variants is true. |
| `variants_min_base_quality` | number |  | `1` | 0–93 | skip bases below this quality (`-Q`). Only applies when variants is true. |
| `variants_max_depth` | number |  | `250` | 1–255 | most reads piled up per position (`-d`); at most 255, where bcftools starts downsampling at random. Only applies when variants is true. |
| `variants_count_orphans` | boolean |  | `false` |  | keep reads paired but not properly paired (`-A`). Only applies when variants is true. |
| `variants_overlap_adjustment` | boolean |  | `true` |  | where two mates overlap, count the shared bases once by zeroing one mate's qualities (off is `-x`). Only applies when variants is true. |
| `variants_min_indel_reads` | number |  | `2` | ≥ 1 | fewest reads carrying an indel for it to be considered (`-m`). Only applies when variants is true. |
| `variants_min_indel_fraction` | number |  | `0.05` | 0–1 | smallest fraction of reads carrying an indel for it to be considered (`-F`). Only applies when variants is true. |
| `variants_gap_open` | number |  | `40` | 0–255 | phred-scaled probability that sequencing opens a gap (`-o`); lower calls more indels. Only applies when variants is true. |
| `variants_gap_extend` | number |  | `20` | 0–255 | phred-scaled probability that sequencing extends a gap (`-e`). Only applies when variants is true. |
| `variants_homopolymer` | number |  | `500` | ≥ 0 | how strongly a homopolymer run lowers an indel's quality (`-h`); lower trusts indels in runs less. Only applies when variants is true. |
| `variants_indel_size` | number |  | `110` | ≥ 20 | approximate largest indel considered, in bases (`--indel-size`, at least 20). Only applies when variants is true. |
| `variants_indel_bias` | number |  | `1` | ≥ 0 | raise to favour indel recall over precision (`--indel-bias`). Only applies when variants is true. |
| `variants_max_indel_depth` | number |  | `250` | ≥ 1 | positions this deep or deeper get no indel call (`-L`). Only applies when variants is true. |
| `variants_prior` | number |  | `0.0011` | 0–0.99 | the mutation-rate prior (`call -P`): higher calls more sites. Only applies when variants is true. |
| `variants_keep_reference` | boolean |  | `false` |  | also write the positions where the reads agree with the reference (`call -m` without `-v`): one record per covered position, variant or not. Only applies when variants is true. |
| `variants_args` | string |  | `""` |  | further `bcftools mpileup` options (`--max-BQ`, `--delta-BQ`, `--ff`, `-M`, `-E`). Only applies when variants is true. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sam` | string |  | the alignment as SAM text (header + records), as `minimap2 -ax <preset>` writes it. Open it in the pileup, or hand it to a variant caller |
| `paf` | string |  | the hits as PAF, as minimap2 writes it by default (empty when the output is SAM); for the all-vs-all presets, every overlap between two reads |
| `mapped` | number |  | reads with a primary placement |
| `unmapped` | number |  | reads with none |
| `properlyPaired` | number |  | reads in a proper pair (0 when mapped single-end) |
| `mapq0` | number |  | mapped reads with MAPQ 0: placed, but with an equally good placement elsewhere |
| `meanIdentity` | number or null |  | mean identity of primary alignments, matching bases over aligned columns (0–1). Null when no read aligned, so there is nothing to measure: a 0 would read as every base mismatched |
| `stats` | any |  | every count: reads, fragments, mapped, unmapped, MAPQ bins, proper pairs, supplementary and secondary placements, reads spanning an intron, and per reference its reads and covered bases |
| `options` | any |  | every minimap2 option the run used, with its flag, the preset value, and whether it was changed |
| `junctions` | string |  | splice junctions as `minimap2 --write-junc` writes them (BED-like: reference, start, end, read, motif score, strand; one line per intron per read, primary alignments of MAPQ 10 or more). Empty outside the splice presets |
| `junctionTable` | any |  | each distinct junction once: reference, start, end, strand, motif score (6 = GT..AG) and the number of reads that support it |
| `flagstat` | string |  | `samtools flagstat` of the SAM written, as samtools prints it (QC-passed + QC-failed: total, primary, secondary, supplementary, duplicates, mapped, paired, properly paired, singletons, mates on another reference). Empty for PAF. Null for PAF output, which writes no SAM to summarize |
| `coverage` | any |  | `samtools coverage` of the SAM written: per reference its reads, covered bases, percent covered, mean depth, mean base quality and mean mapping quality (reads that are unmapped, secondary, QC-failed or duplicate excluded, as samtools does). Null for PAF output, which writes no SAM to summarize |
| `markdup` | string |  | `samtools markdup`'s statistics when duplicates were marked: reads examined, pairs and singles, duplicate pairs and singles, optical duplicates, and the estimated library size. Empty otherwise |
| `depth` | string |  | `samtools depth` of the SAM written, as samtools prints it (reference, 1-based position, depth; one line per position). Empty unless `depth` asks for it |
| `consensus` | string |  | `samtools consensus` of the SAM written, as samtools prints it (FASTA, FASTQ or pileup). Empty unless `consensus` asks for it |
| `consensusSummary` | any |  | the consensus counted: sequences, bases, N (no call), IUPAC ambiguity codes, lower-case and deletion calls, mean quality, and the samtools arguments used |
| `vcf` | string |  | SNVs called from the SAM written, as `bcftools call -mv` writes the VCF (GT, PL, AD; DP, DP4, MQ and the bias tests per site). Empty unless `variants` is on. Open it in the variant viewer |
| `calls` | any |  | each call: contig, position, reference and alternate alleles, QUAL, genotype, depth, DP4, allelic depths, PL and mean mapping quality. Empty unless `variants` is on |
| `variantSummary` | any |  | the calls counted: SNVs, indels, homozygous and heterozygous, transitions and transversions among the SNVs, covered positions, and the bcftools command used |
| `reading` | string |  | what the run found, generated from its counts: the conclusion, then each qualifier the run earned |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "map_reads",
  "arguments": {
    "reads": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### profile_methylation_bias

**Profile methylation bias**: _Does the methylation level depend on the position along the read in this bisulfite library, and which read ends should be left out of calling?_

Profile methylation along the read (M-bias) in bisulfite or EM-seq alignments, as MethylDackel mbias does: for each conversion strand (OT, OB, CTOT, CTOB), mate and position along the read, the methylated and unmethylated calls, and the inclusion bounds MethylDackel suggests where end repair or adapter read-through bends the profile. The bounds feed call_bisulfite_methylation's bounds_ot … bounds_ctob.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads were aligned by a bisulfite-aware aligner to this reference, and RNAME names the same contig.
- The region holds enough calls per read position for the profile to mean something; a few hundred reads is a floor.

**Does not:**
- Positions are along the read as stored in the alignment, so a reverse-strand read counts from its alignment's left end, as MethylDackel's does.
- Mates are counted separately and their overlap is not resolved.
- The suggestion is a heuristic; read the profile before applying it.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the bisulfite alignments as SAM (samtools view -h of the region), coordinate-sorted. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the reads were aligned to, or of a window of it whose header names the window (>chr11:2695001-2705000). Without it the open record is the reference. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header when it names a window. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a chr:start-end header when the reference carries one. Advanced. |
| `cpg` | boolean |  | `true` |  | profile cytosines in a CpG context. |
| `chg` | boolean |  | `false` |  | profile cytosines in a CHG context. |
| `chh` | boolean |  | `false` |  | profile cytosines in a CHH context. |
| `min_mapq` | number |  | `10` | 0–255 | minimum MAPQ of a read. |
| `min_phred` | number |  | `5` | 1–93 | minimum Phred quality of a base. |
| `min_conversion` | number |  | `0` | 0–1 | drop reads whose non-CpG conversion is below this fraction (0 keeps all). Advanced. |
| `keep_dupes` | boolean |  | `false` |  | count reads marked as duplicates. Advanced. |
| `keep_singleton` | boolean |  | `false` |  | count paired reads whose mate did not align. Advanced. |
| `keep_discordant` | boolean |  | `false` |  | count pairs not flagged properly paired. Advanced. |
| `ignore_nh` | boolean |  | `false` |  | ignore NH tags (by default NH > 1 drops a read as a multimapper). Advanced. |
| `min_insert` | number |  | `0` | ≥ 0 | minimum insert size of a paired read. Advanced. |
| `max_insert` | number |  | `2000` | ≥ 0 | maximum insert size of a paired read. Advanced. |
| `regions_bed` | string |  |  |  | restrict to these regions: BED text, contig names as the SAM's RNAME spells them (MethylDackel -l); empty uses the whole window. Advanced. |
| `keep_strand` | boolean |  | `false` |  | with a BED, honour its strand column: a + region keeps only top-strand reads, a - region only bottom-strand ones (--keepStrand). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `profile` | any |  | one row per conversion strand, mate and 1-based read position with a call: methylated and unmethylated calls |
| `suggestedBounds` | any |  | per conversion strand with calls: read 1 first,last and read 2 first,last to include (0 keeps the end), ready for bounds_ot … bounds_ctob |
| `txt` | string or null |  | MethylDackel's mbias --txt table |
| `tally` | any |  | where every read went: used, or the filter that dropped it |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "profile_methylation_bias",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### profile_ribosome_footprints

**Profile ribosome footprints**: _Where in these footprints is the ribosome's P site, are they 3-nt periodic, and which ORFs on this transcript are translated?_

Read ribosome-profiling (Ribo-seq) footprints aligned to transcripts: the P-site offset of every read length learned from reads spanning annotated start (or stop) codons, the 3-nt periodicity (share of P sites in each frame) per region, P sites per 5' UTR, CDS and 3' UTR against the regions' lengths, the metaprofile around start and stop codons, and for one transcript its P sites per nucleotide and per codon and the ORFs whose frame-0 excess says they are translated (RiboCode's test).

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads are ribosome footprints aligned to transcript sequences (a transcriptome alignment), so RNAME is a transcript and the plus strand is the sense strand: unless genome_annotation_gtf is given, when RNAME is a chromosome and the GTF decides which transcript and strand each read belongs to.
- The annotation's 5' UTR, CDS and 3' UTR lengths describe the same transcripts the reads were aligned to; CDS lengths include the stop codon.
- Enough reads span annotated start codons to show the P-site offset; one offset per read length holds across the sample.

**Does not:**
- Per-sample offsets only: no per-transcript offsets, no replicate pooling, no differential translation between conditions.
- ORF calling runs on one transcript, the one given; its gene-level collapse needs genomic coordinates and is not done.
- Codon-level dwell times, frameshift and read-through scores and small-RNA features are not computed.
- On a genome alignment, a footprint crossing a junction the GTF does not carry is dropped rather than forced onto the nearest model, and a footprint on two transcripts is counted on both.

**Validated:** against the reference implementation by 7 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the footprints as SAM, aligned to transcript sequences (samtools view -h of a transcriptome BAM). |
| `genome_annotation_gtf` | string |  |  |  | a GTF, when the SAM is aligned to a GENOME rather than to transcripts: every read is lifted onto the transcripts whose exons contain it (RiboCode's coordinate transform), and the regions come from the GTF instead of annotation_tsv. |
| `annotation_tsv` | string |  |  |  | riboWaltz's annotation table, tab-separated with the header transcript, l_tr, l_utr5, l_cds, l_utr3: the 5' UTR, CDS (stop included) and 3' UTR length of every transcript. Without it the open record is the only annotated transcript, its CDS feature giving the regions. |
| `transcript` | string |  |  |  | the transcript to detail (P sites per nucleotide and codon, ORF calls), as RNAME spells it. Defaults to the open record's name, or, when the open record is a stretch of the genome the reads were aligned to (named like 20:35278418-35285272), to the transcript on it with most footprints. |
| `transcript_fasta` | string |  |  |  | that transcript's sequence as FASTA, for the ORF calls. Defaults to the open record when its name is the transcript. Advanced. |
| `flanking` | number |  | `6` | ≥ 1 | nucleotides a read must extend past the reference codon on both sides to train the offsets. |
| `reference_codon` | `"start"` · `"stop"` |  | `"start"` |  | train the offsets on reads around the start codon or around the second-to-last codon. |
| `extremity` | `"auto"` · `"5end"` · `"3end"` |  | `"auto"` |  | the read end the offset correction anchors on; auto picks the end whose offset is more consistent across lengths. |
| `cl` | number |  | `100` | 1–100 | percentage of read lengths around the median that the frame and metaprofile tables keep (100 keeps every length). Advanced. |
| `indel_threshold` | number |  | `5` | ≥ 0 | drop reads whose query and reference widths differ by more than this (insertions, deletions, soft clips). Advanced. |
| `utr5l` | number |  | `25` | ≥ 1 | metaprofile: nucleotides of 5' UTR shown before the start codon. Advanced. |
| `cdsl` | number |  | `50` | ≥ 1 | metaprofile: nucleotides of CDS shown after the start and before the stop codon. Advanced. |
| `utr3l` | number |  | `25` | ≥ 1 | metaprofile: nucleotides of 3' UTR shown after the stop codon. Advanced. |
| `longest_orf` | boolean |  | `true` |  | ORFs run from the most upstream in-frame start; off, the start is chosen where the P sites downstream turn periodic. |
| `alt_start_codons` | string |  | `""` |  | near-cognate starts to use where no ATG precedes a stop, comma-separated (e.g. CTG,GTG,TTG). |
| `min_aa_length` | number |  | `5` | ≥ 1 | shortest ORF called, in amino acids. |
| `pval_cutoff` | number |  | `0.05` | 0–1 | combined p-value at or below which an ORF is called translated. |
| `stouffer_adjust` | `"none"` · `"galwey"` · `"nyholt"` · `"liji"` · `"gao"` |  | `"none"` |  | shrink the Stouffer combination for the dependence between the frame-1 and frame-2 tests. Advanced. |
| `pval_adjust` | `"fdr_bh"` · `"bonferroni"` · `"holm"` |  | `"fdr_bh"` |  | multiple-testing correction across the transcript's ORFs. Advanced. |
| `genetic_code` | number |  | `1` | ≥ 1 | NCBI translation table for the ORF proteins. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `offsets` | any |  | per read length: share of reads, share around the reference codon, temporary and corrected P-site offsets from the 5' and 3' ends |
| `bestOffset` | number or null |  | the most frequent offset, in nucleotides from the anchoring end |
| `frames` | any |  | P sites per frame in each region (5' UTR, CDS, 3' UTR), count and percentage |
| `regions` | any |  | P sites per region against the regions' share of transcript length |
| `metaprofile` | any |  | P sites at each distance from the start and the stop codon |
| `lengths` | any |  | reads per footprint length |
| `occupancy` | any |  | the detailed transcript's P sites per nucleotide, 0-based |
| `codons` | any |  | the detailed transcript's P sites per codon in the CDS frame (5' UTR and CDS codons first, then 3' UTR): 0-based first-codon position, codons per region and the per-codon counts |
| `orfs` | any |  | the detailed transcript's translated ORFs: 0-based start, stop-codon start, type, frame sums, coverage, the two Wilcoxon p-values, combined and adjusted p, RPKM, protein |
| `orfCount` | number |  | ORFs called translated on the detailed transcript |
| `record` | object or null |  | the open record with every translated ORF written on as a CDS feature (start codon through stop codon, in its exons when the record is a stretch of the genome), what the panel's add-to-map writes. Empty when the detailed transcript is neither the open record nor on it, or no ORF was called |
| `psitePlot` | object or null |  | the detailed transcript's P sites per nucleotide (1-based position), the lane the panel draws over the map |
| `psitePlot.x` | number[] |  |  |
| `psitePlot.series` | object[] |  |  |
| `psitePlot.series[].name` | string |  |  |
| `psitePlot.series[].y` | (number or null)[] |  |  |
| `psitePlot.xLabel` | string |  |  |
| `psitePlot.yLabel` | string |  |  |
| `psitePlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `psitePlot.title` | string |  |  |
| `psitePlot.rules` | object[] |  |  |
| `psitePlot.rules[].y` | number |  |  |
| `psitePlot.rules[].label` | string |  |  |
| `metaprofilePlot` | object or null |  | P sites at each distance (nt) from the start codon and from the stop codon's last nucleotide, one series per anchor, summed over every annotated transcript |
| `metaprofilePlot.x` | number[] |  |  |
| `metaprofilePlot.series` | object[] |  |  |
| `metaprofilePlot.series[].name` | string |  |  |
| `metaprofilePlot.series[].y` | (number or null)[] |  |  |
| `metaprofilePlot.xLabel` | string |  |  |
| `metaprofilePlot.yLabel` | string |  |  |
| `metaprofilePlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `metaprofilePlot.title` | string |  |  |
| `metaprofilePlot.rules` | object[] |  |  |
| `metaprofilePlot.rules[].y` | number |  |  |
| `metaprofilePlot.rules[].label` | string |  |  |
| `tally` | any |  | where every alignment went: kept, unmapped, past the indel threshold, on an unannotated transcript, on the minus strand; on a genome alignment, kept, unmapped, past the indel threshold, with no transcript on that chromosome and strand, not liftable onto any transcript's exons, and on more than one transcript |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "profile_ribosome_footprints",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### read_sequencing_qc

**Read sequencing QC**: _Is a disappointing read the clone's fault or the run's, from the provider's coverage table or summary?_

Read the QC files a sequencing provider returns alongside the reads: a per-base COVERAGE table, or a Plasmidsaurus summary (k-mer composition and the contamination estimate with its named source). These are the numbers that say whether a disappointing read is the clone's fault or the run's: a base called wrong under 3x coverage is a sequencing problem, not a cloning one. For a coverage table it also measures the track's SHAPE, because a mean has none: a run averaging 200x with one uncovered region reads as excellent. The provider states one number and two shapes (20x for an accurate consensus, and a large gap or a sudden large increase meaning an assembly issue or a mixture of plasmid species) so the longest stretch under the line and the largest change in level are both measured and located. How large is large is NOT a number they publish, and none is invented here: the shapes are reported and the call is the reader's.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Depth is counted as htslib piles up the provider's alignments.

**Does not:**
- Reads what the provider computed; it does not re-map the reads.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the file's contents · a per-base coverage TSV (pos / ref / reads_all), or the provider's summary text. |
| `kind` | `"auto"` · `"perbase"` · `"plasmidsaurus"` |  | `"auto"` |  | which report this is; `auto` sniffs it. Values: auto (Detect from the contents), perbase (Per-base coverage table), plasmidsaurus (Plasmidsaurus summary). |
| `coverage_line` | number |  | `20` | ≥ 1 | the depth a position must reach to count as well covered. The default is the provider's own published line and nothing of ours; raise it for a construct you intend to publish. |
| `step_window` | number |  | `25` | ≥ 1 | positions either side of a boundary whose MEDIAN depth is compared, when looking for a sudden change in level. A median over a window rather than two adjacent positions, so one spike is not a step and a real change in level is. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `kind` | string |  | which report was actually read |
| `perbase` | any |  | per-base coverage: positions counted, mean/min/max read depth, and how many positions reach 20x |
| `minCoverage` | number or null |  | the LOWEST depth anywhere in the read: the number that decides whether a disagreement with the reference is believable. Null for a Plasmidsaurus summary, which measures no depth |
| `positionsAbove20x` | number or null |  | positions at 20x or better, out of the total. Null for a Plasmidsaurus summary |
| `contaminationPct` | number or null | % | Plasmidsaurus' contamination estimate, as a percentage. Null when the summary states none, and for a coverage table: a 0 would read as a clean run nobody measured |
| `contaminationSource` | string or null |  | what the provider says the contaminant IS: the half of the estimate that tells you what to do about it. Null when the summary names none, and for a coverage table |
| `plasmidsaurus` | any |  | the whole parsed summary, including the raw text it came from |
| `shape` | any |  | the coverage track's SHAPE: its median, how many positions fall under the line and in how many separate runs, the longest such run with its coordinates and its floor, and the largest change in level with the position it is at |
| `longestGap` | number or null |  | positions in the longest unbroken stretch under the coverage line: the provider's first warning shape. 0 means no position falls under it; null for a Plasmidsaurus summary, which has no track |
| `largestStepFold` | number or null |  | the largest sustained rise in depth, as a multiple: the provider's second warning shape. Branch on this rather than re-deriving it from the profile. Null when no step could be measured (a track shorter than two windows, or a Plasmidsaurus summary): a 0 is not a fold |
| `depthProfile` | object or null |  | the depth track drawn: the MINIMUM and the mean depth per window, with the coverage line and the track's median as rules, so a drop-out reads as a drop-out rather than being averaged away. Null for a Plasmidsaurus summary, which measures no track |
| `depthProfile.x` | number[] |  |  |
| `depthProfile.series` | object[] |  |  |
| `depthProfile.series[].name` | string |  |  |
| `depthProfile.series[].y` | (number or null)[] |  |  |
| `depthProfile.xLabel` | string |  |  |
| `depthProfile.yLabel` | string |  |  |
| `depthProfile.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `depthProfile.title` | string |  |  |
| `depthProfile.rules` | object[] |  |  |
| `depthProfile.rules[].y` | number |  |  |
| `depthProfile.rules[].label` | string |  |  |
| `reading` | string |  | what the coverage track says, generated from the profile that was measured rather than from the request, with the provider's own sentence quoted as theirs |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_sequencing_qc",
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

### read_structure_consensus

**Read structure consensus**: _Which base pairs does a Stockholm alignment's consensus structure state, and how many aligned rows actually form each one?_

Read the consensus RNA secondary structure a Stockholm alignment states in its `#=GC SS_cons` line (WUSS, the notation Rfam and Infernal write), and measure how well the aligned rows actually support it. Reports the base pairs, what each unpaired column is (hairpin, bulge, multifurcation, external, insertion, local end), and per pair the fraction of rows whose two bases form a canonical or GU wobble pair. Use it to check whether a family's published structure is borne out by the sequences, or to pull a pair table out of an alignment for drawing. Reading only, and it REFUSES a Pfam alignment by name: `SS_cons` is two alphabets, and Pfam writes protein DSSP states in the same field, where C/H/E are pseudoknot letters in WUSS; parsing one as the other would invent base pairs for a protein.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- SS_cons is WUSS notation (Rfam, Infernal); a Pfam file is refused because the same field holds protein states there.
- Canonical and GU wobble pairs count as support.

**Does not:**
- Measures support for the stated structure; it does not predict or fold one.

**Not read from this result:** The answer is the stated pairs and how many rows form each, which the outputs carry; the MSA canvas draws them as a structure line and a support histogram and writes no reading over them.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the alignment file's contents. Stockholm is the only format that records `#=GC` annotation, so a CLUSTAL or PHYLIP file is refused by name rather than returning an empty structure. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `pairs` | number |  | base pairs the consensus states |
| `columns` | number |  | alignment width the annotation covers |
| `rows` | number |  | aligned sequences the support was measured over |
| `pairTable` | any |  | per column, its partner column or -1: the same shape `pairTable` returns, so it wires straight into an arc drawing |
| `pairList` | any |  | every pair as {i, j}, plus `knotLetter` when it came from a pseudoknot letter rather than a bracket |
| `roles` | any |  | per column, what its glyph said: pair, hairpin, bulge, multifurcation, external, insertion or missing |
| `medianSupport` | number |  | the median, over pairs that any row spans, of the fraction of those rows forming a canonical or wobble pair. The panel's own headline number: a family whose structure is real sits high here, and a low value means the rows do not do what the annotation says |
| `support` | any |  | per column, {observed, paired} or null where the column is unpaired: the denominator travels so a caller can say "no evidence" instead of drawing a zero |
| `alphabet` | string |  | which alphabet the `SS_cons` line was written in: `wuss`, `protein-dssp`, or `unknown` |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "read_structure_consensus",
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

### recompute_trace_quality

**Recompute trace quality**: _What Phred quality does each of this trace's calls earn, measured from its peaks?_

Re-score a Sanger trace's own base calls from the signal, replacing the instrument's Phred values with ones measured from the peaks. Keeps the bases; only their quality changes. Reports the read's mean quality, its lowest-scoring base and the four trace parameters that base was scored from, which are the whole input to the quality table.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- TraceTuner's quality model and the calibration table named.

**Does not:**
- Keeps the bases; only the qualities change.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace to run on: a file name (`read_F.ab1`) or its project file id. Leave unset to use the trace tab on screen. A file id is project-specific, so a template ships this unset. |
| `table` | `"3700pop5"` · `"3700pop6"` · `"3100pop6"` · `"3730pop7"` |  | `"3730pop7"` |  | the instrument/polymer calibration table to score against. The same signal scores differently under each, so a quality value is only interpretable with the table named. Defaults to ABI 3730 POP-7. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bases` | number |  | how many bases the reading called |
| `instrumentBases` | number |  | how many the FILE carries, so a gate can see a de-novo reading change the read's length |
| `meanQuality` | number |  | the mean Phred of the reading, on the calibration table it names |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "recompute_trace_quality",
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

### restore_trace_file_calls

**Restore trace file calls**: _Put the open read back on its file's own calls._

Put an open Sanger read back on the base calls its FILE carries, undoing an adopted re-call. The same carry runs in the other direction, so the trim window, the hand-corrected calls and the annotations come back with it rather than being left on indices the file does not have. Not the same as clearing the read's edits, which also discards the trim and the manual calls.

<sub>returns new records · runs locally on the engine</sub>

**No scientific claim:** Restores the calls the file carries; computes nothing.

**Arguments**

_No arguments beyond the shared `_subject` and `_files`._

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `bases` | number |  | how many bases the file's own reading carries |
| `sequence` | string |  | the read the document now carries |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "restore_trace_file_calls",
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

### scan_noncanonical_translation

**Scan noncanonical translation**: _Does a ribosome change frame, read through a stop codon, or translate a short ORF on any of these transcripts?_

Scan ribosome-profiling coverage for non-canonical translation: programmed ribosomal frameshifts (+1 and -1), stop-codon readthrough, and short upstream or downstream ORFs. Builds ORFeus's hidden Markov model from the annotation and the reads themselves, takes the most probable state path through every transcript above a coverage threshold, and reports each event with the log-odds of that path against a canonical-only model.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The coverage files are ribosome-profiling reads aligned to the GENOME (one file per strand), at or near nucleotide resolution: the model reads frame off single positions.
- The GTF carries protein-coding transcripts with exon records, and its sequence names match the FASTA's.
- Event probabilities are priors, not fitted: the defaults are ORFeus's own (a frameshift in 1e-5 codons, readthrough in 1e-4 stops).

**Does not:**
- The log-odds ranks transcripts; it is not a p-value, and no null distribution for it is computed.
- A transcript whose annotation carries no UTR records gets a mean UTR length of 1 nt, which weakens upstream and downstream ORF calls.
- Posterior decoding is computed by the engine but not reported here: the Viterbi path is what the events are read from.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `coverage_plus_wig` | string | **yes** |  |  | forward-strand ribo-seq coverage, wiggle (fixedStep or variableStep). |
| `coverage_minus_wig` | string | **yes** |  |  | reverse-strand ribo-seq coverage, wiggle. |
| `genome_fasta` | string | **yes** |  |  | the genome the reads were aligned to, as FASTA; its sequence names must match the GTF's. |
| `annotation_gtf` | string | **yes** |  |  | the annotation as GTF: protein-coding exon, five_prime_utr and three_prime_utr records carrying transcript_id, transcript_name and transcript_biotype. |
| `coverage` | number |  | `0.1` | ≥ 0 | scan only transcripts averaging more than this many reads per nucleotide. |
| `alpha` | number |  | `1e-05` | 0–0.999 | prior probability of a programmed frameshift per codon. Advanced. |
| `beta` | number |  | `0.5` | 0–0.999 | probability that a frameshift is -1 rather than +1. Advanced. |
| `gamma` | number |  | `0.0001` | 0–0.999 | prior probability of stop-codon readthrough per stop. Advanced. |
| `delta` | number |  | `0.001` | 0–0.999 | prior probability of a short upstream or downstream ORF. Advanced. |
| `zeta` | number |  | `1e-10` | 0–0.999 | prior probability of a second, non-overlapping ORF on one transcript. Advanced. |
| `bins` | number |  | `25` | ≥ 2 | coverage bins the reads are discretised into, one of them reserved for zero. Advanced. |
| `logspace` | boolean |  | `false` |  | space the coverage bins in log rather than linear space. Advanced. |
| `pool` | boolean |  | `false` |  | pool every codon of one type when counting coverage emissions, for a transcriptome with 20 ORFs or fewer. Advanced. |
| `uorf_length` | number |  | `50` | ≥ 6 | mean length of a short upstream ORF, in nucleotides. Advanced. |
| `dorf_length` | number |  | `50` | ≥ 6 | mean length of a short downstream ORF, in nucleotides. Advanced. |
| `skip_transcripts` | string |  | `""` |  | transcript NAMES whose codons must not be inferred because they are known to be frameshifted, comma-separated. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `events` | any |  | every non-canonical event found: transcript, kind (frameshift, readthrough, uORF, dORF), 0-based first and last nucleotide on the transcript, frameshift direction, readthrough stop codon, the transcript's log-odds, the chromosome, strand and 0-based genome bases it covers (genome), and the same bases on the open record (onRecord, empty when the record is not that genome) |
| `eventCount` | number |  | events found across every scanned transcript |
| `transcripts` | any |  | per scanned transcript: mean reads per nucleotide, the score of the annotated, predicted and canonical-only paths, the log-odds and how many events the predicted path holds |
| `scanned` | number |  | transcripts above the coverage threshold |
| `skipped` | number |  | transcripts below it |
| `model` | any |  | the trained model: states in each model, coverage bins, the share of ORFs with each UTR and the mean feature lengths it learned |
| `record` | object or null |  | the open genome record with every event written on: a frameshift's or read-through's bases as a misc_feature, a short upstream or downstream ORF as a CDS in its exons. Empty when the open record is not the scanned genome, or a window of it, or no event lies on it |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_noncanonical_translation",
  "arguments": {
    "coverage_plus_wig": "<string>",
    "coverage_minus_wig": "<string>",
    "genome_fasta": "<string>",
    "annotation_gtf": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### scan_read_end_periodicity

**Scan read end periodicity**: _Do these reads end at regular intervals, at which period and in which register, and do they end at a fixed distance from a motif?_

Ask where short reads end: whether their 5' or 3' ends repeat every so many nucleotides (3 for ribosomes and co-translational decay, about 10 for a DNA helix on a nucleosome), scored by chi-square for every period in a range against a null that keeps each end's surrounding bases, so a nuclease's taste for some bases is not read as a rhythm; which phase the period keeps along the sequence, which shows a frame change; the strongest waves of the Fourier spectrum; and whether ends pile up at a set distance from a motif, a cut site. Takes alignments (SAM) or per-base count tracks (wiggle).

<sub>read-only · runs locally on the engine · randomised, reproducible with its seed</sub>

**Assumes:**
- One read end marks one event: the reads were not trimmed at that end by quality or fragmented at random.
- A wiggle holds whole counts per base (read ends or P sites). A normalised track is refused, because the null deals counts out.
- The reference, when open or given, is the sequence the reads were aligned to; without it the null cannot match on sequence.

**Does not:**
- One region of up to 500,000 nt at a time, each strand on its own.
- A real period also scores at its multiples; the smallest divisor holding at least half the strongest z is reported as the period.
- The permutation p-value cannot fall below 1 / (permutations + 1).
- Regular ends show regular cutting or protection, not what did it.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string |  |  |  | the reads as SAM (samtools view -h). Give this or coverage_plus_wig. |
| `coverage_plus_wig` | string |  |  |  | whole counts per base on the forward strand as a wiggle, instead of alignments. |
| `coverage_minus_wig` | string |  |  |  | the reverse strand's counts, wiggle. |
| `reference_fasta` | string |  |  |  | the sequence the reads were aligned to, or a window of it named like 20:35278418-35285272. Defaults to the open record when its name matches. Advanced. |
| `contig` | string |  |  |  | the reference sequence to read, as the alignment names it. Defaults to the open record's, else the one with most reads. |
| `start` | number |  |  | ≥ 1 | first base of the region, 1-based. Defaults to the start of the open record or of the sequence. |
| `end` | number |  |  | ≥ 1 | last base of the region, 1-based. |
| `read_end` | `"5"` · `"3"` |  | `"5"` |  | which end of each read to count. Values: 5 (5′ end), 3 (3′ end). |
| `distinct` | boolean |  | `false` |  | count each position once however many reads end there, so copies of one molecule weigh one. |
| `min_length` | number |  |  | ≥ 1 | shortest read used, in aligned nucleotides. |
| `max_length` | number |  |  | ≥ 1 | longest read used, in aligned nucleotides. |
| `min_period` | number |  | `2` | ≥ 2 | shortest period scored, in nucleotides. |
| `max_period` | number |  | `30` | 2–500 | longest period scored. |
| `match_bases` | `"0"` · `"2"` · `"4"` · `"6"` |  | `"4"` |  | bases around the end the null keeps, half on each side of the break; 0 ignores the sequence. |
| `permutations` | number |  | `200` | 19–5000 | times the ends are dealt out again to build the null. |
| `seed` | number |  | `0` | ≥ 0 | seed of the permutations, so a run can be repeated. Advanced. |
| `register_window` | number |  | `500` | ≥ 10 | width of the windows the favoured phase is followed in, in nucleotides. Advanced. |
| `motif` | string |  | `""` |  | a motif to look for cut sites around, in IUPAC letters (needs the reference). |
| `motif_from` | number |  | `8` |  | start of the cut window, in nucleotides from the motif's first base. |
| `motif_to` | number |  | `20` |  | end of the cut window, in nucleotides from the motif's first base. |
| `motif_flank` | number |  | `30` | 1–500 | nucleotides shown on each side of the motif in the profile. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `best` | any |  | per strand: the called period, its z against the matched null, the scan-wide p, and the period with the highest z of all (a multiple of it, when they differ) |
| `periods` | any |  | per strand and period: chi-square, its p under even cutting, the matched null's mean and standard deviation, z, permutation p, ends per phase (phase 0 is the region's first base), the fullest phase and its share |
| `register` | any |  | per strand: the favoured phase of the called period in each window along the region (0-based start, exclusive end), its ends and share. A phase that changes and stays changed marks a frame shift |
| `spectrum` | any |  | per strand: the five strongest waves of the Fourier spectrum, period, amplitude and amplitude over the spectrum's mean |
| `cutSites` | any |  | the motif's sites (0-based in the region, with strand), ends at each distance from its first base on the motif's strand and the other, and the cut window's count against the matched null. Null without a motif |
| `reads` | number |  | read ends (or counts) inside the region |
| `region` | any |  | the sequence and the 1-based stretch of it that was read |
| `periodPlot` | object or null |  | z against the matched null for every period, one series per strand |
| `periodPlot.x` | number[] |  |  |
| `periodPlot.series` | object[] |  |  |
| `periodPlot.series[].name` | string |  |  |
| `periodPlot.series[].y` | (number or null)[] |  |  |
| `periodPlot.xLabel` | string |  |  |
| `periodPlot.yLabel` | string |  |  |
| `periodPlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `periodPlot.title` | string |  |  |
| `periodPlot.rules` | object[] |  |  |
| `periodPlot.rules[].y` | number |  |  |
| `periodPlot.rules[].label` | string |  |  |
| `cutPlot` | object or null |  | ends at each distance from the motif's first base, on the motif's strand and the other |
| `cutPlot.x` | number[] |  |  |
| `cutPlot.series` | object[] |  |  |
| `cutPlot.series[].name` | string |  |  |
| `cutPlot.series[].y` | (number or null)[] |  |  |
| `cutPlot.xLabel` | string |  |  |
| `cutPlot.yLabel` | string |  |  |
| `cutPlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `cutPlot.title` | string |  |  |
| `cutPlot.rules` | object[] |  |  |
| `cutPlot.rules[].y` | number |  |  |
| `cutPlot.rules[].label` | string |  |  |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_read_end_periodicity",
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

### scan_small_rna_signature

**Scan small RNA signature**: _Do these small RNAs show a 10-nt ping-pong overlap, and how are their lengths and strands distributed?_

Read a small-RNA alignment: the ping-pong overlap signature (pairs of a forward and a reverse read at each overlap, with the z-score of each overlap against the rest of the window), the overlap probability h, reads per position and polarity, the size distribution per polarity with its strand bias, and the base composition at every position of the read (the U of a primary piRNA at position 1, the A of its partner at position 10). A 10-nt overlap standing above the window is the signature of a slicer-dependent piRNA amplification loop.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads are small RNAs aligned to the reference the SAM header names: a forward read is placed at its reference start, a reverse read at its reference end.
- Query and target size classes are the user's: the defaults, 23-29 nt both ways, are ARTbio's own and suit piRNAs, not siRNAs or miRNAs.
- Each forward read pairs with at most one reverse read, and a reverse read is used once: this is the pair count the published signature is built on.

**Does not:**
- The z-score is relative to the overlap window scanned, not to a null model of shuffled reads: widening the window moves every z.
- Base composition is read over the query and target size classes together, on the reads as sequenced; it says nothing of which reads pair.
- No clustering, no per-cluster signature and no comparison between samples.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the small-RNA reads as SAM (samtools view -h of the BAM). |
| `min_query` | number |  | `23` | ≥ 1 | shortest read of the query class, in nucleotides. |
| `max_query` | number |  | `29` | ≥ 1 | longest read of the query class. |
| `min_target` | number |  | `23` | ≥ 1 | shortest read of the target class. |
| `max_target` | number |  | `29` | ≥ 1 | longest read of the target class. |
| `min_scope` | number |  | `1` | ≥ 1 | smallest overlap scanned, in nucleotides. |
| `max_scope` | number |  | `19` | ≥ 1 | largest overlap scanned. |
| `min_size` | number |  | `20` | ≥ 1 | shortest read length the size table counts. |
| `max_size` | number |  | `30` | ≥ 1 | longest read length the size table counts. |
| `nostrand` | boolean |  | `false` |  | place every read at its first covered base, ignoring strand, for the counts and sizes. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `signature` | any |  | per reference and merged: pairs at each overlap and the z-score of that overlap against the rest of the window |
| `overlapProbability` | any |  | per reference and merged: the probability h that a query read overlaps a target read by each offset, with its z-score |
| `peakOverlap` | any |  | the overlap with the highest z on the merged row, its z and its pair count |
| `sizes` | any |  | reads per length and polarity, the reference's strand bias, and each length's z against the other lengths |
| `counts` | any |  | reads per position and polarity |
| `composition` | any |  | percent A, C, G and T at each position of the reads in the query and target size classes, from the 5' end as sequenced (FastQC's per-base sequence content) |
| `fiveEnd` | any |  | those reads by their first base, with each base's share: a primary piRNA starts with U (T here) |
| `tenth` | any |  | those reads by their tenth base: ping-pong leaves A there on the partner of a U-first piRNA |
| `signaturePlot` | object or null |  | the z-score of each overlap on the merged row |
| `signaturePlot.x` | number[] |  |  |
| `signaturePlot.series` | object[] |  |  |
| `signaturePlot.series[].name` | string |  |  |
| `signaturePlot.series[].y` | (number or null)[] |  |  |
| `signaturePlot.xLabel` | string |  |  |
| `signaturePlot.yLabel` | string |  |  |
| `signaturePlot.mark` | `"line"` · `"bar"` · `"point"` |  |  |
| `signaturePlot.title` | string |  |  |
| `signaturePlot.rules` | object[] |  |  |
| `signaturePlot.rules[].y` | number |  |  |
| `signaturePlot.rules[].label` | string |  |  |
| `reads` | number |  | alignments read |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "scan_small_rna_signature",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### summarise_read_methylation

**Summarise read methylation**: _Is each molecule over this region methylated as a whole, unmethylated as a whole, or partly, and do the reads fall into separate populations?_

CpG methylation of each read in bisulfite or EM-seq alignments, as MethylDackel perRead reports it: per read, its methylated and unmethylated CpG calls and its level, with the distribution of levels across reads (how many reads are fully methylated, fully unmethylated or mixed). Molecules that split into a methylated and an unmethylated population mark an imprinted or allele-specifically methylated region, or a mixture of cell types.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The reads were aligned by a bisulfite-aware aligner to this reference, and RNAME names the same contig.

**Does not:**
- CpG only, as perRead counts.
- A read belongs to the window its start falls in; there is no pileup, so overlapping mates are each listed and no M-bias bound, duplicate, NH, singleton or discordant filter applies.
- A read with one or two CpG calls can only read 0, 50 or 100 %, so short reads over CpG-poor sequence inflate both extremes; raise min_calls to count the molecules with more evidence.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `alignment_sam` | string | **yes** |  |  | the bisulfite alignments as SAM (samtools view -h of the region), coordinate-sorted. |
| `reference_fasta` | string |  |  |  | FASTA of the reference the reads were aligned to, or of a window of it whose header names the window (>chr11:2695001-2705000). Without it the open record is the reference. |
| `contig` | string |  |  |  | the reference's contig name as the SAM's RNAME spells it. Read from the reference's header when it names a window. Advanced. |
| `origin` | number |  |  | ≥ 1 | coordinate of the reference's first base on its contig. Read from a chr:start-end header when the reference carries one. Advanced. |
| `min_calls` | number |  | `1` | ≥ 1 | reads with fewer CpG calls are listed but left out of the distribution. |
| `min_mapq` | number |  | `10` | 0–255 | minimum MAPQ of a read. |
| `min_phred` | number |  | `5` | 1–93 | minimum Phred quality of a base. |
| `ignore_flags` | number |  | `0` | ≥ 0 | drop reads carrying any of these SAM flag bits (perRead ignores none by default). Advanced. |
| `require_flags` | number |  | `0` | ≥ 0 | keep only reads carrying all of these SAM flag bits. Advanced. |
| `regions_bed` | string |  |  |  | restrict to these regions: BED text, contig names as the SAM's RNAME spells them (MethylDackel -l); empty uses the whole window. Advanced. |
| `keep_strand` | boolean |  | `false` |  | with a BED, honour its strand column: a + region keeps only top-strand reads, a - region only bottom-strand ones (--keepStrand). Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `reads` | any |  | one row per read that passed the filters: name, 0-based start, methylated and unmethylated CpG calls, percent methylated |
| `histogram` | any |  | reads per 10-point bin of per-read CpG methylation, over reads with at least min_calls calls |
| `populations` | any |  | counted reads that are fully methylated, fully unmethylated and mixed, with the mean and median per-read level |
| `txt` | string or null |  | MethylDackel's perRead output: name, contig, start, percent, calls |
| `explanation` | any |  | the derivation chain: conclusion, interpretation and machinery, generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "summarise_read_methylation",
  "arguments": {
    "alignment_sam": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### trace_raw_signal

**Trace raw signal**: _What did the instrument record before processing: scans, baselines and peak values per channel?_

The UNPROCESSED signal of a Sanger trace: how many scans the instrument recorded, where each channel's baseline sits, the peak raw value, and how many scans analysis discarded off the front as dye front. This separates an instrument problem from an analysis problem: a read whose analyzed trace looks wrong while its raw channels are clean was mis-analyzed, not mis-run, and a baseline spread far above the others names the channel responsible. ABIF only: SCF and ZTR store no raw channels, and this refuses rather than substituting the processed ones.

<sub>read-only · runs locally on the engine · long-running</sub>

**Does not:**
- Only files that carry raw channels.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace file to read: its name (`read_F.ab1`) or its project file id. A file id is project-specific, so a template ships this unset. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `rawScans` | number |  | scans the instrument recorded, on its own time base |
| `droppedFromFront` | number |  | scans analysis discarded off the front (dye front and primer peak). Gate on it: an unusually long discard is a run that took a long time to resolve |
| `peakRawValue` | number |  | the largest raw sample across all four channels |
| `baselineSpread` | number |  | highest channel baseline minus lowest. A large spread is one dye channel sitting high, which analysis removes and a raw view shows |
| `baseline` | any |  | per-channel median raw sample (A/C/G/T): the offset analysis subtracts |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "trace_raw_signal",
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

### trim_reads

**Trim reads**: _What do these FASTQ reads look like after the adapters and low-quality ends are trimmed, and how much was removed?_

Trim sequencing adapters and low-quality ends off FASTQ reads before mapping, and report what was removed. This is cutadapt's algorithm: quality trimming is BWA's running-sum rule (not a threshold - a single bad base in a good tail is absorbed, a real decline is not), and the adapter is found by semiglobal alignment allowing errors, so a PARTIAL adapter at the very end of a read is caught where a substring search would miss it. Quality trimming runs FIRST and adapter removal second, which is cutadapt's own order and changes the result when a low-quality tail is also the start of an adapter. THE REPORT ATTRIBUTES EVERY REMOVED BASE TO THE STEP THAT REMOVED IT, because losing 30% of your bases to quality means a bad sequencing run and losing it to adapter means a short insert - different problems that one total cannot distinguish. It does not map anything and does not filter reads: a read trimmed to nothing is returned empty and counted, never silently dropped.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Quality scores are Phred at the stated offset.
- The adapter given is the one ligated.

**Does not:**
- Trims; it does not filter contaminants or correct bases.

**Validated:** against the reference implementation by 3 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `reads` | string | **yes** |  |  | the reads to trim, as FASTQ - quality lines are required, because both halves of this need them. |
| `adapter` | string |  |  |  | the adapter sequence to remove. Unset means quality trimming only. Illumina TruSeq is AGATCGGAAGAGCACACGTCTGAACTCCAGTCAC and Nextera is CTGTCTCTTATACACATCT. |
| `adapter_kind` | `"three_prime"` · `"five_prime"` |  | `"three_prime"` |  | which end the adapter sits at. A read running off the end of its insert hits the 3' adapter, which is why that is the default. |
| `quality_cutoff_back` | number |  | `0` | 0–93 | quality cutoff for the 3' end, where quality decays with cycle number. 0 is off; 20 is the usual choice. NOT a threshold on individual bases - see the description. |
| `quality_cutoff_front` | number |  | `0` | 0–93 | quality cutoff for the 5' end, which fails for different reasons than the 3' end and so takes its own number. 0 is off, and off is the usual answer. Advanced. |
| `nextseq_trim` | number |  | `0` | 0–93 | the two-colour 3' cutoff (cutadapt --nextseq-trim), for NextSeq and NovaSeq reads. On those instruments a dark cycle reads as a G with HIGH quality, so a run-off poly-G tail survives ordinary quality trimming; under this a G scores as cutoff - 1 and the tail goes. 0 is off, and it is wrong to use on a four-colour instrument (HiSeq, MiSeq), where a real high-quality G would be trimmed. Runs before the cutoffs above, and both may run. Advanced. |
| `max_error_rate` | number |  | `0.1` | 0–0.5 | errors allowed in the adapter match, as a fraction of the overlap. cutadapt's own default. Advanced. |
| `min_overlap` | number |  | `3` | 1–30 | an adapter overlap shorter than this is ignored. Low values trim real bases by chance - at 1, a read ending in the adapter's first base is 'trimmed'. Advanced. |
| `min_length` | number |  | `0` | 0–1000 | reads shorter than this after trimming are COUNTED as too short, not removed - this tool does not filter. 0 reports none. Advanced. |
| `phred_offset` | number |  | `33` | 33–64 | quality encoding: 33 for every modern FASTQ, 64 only for pre-1.8 Illumina. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `trimmedFastq` | string |  | the trimmed reads as FASTQ, ready for `map_reads` |
| `report` | any |  | what was removed and by which step: bases before and after, the two attributed counts, reads with an adapter, reads emptied and reads left too short |
| `readsWithAdapter` | number |  | how many reads carried the adapter - the number that says whether your insert size is shorter than your read length |
| `basesRemovedByAdapter` | number |  | bases removed by adapter trimming alone |
| `basesRemovedByQuality` | number |  | bases removed by quality trimming alone |
| `readsEmptied` | number |  | reads trimmed to nothing at all - a different alarm from 'too short', because it usually means the read was all adapter |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "trim_reads",
  "arguments": {
    "reads": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### trim_trace

**Trim trace**: _Where should this read's low-quality ends be cut, by the method named?_

Trim a Sanger read's low-quality ends, by either of the two methods that answer different questions: the instrument's own Mott record as written into the file, or a sliding mean-Phred window computed here. Returns the kept interval as 1-based inclusive bounds, and the mean quality of what it KEPT beside the mean of what it DISCARDED: the pair that says whether the trim was worth making, because a trim whose discarded ends score no worse than the bases it left has shortened the read for nothing.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- Mott's algorithm as the instrument recorded it, or a quality window at the threshold given.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string |  |  |  | which trace file to read: its name (`read_F.ab1`) or its project file id. A file id is project-specific, so a template ships this unset. |
| `method` | `"auto"` · `"mott"` · `"window"` |  | `"auto"` |  | auto = the file's own Mott record when it has one and the sliding window when it does not; mott = the instrument's record, which SCF and ZTR never carry; window = always compute it here. |
| `win_size` | number |  | `10` | ≥ 1 | bases in the sliding window, when the window method runs. |
| `min_q` | number |  | `20` | ≥ 0 | the mean Phred the window has to hold for a bound to stop walking inward. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `firstBaseKept` | number |  | 1-based inclusive, matching every trim readout in the editor |
| `lastBaseKept` | number |  | 1-based inclusive |
| `keptBases` | number |  | how many bases survived. Wire it into a gate: a read trimmed to nothing is not a read |
| `sequence` | string |  | the trimmed read, ready to align or verify |
| `methodUsed` | string |  | which one actually ran. `auto` and `mott` both answer `window` when the file carries no Mott record, and a pipeline that assumed otherwise trimmed on a threshold nobody chose |
| `meanQualityKept` | number |  | mean Phred over the kept interval |
| `meanQualityDiscarded` | number |  | mean Phred over what was cut. Read it AGAINST the kept figure: if it is not lower, the trim removed nothing bad |
| `reading` | string |  | the same sentence the editor shows for this run, generated from it |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "trim_trace",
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

### verify_construct

**Verify construct**: _Where does the sequencing result differ from the designed construct, and what does each difference land in?_

Compare a sequencing RESULT against the construct you designed and say what differs, where, and what it lands in. Aligns the two, reports every substitution, indel and uncalled position, then maps each onto the design's features and ranks them by Ensembl's published consequence severity, so a pipeline can gate on 'nothing worse than synonymous' rather than on a bare difference count.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The result aligns to the design under the scoring given.

**Does not:**
- Positions the result does not cover are reported as uncovered, never as matching.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `design` | string | **yes** |  |  | the construct you INTENDED · wire an upstream record or name a library document. Its features come with it, and they are what turns a difference into a consequence. |
| `result` | string | **yes** |  |  | what actually came back from sequencing: wire a record or name a document. |
| `word_size` | number |  | `16` | 8–64 | alignment limit `wordSize`, as the Verify panel's own slider sets it. Advanced. |
| `band_margin` | number |  | `32` | 0–4096 | alignment limit `bandMargin`, as the Verify panel's own slider sets it. Advanced. |
| `min_result_fraction` | number |  | `0.2` | 0–1 | alignment limit `minResultFraction`, as the Verify panel's own slider sets it. Advanced. |
| `min_coverage` | number |  | `0.35` | 0–1 | alignment limit `minCoverage`, as the Verify panel's own slider sets it. Advanced. |
| `confident_coverage` | number |  | `0.8` | 0–1 | alignment limit `confidentCoverage`, as the Verify panel's own slider sets it. Advanced. |
| `match` | number |  | `1` | 1–10 | alignment limit `match`, as the Verify panel's own slider sets it. Advanced. |
| `mismatch` | number |  | `-1` | -10–-1 | alignment limit `mismatch`, as the Verify panel's own slider sets it. Advanced. |
| `gap_open` | number |  | `1` | 0–20 | alignment limit `gapOpen`, as the Verify panel's own slider sets it. Advanced. |
| `gap_extend` | number |  | `1` | 0–20 | alignment limit `gapExtend`, as the Verify panel's own slider sets it. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `identity` | number | % | positions where design and result agree, over the aligned length, as a PERCENTAGE: 100 for an exact match, not 1 |
| `differenceCount` | number |  | substitutions, insertions and deletions found: NOT counting positions the sequencer could not call |
| `uncalledPositions` | number |  | positions the result could not call. Counted apart from differences on purpose: an uncalled base is not a mutation, and folding the two together reports a clean read as a damaged one |
| `worstConsequence` | string |  | the most severe consequence term any affected feature carries, by Ensembl's published ranking: the one value a gate should read |
| `affectedFeatures` | any |  | features with a real difference, missing bases or uncalled positions: worst first |
| `differences` | any |  | every difference with its 1-based position on the design and a one-line description |
| `largeEvents` | any |  | structural events: a dropped cassette or a duplicated span reads as one event here rather than as hundreds of substitutions |
| `report` | any |  | the whole verification, including the alignment frame and band |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "verify_construct",
  "arguments": {
    "design": "<string>",
    "result": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### verify_read

**Verify read**: _Does a sequencing read verify the reference, and which differences does it show?_

Grade a sequencing read against a reference (✓ verified / ⚠ near / ~ partial / ✗ divergent) from an alignment.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The alignment given is the read against its intended reference.

**Does not:**
- The verdict's identity and coverage thresholds are SpliceCraft's defaults unless changed; it grades the alignment, not the trace.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `aligned_read` | string | **yes** |  |  | gapped read (query) row. |
| `aligned_ref` | string | **yes** |  |  | gapped reference (target) row. |
| `target_name` | string |  | `"reference"` |  | what to call the reference in the report row. |
| `read_name` | string |  | `"read"` |  | what to call the read in the report row. |
| `target_len` | number | **yes** |  | ≥ 1 | reference length in bp. In bp. |
| `verified_ungapped_pct` | number |  | `99.5` | 0–100 | ungapped identity required to grade a read verified: NOT the gap-inclusive `identity` output. In %. |
| `verified_coverage_pct` | number |  | `99` | 0–100 | reference coverage required to grade a read verified. In %. |
| `verified_max_gaps` | number |  | `0` | ≥ 0 | gaps tolerated in a verified alignment. |
| `near_ungapped_pct` | number |  | `95` | 0–100 | ungapped identity required to grade a read near: NOT the gap-inclusive `identity` output. In %. |
| `near_coverage_pct` | number |  | `80` | 0–100 | reference coverage required to grade a read near. In %. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `status` | string |  | the grade: verified / near / partial / divergent |
| `identity` | number | % | gap-inclusive identity % (BLAST convention) |
| `mismatches` | number |  | mismatch count |
| `report` | any |  | the row that goes in the record: target, read, grade, ungapped identity, coverage, mismatches and indel events |
| `coveragePct` | number | % | how much of the reference the read actually covers: a perfect identity over 20% of the target is not a verified clone |
| `indelEvents` | number |  | insertion/deletion EVENTS, not bases: one 12 bp deletion is one event |
| `result` | any |  | the full alignment result (matches, mismatches, gaps, identities) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "verify_read",
  "arguments": {
    "aligned_read": "<string>",
    "aligned_ref": "<string>",
    "target_len": "<number>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---
