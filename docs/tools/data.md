# 🗄️ Public databases & records

_Search and fetch from NCBI, EMBL-EBI, UCSC, UniProt and more, then hand the record to any tool._

28 tools. Generated from the live server by `scripts/catalogue.py`; do not edit by hand. How to call any of them: [protocol](../protocol.md). All sections: [index](README.md).

## Contents

| Tool | What it answers |
|---|---|
| [`apply_feature_file`](#apply_feature_file) | Which features from this GTF land on the record, and which do not fit? |
| [`cancel_research_run`](#cancel_research_run) | Which pending hypotheses of a research run should never run? |
| [`confirm_literature_hit`](#confirm_literature_hit) | Has a paper someone read already reported this supported hypothesis? |
| [`extract_paper_facts`](#extract_paper_facts) | Which entities, accessions and reported values does this paper carry, verbatim? |
| [`fetch_article`](#fetch_article) | Give me this paper's open-access full text. |
| [`fetch_clinvar_vcf`](#fetch_clinvar_vcf) | Which ClinVar records does this release VCF hold in this region? |
| [`fetch_record`](#fetch_record) | Give me this accession's record from the archive named. |
| [`fetch_typing_scheme`](#fetch_typing_scheme) | What are this scheme’s loci and alleles today, and under what terms? |
| [`find_accessions`](#find_accessions) | Which archive records does this text name? |
| [`find_single_cell_data`](#find_single_cell_data) | Which published single-cell files are there for this tissue, disease or study? |
| [`history_protocol`](#history_protocol) | What numbered bench protocol does a construct's build history describe? |
| [`list_databases`](#list_databases) | Which authoritative databases are available, and what does each cover? |
| [`list_research_runs`](#list_research_runs) | Which research runs are there, and what state is each in? |
| [`list_samples`](#list_samples) | Which bundled sample files can a project start from? |
| [`list_typing_schemes`](#list_typing_schemes) | Which typing schemes exist for this organism, and how large is each? |
| [`lookup_clinical`](#lookup_clinical) | What does the authority named return for this clinical or translational question? |
| [`lookup_gene`](#lookup_gene) | What does the authority named return for this gene or genomic region? |
| [`lookup_omics`](#lookup_omics) | What does the authority named return for this omics or regulation record? |
| [`lookup_ontology`](#lookup_ontology) | What does the authority named return for this ontology term, pathway or cell type? |
| [`notebook_cross_refs`](#notebook_cross_refs) | Which plasmids, actions and gels does a notebook entry refer to? |
| [`query_database`](#query_database) | What does this authoritative database return for this query? |
| [`research_run_status`](#research_run_status) | What state is a research run in, and what would resuming it do? |
| [`resume_research_run`](#resume_research_run) | What verdicts does a research run reach once its failed, deferred and never-attempted hypotheses have run? |
| [`search_fold_databases`](#search_fold_databases) | Which known structures share the fold of this chain? |
| [`search_literature`](#search_literature) | What does the authority named return for this literature search? |
| [`search_literature_works`](#search_literature_works) | Which distinct papers do these literature providers return for this query? |
| [`search_records`](#search_records) | Which archive records match this text? |
| [`search_spectra`](#search_spectra) | Which peptide of this protein database does each spectrum of the run match best, and how many matches can be trusted? |

---

### apply_feature_file

**Apply feature file**: _Which features from this GTF land on the open record, and which do not fit?_

Put the features from a GTF in this project onto the open record. A GTF lists features and their positions and carries no sequence, so this is how one reaches a molecule. It REFUSES unless something says the two are in the same coordinate space: if the file names a genome build and the record names the same one it proceeds; if they name different ones it refuses outright; if either is silent it refuses until you pass coordinates_only, which states that you are applying the intervals as positions in this record's own numbering with no genome correspondence checked. Reports what would not fit rather than trimming it.

<sub>returns new records · runs locally on the engine · long-running</sub>

**Assumes:**
- The GTF and the record share a coordinate space: the same genome build, or coordinates_only stated.

**Does not:**
- Refuses on a build mismatch; intervals that fall off the record are reported, not trimmed.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `file` | string |  |  |  | the annotation file in this project, by name. Unset with exactly one present uses it; with several, this refuses and names them rather than picking. |
| `sequence` | string |  |  |  | the seqid within the file whose features to apply (a GTF names one per row). Unset with exactly one present uses it; with several, this refuses and names them: applying the wrong chromosome's intervals is the mistake this parameter exists to prevent. |
| `coordinates_only` | boolean |  | `false` |  | state that you are applying the intervals as COORDINATES (positions in this record’s own numbering) with no genome correspondence checked. Applying coordinates on that basis is a claim about your own data, and the run records it as the basis it used. Required whenever either side is silent about its assembly; it cannot rescue two assemblies that disagree. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the open record with the applied features added |
| `added` | number |  | how many features were written: branch on this rather than counting |
| `basis` | string |  | what earned the apply: 'matched' when both assemblies agreed, 'coordinate-space-only' when you stated it. A run's provenance, not a status |
| `outOfRange` | any |  | the features whose spans run past the end of the record, each with the end it really has. Reported, never trimmed: a span cut to fit is a different feature |
| `duplicate` | number |  | how many were already on the record at the same span, strand and type, so they were not written twice |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "apply_feature_file",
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

### cancel_research_run

**Cancel research run**: _Which pending hypotheses of a research run should never run?_

Withdraw a research run's pending hypotheses (all of them, or the ones named) so no resume runs them, and return the sealed run file. Nothing is deleted: a canceled hypothesis stays registered and still counts in e-BH with e 1, because it was registered before any result and dropping it would raise the others' chance of support after the fact. Answered and settled hypotheses cannot be canceled. To stop a run that is advancing in budgeted slices, stop calling resume_research_run; cancel when the pending hypotheses should never run.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Canceled hypotheses stay in e-BH's count with e 1.

**No scientific claim:** Bookkeeping on a run file; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `run` | object | **yes** |  |  | the run file to cancel pending hypotheses in. |
| `hypotheses` | string[] |  |  |  | the pending hypotheses to cancel, by id; unset cancels every pending one. |
| `reason` | string |  |  |  | why, recorded on each canceled attempt. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `cancelled` | any |  | the hypotheses this call canceled |
| `run` | any |  | the whole program as a sealed jane.research-run file: the ledger, every corpus input pinned by SHA-256, the last attempt at each hypothesis. Pass it back to continue |
| `status` | any |  | the canceled run's status: counts, pending (now none of the canceled), settled and canceled hypotheses |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "cancel_research_run",
  "arguments": {
    "run": {},
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### confirm_literature_hit

**Confirm literature hit**: _Has a paper someone read already reported this supported hypothesis?_

Record that a person read one paper a literature check returned for a supported hypothesis and that it reports the finding: the hypothesis becomes known in the run's ledger, citing that paper, and the run file is sealed again. Only a paper the recorded check returned can be confirmed, so the citation always traces to the query that found it.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The caller read the paper and judged that it reports the hypothesis; the engine does not read papers.

**Does not:**
- Confirms only one of the papers the run's own literature check returned (run_discovery_programme with check_literature).

**No scientific claim:** Records a reader's judgement in a run file; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `run` | object | **yes** |  |  | the run file whose literature check returned the paper. |
| `hypothesis` | string | **yes** |  |  | the supported hypothesis the paper reports, by id. |
| `paper` | string | **yes** |  |  | the paper, by its PMID or DOI as the check returned it. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `known` | any |  | the hypothesis's literature record: status known, the citation, and the query and results that found it |
| `run` | any |  | the whole program as a sealed jane.research-run file: the ledger, every corpus input pinned by SHA-256, the last attempt at each hypothesis. Pass it back to continue |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "confirm_literature_hit",
  "arguments": {
    "run": {},
    "hypothesis": "<string>",
    "paper": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### extract_paper_facts

**Extract paper facts**: _Which entities, accessions and reported values does this paper carry, verbatim?_

The facts a paper carries, each checked by something besides confidence: the entities Europe PMC's text mining tagged, kept only when the span occurs character for character in the served article (the rest dropped and counted); the sequence accessions it names, resolved at their archives; and values you quote, kept only when the quote is the article's own characters and holds the value. It never states what the paper claims.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- Europe PMC's text mining chose the record each mention is tagged with; the round trip grades the span, not that choice.

**Does not:**
- Needs the network.
- Only Europe PMC's open-access subset has full text, and only articles Europe PMC has mined carry entities.
- Tables and reference lists are not part of the served text, so a mention found only there is dropped.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `id` | string | **yes** |  |  | the PMCID (PMC13627669) or PMID (39012345) of the paper. |
| `quotes` | string[] |  | `[]` |  | reported values to check, each `value \| quote` (or a bare quote): the quote exactly as the paper prints it, the value as it appears inside it, e.g. `30 °C \| grown at 30 °C`. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string |  | how many text-mined mentions round-tripped and how many were dropped, the entities by type, the accessions resolved, and how many quoted values held |
| `entities` | any |  | every entity kept: its type, the record the miner tagged (URI and name), the forms the article writes it in, its mention count and sections |
| `dropped_mentions` | any |  | mentions whose span does not occur in the served article, each with its reason |
| `accessions` | any |  | each accession the article names that its archive holds, with the record it names |
| `unresolved_accessions` | any |  | spans with an accession's shape that no archive holds |
| `values` | any |  | the quoted values kept (with their section) and the ones dropped, each with its reason |
| `pmcid` | string |  | the PMCID Europe PMC served it under |
| `endpoints` | any |  | the URLs actually called, with the date they were read |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "extract_paper_facts",
  "arguments": {
    "id": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fetch_article

**Fetch article**: _Give me this paper's open-access full text._

Fetch a paper's whole open-access text from Europe PMC by PMCID or PMID: title, authors, journal, license, abstract, every section and every figure caption, as Markdown. This is how a pipeline reads a paper rather than its abstract; pass the Markdown to find_accessions for the records it names. Only Europe PMC's open-access subset is served, and an article outside it is refused with Europe PMC's own reason.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.
- Only Europe PMC's open-access subset has full text; figures are their captions and tables are left out.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `id` | string | **yes** |  |  | the PMCID (PMC13627669) or PMID (39012345) of the paper. |
| `sections` | string |  |  |  | comma-separated sections to read instead of the whole article: an IMRaD class (methods, results, introduction, discussion, conclusion) or words from a section title. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `markdown` | string |  | the article as Markdown, figure references linked to their captions: the whole of it, or only the sections asked for |
| `sections` | any |  | every top-level section's title, IMRaD class and length in characters, so the next call can ask for one |
| `unmatched` | any |  | section requests that matched no section of this article, never widened to the whole text |
| `pmcid` | string |  | the PMCID Europe PMC served it under |
| `title` | string |  | the article's title |
| `license` | any |  | the article's own license statement, as the publisher wrote it |
| `endpoints` | any |  | the URLs actually called |
| `retrievedAt` | string |  | when it was fetched |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fetch_article",
  "arguments": {
    "id": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fetch_clinvar_vcf

**Fetch ClinVar VCF**: _Which ClinVar records does this release VCF hold in this region?_

Read one region of ClinVar's monthly release VCF, as the VCF ClinVar publishes: its header, then every record overlapping the region, through the release's tabix index so only those blocks are fetched. The ID column is the ClinVar Variation ID and INFO carries ClinVar's own CLNSIG, CLNREVSTAT and CLNDN. Use it to put ClinVar's calls for a locus beside your own.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.
- Human only: ClinVar publishes one VCF per assembly, GRCh37 and GRCh38.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `assembly` | `"GRCh38"` · `"GRCh37"` |  | `"GRCh38"` |  | which release VCF to read. |
| `chrom` | string | **yes** |  |  | the chromosome, with or without its chr prefix. |
| `start` | number | **yes** |  | ≥ 1 | first base of the region (1-based). |
| `end` | number | **yes** |  | ≥ 1 | last base of the region (1-based, inclusive). |
| `max_records` | number |  | `1000` | ≥ 1 | cap on records returned; the result says when the region held more. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string |  | which release was read, and how many records the region held |
| `vcf` | string |  | ClinVar's header and the region's records, as the file holds them |
| `records` | number |  | how many records the region returned |
| `truncated` | boolean |  | whether the region held more records than max_records |
| `fileDate` | string |  | the release's own ##fileDate, which names the release read |
| `endpoints` | any |  | the VCF and index URLs actually read |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fetch_clinvar_vcf",
  "arguments": {
    "chrom": "<string>",
    "start": "<number>",
    "end": "<number>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fetch_record

**Fetch record**: _Give me this accession's record from the archive named._

Fetch a sequence by accession from an authoritative archive (NCBI Nucleotide or Protein, ENA, UniProtKB, the iGEM Registry, Addgene, or the EBI Dbfetch gateway), or by gene name and species the transcript NCBI chose for that gene (source refseq-gene), and hand it downstream as a real record with its annotations. This is how a pipeline starts from a published sequence rather than from whatever happens to be open.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `accession` | string | **yes** |  |  | the accession to fetch, e.g. NC_005816, U49845, P38398, BBa_R0040. An NCBI accession may carry a window: `NC_005816 REGION: 5000..7000`. For refseq-gene, the gene and its species: `STAT1 Homo sapiens`. |
| `source` | `"ncbi"` · `"refseq-gene"` · `"ncbi-protein"` · `"ena"` · `"uniprot"` · `"igem"` · `"addgene"` · `"dbfetch"` |  | `"ncbi"` |  | which archive holds it. Values: ncbi (NCBI Nucleotide), refseq-gene (Gene transcript (RefSeq Select)), uniprot (UniProtKB), igem (iGEM Registry), dbfetch (EBI Dbfetch). |
| `db` | string |  |  |  | Dbfetch only: which of its databases. Only when source is dbfetch. |
| `format` | string |  |  |  | Dbfetch only: which of that database's formats. Only when source is dbfetch. |
| `record_index` | number |  | `0` | ≥ 0 | which record to emit when the fetched file holds several (0-based). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the fetched sequence, ready for a downstream node's $subject |
| `name` | string |  | the record name the archive gave it |
| `length` | number |  | its length in bases (or residues, for a protein) |
| `circular` | boolean |  | whether the archive says it is circular |
| `featureCount` | number |  | how many annotations came with it |
| `provenance` | any |  | the archive, the accession, the URL and when it was fetched: what makes the result re-fetchable |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fetch_record",
  "arguments": {
    "accession": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### fetch_typing_scheme

**Fetch typing scheme**: _What are this scheme’s loci and alleles today, and under what terms?_

Fetch a cgMLST or other gene-by-gene scheme from the host that curates it (PubMLST or Chewie-NS), as the FASTA call_cgmlst_alleles takes, with its version, retrieval date, citation and terms. A cgMLST scheme can run to gigabytes, so give the strains in `cds` as well: the loci are read one at a time and only the alleles those strains carry are kept, which gives the same exact DNA calls as the whole scheme. The strains are not sent anywhere. Validated against chewBBACA 3.5.4.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- An exact DNA call can only name an allele that occurs in the strain, so the alleles that occur in none can be dropped.

**Does not:**
- A scheme cut to its strains answers the exact DNA search only. The deeper searches need the whole scheme, which is what is fetched when no strain is given.
- PubMLST answers an anonymous request with data submitted to the end of 2024; a newer allele reads as not found.
- One request per locus: a scheme of a thousand loci takes minutes. `first_locus` and `locus_count` split it.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `host` | `"pubmlst"` · `"chewie_ns"` |  | `"pubmlst"` |  | who curates the scheme: PubMLST (Oxford, many bacteria), or Chewie-NS (chewBBACA schemas). |
| `organism` | string | **yes** |  |  | the organism, by name or by the host’s id for it. |
| `scheme` | string | **yes** |  |  | the host’s id for the scheme, as list_typing_schemes gives it. |
| `cds` | string |  |  |  | the strains to type, as a FASTA of coding sequences or contigs. Only alleles found in them are kept. Empty fetches every allele. |
| `max_mb` | number |  | `25` | ≥ 1 | stop when the alleles kept pass this size. Advanced. |
| `first_locus` | number |  | `1` | ≥ 1 | start at this locus of the scheme, counting from 1. Advanced. |
| `locus_count` | number |  | `0` | ≥ 0 | how many loci to fetch from there; 0 is all of them. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `scheme` | string or null |  | the scheme as a FASTA of `<locus>_<alleleId>` records, for call_cgmlst_alleles |
| `settings` | any |  | the score ratio, genetic code, shortest gene and size threshold the scheme was built with, where the host records them |
| `provenance` | any |  | host, organism, scheme, version date, retrieval date, citation and terms |
| `summary` | any |  | loci fetched and in the scheme, loci whose known allele occurs in the strains, alleles read and kept, whether it was cut |
| `reading` | string or null |  | one line: the scheme, its loci and the alleles kept |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "fetch_typing_scheme",
  "arguments": {
    "organism": "<string>",
    "scheme": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### find_accessions

**Find accessions**: _Which archive records does this text name?_

Find the sequence accessions a text names (a paper's methods, a notebook, a report) and resolve each against its archive: identifiers.org's own pattern for every namespace a fetch target serves, scanned over the text, then one batched search per archive. A span is listed only when the archive returns a record with that accession, so a catalog number with an accession's shape is reported as unresolved rather than as a hit. Hand `accessions` to fetch_record.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- identifiers.org's registry pattern, made fit for running text, is what an accession of that namespace looks like.

**Does not:**
- Needs the network: the patterns come from identifiers.org and every candidate is resolved at its archive.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `text` | string | **yes** |  |  | the text to scan, e.g. the markdown fetch_article returns. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string |  | how many accessions resolved, at which archives, and how many spans did not |
| `accessions` | any |  | every resolved accession as the text writes it, in text order |
| `found` | any |  | each resolved accession with the record it names (archive, title, organism, length) and how often the text mentions it |
| `unresolved` | any |  | spans a pattern admitted that no archive holds |
| `namespaces` | any |  | the identifiers.org namespaces read, by prefix and registry name |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_accessions",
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

### find_single_cell_data

**Find single cell data**: _Which published single-cell files are there for this tissue, disease or study?_

Find published single-cell data to analyze, without downloading it. Words search CZ CELLxGENE’s curated datasets (tissue, disease, cell source, assay, title, author). A GEO accession (GSE100866, or a sample GSM2230757) lists the files the study deposited, the samples inside a bundle one by one. Every row carries the `accession` and `source` to pass as a file reference to analyze_single_cells and describe_single_cell_file.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.
- CELLxGENE is searched by its own labels and titles, word by word; GEO is read by accession only.
- A GEO study may hold files that are not count matrices: the names are the depositor’s.

**No scientific claim:** Relays the archives' own listings; it computes no number of its own, so GEO and CELLxGENE are the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `query` | string | **yes** |  |  | words every dataset must carry (“lung fibrosis”, “pancreas mouse”), or one GEO accession. |
| `organism` | string |  | `""` |  | only this species, by scientific name: Homo sapiens, Mus musculus. |
| `max_cells` | number |  |  | ≥ 1 | only datasets of at most this many cells. Unset takes any size. |
| `max_megabytes` | number |  |  | ≥ 1 | only files of at most this size. Over HTTP and MCP the largest file depends on the server’s memory (about 40 MB on a 2 GB host), and a larger one is refused with that limit; the app opens larger ones. |
| `limit` | number |  | `20` | 1–200 | how many rows to list, smallest dataset first. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `files` | any |  | one row per file: accession, source, name, size and address, and for CELLxGENE the cells, species, tissue, disease, assay and citation |
| `found` | number |  | how many files matched, listed or not |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "find_single_cell_data",
  "arguments": {
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### history_protocol

**History protocol**: _What numbered bench protocol does a construct's build history describe?_

Render a construct's build history into a numbered bench-recipe protocol.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The history's steps are the ones the build actually took.

**Does not:**
- Renders the history; it adds no reaction conditions the history lacks.
- The SpliceCraft vectors it is graded against have no generator in the tree, so they cannot be regenerated.

**Not read from this result:** An export: the recorded steps written out as a bench protocol, with nothing inferred.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `root` | object | **yes** |  |  | a history-node tree. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `protocol` | string |  | numbered bench-recipe protocol text |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "history_protocol",
  "arguments": {
    "root": {},
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### list_databases

**List databases**: _Which authoritative databases are available, and what does each cover?_

The authoritative databases available, with what each one covers, whether it is reachable from the browser, and any license or coverage caveat. Call this before searching if unsure which source answers a question.

<sub>read-only · runs locally on the engine · long-running</sub>

**No scientific claim:** Lists the connectors; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `domain` | `"genomics"` · `"proteins"` · `"chemistry"` · `"clinical"` · `"omics"` · `"cells"` · `"ontology"` · `"literature"` · `"funding"` |  |  |  | restrict to one subject area (all areas when unset). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `sources` | any |  | every authority in the requested domain: its id, what it covers, its measured browser transport verdict, and any license or coverage caveat |
| `count` | number |  | how many authorities the filter left |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_databases",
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

### list_research_runs

**List research runs**: _Which research runs are there, and what state is each in?_

List research runs without running anything: the runs this project holds (in the app), or the run files given (`runs`, which is how an HTTP or MCP caller lists the files it kept). For each run: whether its seal holds, its id, how many hypotheses it registered and how many are supported, not supported or without evidence, how many a resume would run, how many inputs it pins, and what resuming would do. A file whose seal fails is listed as refused with the reason, never dropped. Hand one to research_run_status for its decisions, or to resume_research_run.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Lists the files it is given or the project holds; there is no server-side run store, so a stateless door lists only what its caller passes.

**No scientific claim:** Reads sealed run files' bookkeeping; every verdict it reports was computed by run_discovery_programme.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `runs` | object[] |  |  |  | the run files to list; in the app, left unset, the research runs this project holds. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `runs` | any |  | one row per run whose seal holds: id, hypotheses, supported, not supported, without evidence, pending, settled, canceled, inputs pinned and the next action |
| `refused` | any |  | each file whose seal failed, by position, with the reason |
| `count` | number |  | how many runs opened under their seal |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_research_runs",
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

### list_samples

**List samples**: _Which bundled sample files can a project start from?_

Browse the bundled sample library: the real bio files a new project can start from (GenBank and SnapGene plasmids, FASTA sets, alignments, Sanger traces, structures, variant calls and more), each with its id, format and size, and its archive provenance where the corpus records one. This is the headless form of starting a project from a sample: pass an id as a `_subject` or `_files` entry's `sample` and the file is read exactly as the lobby opens it.

<sub>read-only · runs locally on the engine · long-running</sub>

**No scientific claim:** Lists the bundled sample library; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `query` | string |  |  |  | words that must all appear in the sample’s id, name, category or format label (case-insensitive), e.g. "pUC", "genbank plasmid", "ab1". Empty lists everything. |
| `kind` | string |  |  |  | restrict to one importer kind (sequence, msa, trace, structure, variants, alignment, tabular, …). Each entry reports its own, so the vocabulary is whatever the library holds. |
| `limit` | number |  | `50` | 1–1000 | most entries to return; `total` says how many matched. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `samples` | any |  | the matching entries: id, name, category, format, label, kind, size and provenance when recorded |
| `ids` | any |  | just the ids, in the same order: the list to scatter a per-sample step over |
| `total` | number |  | how many entries matched before `limit` was applied |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_samples",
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

### list_typing_schemes

**List typing schemes**: _Which typing schemes exist for this organism, and how large is each?_

Find the typing schemes a curating host publishes for a bacterium: cgMLST, seven-locus MLST and the host’s other gene-by-gene schemes, each with its id, number of loci and the date it last changed. Read live from PubMLST or Chewie-NS. Name part of the organism; with no name, every organism the host covers is listed.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- The host’s own organism names are matched word by word.

**Does not:**
- Needs the network, and lists what the host publishes that day.
- PubMLST’s ribosomal MLST schemes carry a license of their own and are left out.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `host` | `"pubmlst"` · `"chewie_ns"` |  | `"pubmlst"` |  | who curates the scheme: PubMLST (Oxford, many bacteria), or Chewie-NS (chewBBACA schemas). |
| `organism` | string |  |  |  | part of the organism’s name, or the host’s id for it. Empty lists all. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `schemes` | any |  | the organism’s schemes: id, name, number of loci, date last changed |
| `organisms` | any |  | the organisms the name matched: id and name |
| `reading` | string or null |  | one line: what was found |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_typing_schemes",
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

### lookup_clinical

**Lookup clinical**: _What does the authority named return for this clinical or translational question?_

Look up clinical and translational evidence: ClinicalTrials.gov trials, FDA labels and adverse events, Open Targets associations, CIViC cancer variant evidence, ClinGen curation, cBioPortal cohorts, or DepMap dependencies.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"clinicaltrials"` · `"openfda"` · `"opentargets"` · `"civic"` · `"clingen"` · `"cosmic"` · `"cbioportal"` · `"depmap"` | **yes** |  |  | which authority to ask. |
| `query` | string | **yes** |  |  | a drug, gene, disease or trial id, or a command such as "clingen_gene_validity:BRCA2". |
| `limit` | number |  |  |  | maximum records (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `records` | any |  | the records the authority returned, in its own field names: wire them into a tool that takes ids, or read them in the transcript |
| `count` | number or null |  | how many records came back, which is a result even when it is zero |
| `provenance` | any |  | the authority, the exact endpoints called and when: what makes an answer re-checkable without re-running it |
| `envelope` | any |  | the authority's whole answer: paging, totals and the query it actually ran |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "lookup_clinical",
  "arguments": {
    "source": "clinicaltrials",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### lookup_gene

**Lookup gene**: _What does the authority named return for this gene or genomic region?_

Look up a gene or genomic region: NCBI Gene records, HGNC nomenclature, Ensembl records, cross-references, MyGene identifiers, UCSC assembly data, GTEx expression, BioMart tables, or Alliance model-organism orthologs and animal models.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"ncbi-gene"` · `"hgnc"` · `"ensembl"` · `"mygene"` · `"ucsc"` · `"gtex"` · `"biomart"` · `"alliance"` | **yes** |  |  | which authority to ask. |
| `query` | string | **yes** |  |  | a gene symbol or identifier (e.g. "BRCA2"), or a command such as "ensembl_lookup:BRCA2" or "ensembl_xrefs:ENSG00000139618". |
| `limit` | number |  |  |  | maximum records (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `records` | any |  | the records the authority returned, in its own field names: wire them into a tool that takes ids, or read them in the transcript |
| `count` | number or null |  | how many records came back, which is a result even when it is zero |
| `provenance` | any |  | the authority, the exact endpoints called and when: what makes an answer re-checkable without re-running it |
| `envelope` | any |  | the authority's whole answer: paging, totals and the query it actually ran |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "lookup_gene",
  "arguments": {
    "source": "ncbi-gene",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### lookup_omics

**Lookup omics**: _What does the authority named return for this omics or regulation record?_

Look up omics and regulation records: GEO and ArrayExpress experiments, PRIDE proteomics, MetaboLights, MGnify, ENCODE experiments and files, JASPAR motifs, UniBind TF binding sites, GTDB genome taxonomy, PLSDB plasmids, INPHARED2 phage genomes, or Logan contigs of an SRA run.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.
- Logan's contig count, lengths and N50 are counted here from the run's own file, not reported by Logan.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"geo"` · `"arrayexpress"` · `"pride"` · `"metabolights"` · `"mgnify"` · `"encode"` · `"jaspar"` · `"unibind"` · `"gtdb"` · `"plsdb"` · `"inphared"` · `"logan"` | **yes** |  |  | which authority to ask. |
| `query` | string | **yes** |  |  | an accession or search term, or a command such as "geo_get_series:GSE12345" or "encode_get_file:ENCFF002JUR". gtdb: an assembly accession, history:<accession>, taxon:g__Name, genomes:g__Name reps=1, taxa:<text>. plsdb: a versioned accession, amr:/mob:/bgc:/genes:/similar:<accession>, or filters amr= genus= species= location= host=. inphared: a phage accession such as NC_001416, words, or filters host= family= genus= checkv= lifestyle=. logan: a run such as DRR171216, or contigs:<run>. |
| `limit` | number |  |  |  | maximum records (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `records` | any |  | the records the authority returned, in its own field names: wire them into a tool that takes ids, or read them in the transcript |
| `count` | number or null |  | how many records came back, which is a result even when it is zero |
| `provenance` | any |  | the authority, the exact endpoints called and when: what makes an answer re-checkable without re-running it |
| `envelope` | any |  | the authority's whole answer: paging, totals and the query it actually ran |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "lookup_omics",
  "arguments": {
    "source": "geo",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### lookup_ontology

**Lookup ontology**: _What does the authority named return for this ontology term, pathway or cell type?_

Resolve an ontology term, taxon, pathway or cell type: OLS ontologies, NCBI Taxonomy, QuickGO annotations, Reactome pathways, KEGG entries, Rfam RNA families, CellGuide/PanglaoDB cell types and markers, an antibody RRID, or an identifiers.org prefix and the pattern its ids follow.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"ols"` · `"ncbi-taxonomy"` · `"quickgo"` · `"reactome"` · `"kegg"` · `"rfam"` · `"cellguide"` · `"panglaodb"` · `"antibodyregistry"` · `"identifiers-org"` | **yes** |  |  | which authority to ask. |
| `query` | string | **yes** |  |  | a term, accession or command such as "get_go_annotations:P04637" or "map_reactome_pathways:TP53". |
| `limit` | number |  |  |  | maximum records (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `records` | any |  | the records the authority returned, in its own field names: wire them into a tool that takes ids, or read them in the transcript |
| `count` | number or null |  | how many records came back, which is a result even when it is zero |
| `provenance` | any |  | the authority, the exact endpoints called and when: what makes an answer re-checkable without re-running it |
| `envelope` | any |  | the authority's whole answer: paging, totals and the query it actually ran |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "lookup_ontology",
  "arguments": {
    "source": "ols",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### notebook_cross_refs

**Notebook cross refs**: _Which plasmids, actions and gels does a notebook entry refer to?_

Extract @plasmid / !action / &gel cross-references from a lab-notebook markdown body.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- References use SpliceCraft's @, ! and & markers.

**Does not:**
- Finds the markers; it does not check that what they name exists.

**Not read from this result:** A lookup of the notebook's own links between entries and records, listed as stored; nothing is inferred.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `body_md` | string | **yes** |  |  | the notebook entry body (markdown). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `plasmids` | any |  | @plasmid references |
| `actions` | any |  | !action references |
| `gels` | any |  | &gel references |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "notebook_cross_refs",
  "arguments": {
    "body_md": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### query_database

**Query database**: _What does this authoritative database return for this query?_

Ask one of the ~60 authoritative databases a question and hand its rows downstream: Ensembl, UniProt, ClinVar, gnomAD, ChEMBL, PubChem, InterPro, STRING, PDB, AlphaFold, the GWAS Catalog, PubMed and the rest. Nothing here computes science: a connector returns what the authority already published, which is the rule that an authoritative registry outranks anything kept locally.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `authority` | `"pubmed"` · `"pmc-idconv"` · `"europepmc"` · `"openalex"` · `"crossref"` · `"arxiv"` · `"biorxiv"` · `"medrxiv"` · `"datacite"` · `"ensembl"` · `"ucsc"` · `"biomart"` · `"mygene"` · `"ncbi-gene"` · `"hgnc"` · `"alliance"` · `"gnomad"` · `"clinvar"` · `"dbsnp"` · `"variation"` · `"cadd"` · `"gtex"` · `"eqtlcatalogue"` · `"gwascatalog"` · `"pheweb"` · `"uniprot"` · `"interpro"` · `"string"` · `"proteinatlas"` · `"alphafold"` · `"pdb"` · `"emdb"` · `"complexportal"` · `"intact"` · `"chembl"` · `"pubchem"` · `"chebi"` · `"bindingdb"` · `"zinc"` · `"rhea"` · `"clinicaltrials"` · `"openfda"` · `"opentargets"` · `"civic"` · `"clingen"` · `"cosmic"` · `"depmap"` · `"cbioportal"` · `"geo"` · `"arrayexpress"` · `"pride"` · `"metabolights"` · `"mgnify"` · `"gtdb"` · `"plsdb"` · `"inphared"` · `"logan"` · `"encode"` · `"jaspar"` · `"unibind"` · `"cellguide"` · `"panglaodb"` · `"antibodyregistry"` · `"ols"` · `"quickgo"` · `"identifiers-org"` · `"ncbi-taxonomy"` · `"reactome"` · `"kegg"` · `"rfam"` · `"grantsgov"` | **yes** |  |  | which database to ask. Values: pubmed (NCBI PubMed (E-utilities) — literature), pmc-idconv (NCBI PMC ID Converter — literature), europepmc (Europe PMC — literature), openalex (OpenAlex — literature), crossref (Crossref — literature), arxiv (arXiv — literature), biorxiv (bioRxiv — literature), medrxiv (medRxiv — literature), datacite (DataCite — literature), ensembl (Ensembl REST — genomics), ucsc (UCSC Genome Browser API — genomics), biomart (Ensembl BioMart — genomics), mygene (MyGene.info — genomics), ncbi-gene (NCBI Gene (E-utilities) — genomics), hgnc (HGNC (genenames.org) — genomics), alliance (Alliance of Genome Resources — genomics), gnomad (gnomAD (Broad) — genomics), clinvar (NCBI ClinVar — genomics), dbsnp (NCBI dbSNP — genomics), variation (NCBI Variation Services — genomics), cadd (CADD (Kircher lab) — genomics), gtex (GTEx Portal — genomics), eqtlcatalogue (eQTL Catalogue (EBI) — genomics), gwascatalog (GWAS Catalog (EBI/NHGRI) — genomics), pheweb (PheWeb / FinnGen — genomics), uniprot (UniProt — proteins), interpro (InterPro / Pfam (EBI) — proteins), string (STRING — proteins), proteinatlas (Human Protein Atlas — proteins), alphafold (AlphaFold DB (EBI) — proteins), pdb (RCSB PDB — proteins), emdb (EMDB (EBI) — proteins), complexportal (Complex Portal (EBI) — proteins), intact (IntAct (EBI) — proteins), chembl (ChEMBL (EBI) — chemistry), pubchem (PubChem (NCBI) — chemistry), chebi (ChEBI (EBI) — chemistry), bindingdb (BindingDB — chemistry), zinc (ZINC (CartBlanche, UCSF) — chemistry), rhea (Rhea (EBI) — chemistry), clinicaltrials (ClinicalTrials.gov — clinical), openfda (openFDA — clinical), opentargets (Open Targets Platform — clinical), civic (CIViC — clinical), clingen (ClinGen (erepo.genome.network) — clinical), cosmic (COSMIC via NLM Clinical Tables — clinical), depmap (Cell Model Passports (Sanger) — clinical), cbioportal (cBioPortal — clinical), geo (NCBI GEO — omics), arrayexpress (ArrayExpress / BioStudies (EBI) — omics), pride (PRIDE (EBI) — omics), metabolights (MetaboLights (EBI) — omics), mgnify (MGnify (EBI) — omics), gtdb (GTDB (Genome Taxonomy Database) — omics), plsdb (PLSDB (Saarland University) — omics), inphared (INPHARED2 (Millard lab, PhageBank) — omics), logan (Logan (assembled SRA) — omics), encode (ENCODE Project — omics), jaspar (JASPAR (Elixir) — omics), unibind (UniBind (Univ. of Oslo) — omics), cellguide (CellGuide (CZI CELLxGENE) — cells), panglaodb (PanglaoDB — cells), antibodyregistry (Antibody Registry (RRID) — cells), ols (OLS4 (EBI) — ontology), quickgo (QuickGO (EBI) — ontology), identifiers-org (identifiers.org registry — ontology), ncbi-taxonomy (NCBI Taxonomy (E-utilities) — ontology), reactome (Reactome — ontology), kegg (KEGG — ontology), rfam (Rfam (EBI) — ontology), grantsgov (Grants.gov — funding). |
| `query` | string | **yes** |  |  | what to ask, in the authority's own terms: an identifier, a gene symbol, or one of its command forms such as `ensembl_lookup:BRCA2`. |
| `limit` | number |  | `10` | ≥ 1 | cap on rows returned, where the authority honours one. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `results` | any |  | the rows the authority returned: wire into filter_items, check_rows or summarize_rows |
| `count` | number |  | how many rows came back |
| `authority` | string |  | which authority answered, stated rather than implied |
| `endpoints` | any |  | the URLs actually called: the provenance a methods section needs |
| `retrievedAt` | string |  | when it was fetched, because a live lookup is a fact about a moment |
| `envelope` | any |  | the whole response, for a row shape this node's `results` does not name |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "query_database",
  "arguments": {
    "authority": "pubmed",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### research_run_status

**Research run status**: _What state is a research run in, and what would resuming it do?_

Read a research run file without running anything: whether its seal holds (an edited or truncated file is refused), every hypothesis's verdict and the rule its evidence was merged by, which hypotheses a resume would run (no evidence, and the last attempt failed or was deferred by a call's budget) and which are settled or canceled, and what resuming would do. Given the corpus, also reports every pinned input whose content changed under the same name, which a resume refuses.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Reads the file; runs nothing.

**No scientific claim:** Reads a sealed run file's bookkeeping; every verdict it reports was computed by run_discovery_programme.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `run` | object | **yes** |  |  | the run file run_discovery_programme or resume_research_run returned. |
| `sequences` | string[] |  |  |  | optionally, the corpus as it is now, to check against the run's pinned inputs. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `status` | any |  | id, hypothesis counts by verdict, pending and settled hypotheses, and the next action |
| `pending` | any |  | hypotheses a resume would run |
| `decisions` | any |  | every hypothesis's verdict, merged e-value, tests and merge rule |
| `drift` | any |  | pinned inputs whose content changed, when a corpus was given; null when none was |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "research_run_status",
  "arguments": {
    "run": {},
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### resume_research_run

**Resume research run**: _What verdicts does a research run reach once its failed, deferred and never-attempted hypotheses have run?_

Continue a research run from its file after an interruption or a failed test: the seal is checked, every pinned input the corpus still holds must have the content it had (a changed file is refused by name), and only the hypotheses with no evidence whose last attempt failed or was deferred are run, each with the settings it was registered with. Answered, settled and canceled hypotheses are never run again, so a resumed run reaches the verdicts an uninterrupted one would. With budget_seconds, a long run continues in slices: call again with the returned file until nothing is pending. Returns the updated run file with the same outputs as run_discovery_programme.

<sub>read-only · runs locally on the engine · long-running</sub>

**Assumes:**
- The corpus still holds every pinned input with the content it had.

**Does not:**
- A changed input is refused by name rather than rerun.

**No scientific claim:** Re-runs the registered tests unchanged; the science is run_discovery_programme's and the tests', each graded on its own.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `run` | object | **yes** |  |  | the run file to continue. |
| `sequences` | string[] |  |  |  | the corpus the run was registered over: library document or file names, or wired records. |
| `budget_seconds` | number |  |  | ≥ 0 | seconds this call may spend running tests: whole tests run until the budget is spent and the rest are deferred, so a long program returns before a client's timeout and resume_research_run continues it. A test is never cut short and at least one runs per call. Unset: every test runs in this call. In s. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `decisions` | any |  | every hypothesis: verdict, merged e-value, tests and merge rule |
| `resumed` | any |  | the hypotheses this call ran |
| `run` | any |  | the whole program as a sealed jane.research-run file: the ledger, every corpus input pinned by SHA-256, the last attempt at each hypothesis. Pass it back to continue |
| `report` | any |  | the resume as text lines: what ran, what was refused, the verdicts |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "resume_research_run",
  "arguments": {
    "run": {},
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### search_fold_databases

**Search fold databases**: _Which known structures share the fold of this chain?_

Search one protein chain against structure databases with Foldseek (the PDB, the AlphaFold database, CATH, ESM Atlas and the others the Foldseek web server offers) and return every hit: target, description, percent identity, aligned spans on query and target, the mode's scores (3Di/AA: E-value, bits and homology probability; TM-align: TM-score by the query and the mean TM-score; LoL-align: LoLscore and homology probability), the aligned rows, the target's sequence and Cα trace, and its taxon. Answers which known structures share this fold, including at sequence identity too low for BLAST. The chain leaves the machine for search.foldseek.com.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- The databases searched are the ones the Foldseek web server lists today for a structure search, read live.

**Does not:**
- Needs the network; the chain leaves the machine.
- The server applies its own per-database search settings; sensitivity and E-value cut-off are not knobs it accepts.

**No scientific claim:** Relays the Foldseek server's own hits unchanged (each score named for its mode); it computes no score of its own, so the server is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `structure` | string | **yes** |  |  | the query structure, as PDB or PDBx/mmCIF text. |
| `label` | string |  |  |  | a name for the query in the result (a file name or accession). |
| `chain` | string |  |  |  | author chain id to search (the first chain when empty; _ for a blank id). |
| `databases` | string[] |  | `["pdb100"]` |  | Foldseek database ids as the server lists them (pdb100, afdb50, afdb_swissprot, afdb_proteome, cath50, mgnify_esm30, bfvd_v3 …). Default the PDB, the experimental structures. |
| `alignment_type` | `"3diaa"` · `"tmalign"` · `"lolalign"` |  | `"3diaa"` |  | Foldseek's --alignment-type: how candidates are aligned and ranked: 3Di/AA (Foldseek's default, E-values), TM-align (global TM-scores) or LoL-align (local log-odds, for multi-domain chains). |
| `taxa` | string |  |  |  | keep only hits from these NCBI taxa, ids separated by commas, ! before an id to exclude it (for example 2759 for eukaryotes); databases with taxonomy only. |
| `max_hits` | number |  | `50` | ≥ 1 | hits kept per database, in Foldseek order; the number found is reported either way. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `hits` | any |  | every kept hit, best first per database: database, target, description, identity (%), alignedLength, queryStart, queryEnd, targetStart, targetEnd (1-based), queryLength, targetLength, evalue, bits, probability, tmScore, tmScoreByQuery, lolScore (null where the mode does not report it), queryAligned, targetAligned, targetSequence, targetCa, taxonId, taxonName |
| `count` | number |  | hits found across the databases, before max_hits |
| `ticket` | string |  | the Foldseek server's ticket, re-openable on its own result page |
| `explanation` | any |  | conclusion, interpretation, machinery and caveats generated from this run |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "search_fold_databases",
  "arguments": {
    "structure": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### search_literature

**Search literature**: _What does the authority named return for this literature search?_

Search the published literature: PubMed, Europe PMC (including open-access full-text sections), OpenAlex, Crossref, arXiv, bioRxiv/medRxiv preprints or DataCite datasets.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `source` | `"pubmed"` · `"europepmc"` · `"openalex"` · `"crossref"` · `"arxiv"` · `"biorxiv"` · `"medrxiv"` · `"datacite"` | **yes** |  |  | which authority to ask. |
| `query` | string | **yes** |  |  | search terms, or a command such as "pmid:35486828", "fulltext:PMC9046468" or "openalex_search_works:CRISPR". |
| `limit` | number |  |  |  | maximum records (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `records` | any |  | the records the authority returned, in its own field names: wire them into a tool that takes ids, or read them in the transcript |
| `count` | number or null |  | how many records came back, which is a result even when it is zero |
| `provenance` | any |  | the authority, the exact endpoints called and when: what makes an answer re-checkable without re-running it |
| `envelope` | any |  | the authority's whole answer: paging, totals and the query it actually ran |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "search_literature",
  "arguments": {
    "source": "pubmed",
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### search_literature_works

**Search literature works**: _Which distinct papers do these literature providers return for this query?_

Search PubMed, Europe PMC, OpenAlex and Crossref with one query and get back works, not provider rows: rows sharing a DOI, PMID or PMCID are one paper, counted once, each with its retraction status and the providers that returned it.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Assumes:**
- Two rows are one work only when they share a DOI, PMID or PMCID; titles and authors are never matched.
- DOIs compare with ASCII case folded and nothing else (DOI Handbook 2025 §4.3.4).

**Does not:**
- Needs the network.
- The NCBI ID Converter only knows PMC-deposited articles, so a DOI it cannot place is reported as unconverted, not as having no PubMed record.
- A paper no provider gave an identifier for stands as its own work.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `query` | string | **yes** |  |  | search terms, sent unchanged to every provider. |
| `sources` | string |  |  |  | comma-separated subset of pubmed, europepmc, openalex, crossref; all four when unset. |
| `limit` | number |  |  |  | records asked of EACH provider (1–20). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `summary` | string or null |  | one sentence generated from this run: works vs rows, overlap, retractions, conversion misses and providers that did not answer |
| `works` | any |  | one entry per distinct paper: its reconciled ids, title, retraction status, correction links, each provider license for its own record, and every provider row that is it |
| `count` | number or null |  | how many distinct works, which is lower than the row count when providers overlap |
| `row_count` | number or null |  | how many provider rows were reconciled, per provider in the envelope |
| `provenance` | any |  | the exact endpoints each provider and the ID Converter were asked, the providers that failed, and the DOIs left unconverted |
| `export` | string or null |  | the works as a markdown document to hand on: each authority with its terms, where they were read and the retrieval date, then each work with every provider license for its own record |
| `envelope` | any |  | the whole reconciliation: works, counts per provider, conversion and failures |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "search_literature_works",
  "arguments": {
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### search_records

**Search records**: _Which archive records match this text?_

Search the sequence archives by free text (a gene name, a protein, an organism, a phrase) across NCBI Nucleotide and Protein, ENA (plain records, WGS and TSA/TLS assembly sets, and annotated coding/non-coding features), UniProtKB and the iGEM Registry at once, and hand back the matching accessions. This is the half of Fetch from database that answers "which record do I want?"; fetch_record answers "give me that one". A source that is down does not fail the search: its error comes back beside the hits the others returned.

<sub>read-only · calls a public database or service · open-world (reaches outside services) · long-running</sub>

**Does not:**
- Needs the network; a source that is down is reported beside the others' hits.

**No scientific claim:** Relays the remote service's own result unchanged; it computes no number of its own, so the service is the authority for what comes back.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `query` | string | **yes** |  |  | the words to search for. Archive query syntax is accepted where the archive accepts it, but plain words are the normal case: "beta-lactamase Escherichia coli", "GFP", "pUC19". |
| `sources` | (`"ncbi"` · `"ena"` · `"ena-wgs"` · `"ena-tsa"` · `"ena-feature"` · `"igem"` · `"ncbi-protein"` · `"uniprot"`)[] |  | `["ncbi", "ena"]` |  | which archives to ask. Each is searched independently and the hits are interleaved, so asking more costs time rather than accuracy. Defaults to the nucleotide pair the panel opens on. |
| `limit` | number |  | `20` | 1–100 | how many hits to ask each source for. The panel pages at this size, and every source is asked for the same number. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `accession` | string |  | the top hit's accession, ready for a fetch_record node's $accession. This is the seam between searching and fetching |
| `source` | string |  | which archive the top hit came from, ready for the same node's $source where the two vocabularies agree |
| `hitCount` | number |  | how many records came back across every source asked |
| `accessions` | string |  | every hit’s accession, newline-separated, in the order they are ranked |
| `hits` | any |  | the full result rows: accession, title, source, organism, length, molecule kind and the archive’s own reported fields |
| `unavailable` | any |  | the sources that could not answer, each with the reason: empty when every source answered. A search is not a failure because one archive is down, and hiding that would make a short list read as a small literature |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "search_records",
  "arguments": {
    "query": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### search_spectra

**Search spectra**: _Which peptide of this protein database does each spectrum of the run match best, and how many matches can be trusted?_

Identify the peptides of a whole MS/MS run (MGF or mzML) by searching it against a protein database: digests the database, places fixed and variable modifications, scores every candidate against every spectrum its mass fits (HyperScore), adds reversed decoys and reports each match with a q-value. Validated against the OpenMS SimpleSearchEngine on every spectrum of PXD000001. Its `table` is what infer_proteins and quantify_reporters take as `psms`.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Peptides carry only the modifications given, and come from the database given.
- Reversed peptides are a fair stand-in for wrong matches, which is what the q-values rest on.

**Does not:**
- A q-value is a rate over the whole set at a threshold, not a probability for one match, and it covers spectra, not peptides or proteins.
- Spectra are scored on singly charged b and y ions, so electron-transfer spectra are poorly served.
- A spectrum of two peptides is given its better one unless more hits are asked for.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `run` | string | **yes** |  |  | the run file's contents, MGF or mzML with its spectra centroided; only MS/MS (MS level 2) scans are used. |
| `database` | string | **yes** |  |  | the proteins to search, as FASTA; the accession is the header up to the first space. |
| `fixed` | string[] |  | `["Carbamidomethyl (C)"]` |  | on every such residue or end, as a Unimod title and its site: Carbamidomethyl (C), TMT6plex (K), TMT6plex (N-term). |
| `variable` | string[] |  | `["Oxidation (M)"]` |  | present or absent at each site, written the same way: Oxidation (M), Phospho (S). |
| `maxVariable` | number |  | `2` | 0–5 | the most variable modifications one peptide may carry. |
| `enzyme` | `"2-iodobenzoate"` · `"Alpha-lytic protease"` · `"Arg-C"` · `"Arg-C/P"` · `"Asp-N"` · `"Asp-N/B"` · `"Asp-N_ambic"` · `"Chymotrypsin"` · `"Chymotrypsin/P"` · `"Clostripain/P"` · `"CNBr"` · `"cyanogen-bromide"` · `"elastase-trypsin-chymotrypsin"` · `"Formic_acid"` · `"Glu-C+P"` · `"glutamyl endopeptidase"` · `"iodosobenzoate"` · `"leukocyte elastase"` · `"Lys-C"` · `"Lys-C/P"` · `"Lys-N"` · `"no cleavage"` · `"PepsinA"` · `"PepsinA + P"` · `"proline endopeptidase"` · `"proline-endopeptidase/HKR"` · `"staphylococcal protease/D"` · `"TrypChymo"` · `"Trypsin"` · `"Trypsin/P"` · `"unspecific cleavage"` · `"V8-DE"` · `"V8-E"` |  | `"Trypsin"` |  | the protease that cut the proteins. |
| `specificity` | `"full"` · `"semi"` · `"none"` |  | `"full"` |  | how many ends of a peptide must be cleavage sites: both, one, or neither (slow: every stretch of the database is a candidate). Values: full (Both ends), semi (One end), none (Neither end). |
| `missedCleavages` | number |  | `1` | 0–5 | sites the protease may have skipped inside one peptide. |
| `precursorTolerance` | number |  | `10` | ≥ 0 | how far a peptide's mass may be from the precursor's. |
| `precursorUnit` | `"ppm"` · `"Da"` |  | `"ppm"` |  | unit of the precursor tolerance. |
| `fragmentTolerance` | number |  | `10` | ≥ 0 | how far a peak may be from a fragment ion's m/z. |
| `fragmentUnit` | `"ppm"` · `"Da"` |  | `"ppm"` |  | unit of the fragment tolerance. |
| `decoys` | `"reversed"` · `"in database"` · `"none"` |  | `"reversed"` |  | where the wrong answers that estimate the error rate come from: each peptide reversed with its cut residue kept, decoy proteins already in the database, or none (no q-values). Values: reversed (Reverse the database's peptides), in database (Already in the database). |
| `decoyPrefix` | string |  | `"DECOY_"` |  | how a decoy protein's accession begins. Only when decoys is in database. |
| `threshold` | number |  | `0.01` | 0–1 | matches at or under this q-value are accepted. Only when decoys is not none. |
| `tableOf` | `"accepted"` · `"all"` |  | `"accepted"` |  | which matches the table carries on to protein inference and quantification. Values: accepted (Accepted matches), all (Every match, decoys included). |
| `minCharge` | number |  | `2` | ≥ 1 | lowest precursor charge searched. Advanced. |
| `maxCharge` | number |  | `5` | ≥ 1 | highest precursor charge searched. Advanced. |
| `isotopes` | number[] |  | `[0, 1]` |  | 13C peaks the instrument may have picked in place of the monoisotopic one; 0 is the precursor as declared. Advanced. |
| `minLength` | number |  | `7` | ≥ 1 | shortest peptide searched, in residues. Advanced. |
| `maxLength` | number |  | `40` | ≥ 0 | longest peptide searched, in residues; 0 for no limit. Advanced. |
| `topHits` | number |  | `1` | 1–10 | how many candidates to report per spectrum; only the best gets a q-value. Advanced. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `table` | string or null |  | the matches as a tab-separated table: spectrum (its number in the run), peptide (ProForma), charge, score, q-value, precursor error, matched ions, proteins, decoy, title |
| `hits` | any |  | every hit, decoys included: spectrum index from 0, rank, peptide, charge, score, q, matchedB, matchedY, precursorErrorPpm, isotopeError, accessions, decoy |
| `accepted` | number or null |  | target matches at or under the q-value cut-off; null without decoys |
| `searched` | number or null |  | spectra searched; the rest are counted by reason in `skipped` |
| `skipped` | any |  | spectra not searched, by reason: no charge declared, charge out of range, no precursor, too few peaks |
| `method` | string or null |  | the search, decoys and error-rate estimate behind these matches, named |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "search_spectra",
  "arguments": {
    "run": "<string>",
    "database": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---
