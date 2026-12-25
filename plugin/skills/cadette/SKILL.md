---
name: cadette
description: Use Cadette's MCP tools whenever a life-science answer must be computed rather than recalled (a melting temperature, primer, digest, Gibson or Golden Gate assembly, CRISPR guide, Sanger trace, qPCR ΔΔCq, alignment, phylogeny, dN/dS, variant, peptide mass, IC50 or Km fit, metabolite, single-cell cluster, microscope image, gel photograph, flow cytometry gate or molecule property), and whenever the user asks what is unusual in their data, whether a hypothesis holds, or which experiment to run next. Also covers how to name the molecule a tool acts on and how to report Cadette's conclusion, caveats and method.
---

# Researching biology with Cadette

Cadette's tools compute; they do not estimate. When a question needs a number or a sequence that
would otherwise come from memory (Tm, ΔG, overlaps, cut sites, Cq statistics, tree support, masses),
call the matching Cadette tool and report its result, rather than answering from recall.

## Finding the tool

- The listing carries each tool's opening description. Call `describe_tools` with the names you are
  considering to read their full text before choosing.
- If this connection is a domain endpoint (`/mcp/qpcr`, `/mcp/crispr`, …) it holds only that field's
  tools. When the task needs a tool from another field, say which one, rather than approximating it
  with a tool that is present.
- Several tools chain naturally (design, then simulate, then verify). `list_workflow_templates` shows
  the shipped chains, `validate_workflow` checks one, and `run_workflow` runs it in a single call.
- To see what can take a result you already have, call `plan_next_tools` with `after` set to the tool
  that produced it. Results are typed (a tree, an alignment, a variant set), and `validate_workflow` refuses
  a wire between types that do not fit: fix the wire, do not convert the value by hand.

## Discovery questions

When the user asks what is unusual, surprising or worth following up, or whether a hypothesis holds,
reach for the discovery tools before reasoning from memory:

- **Notice:** `discover_site_avoidance`, `discover_codon_outliers`, `discover_tree_incongruence`,
  `discover_gene_tree_discordance`, `discover_flag_rates`, `check_assay_decay`,
  `discover_annotation_contradictions`, `audit_cds_annotations`.
- **Test:** `describe_discovery_corpus` first, then `run_discovery_programme` (falsification with the
  false discovery rate controlled), `discover_target_validation`, `validate_gene_trait`.
- **Decide:** `rank_next_tests` (which experiment teaches the most), `compile_target_dossier`,
  `rank_tradeoffs`.
- **Check the literature:** `confirm_literature_hit`, `screen_literature`, `search_literature`.

- **Hand it on:** `export_run_record` writes the session's calls as a notebook a colleague can re-run. The
  server keeps no history, so pass it each call's tool, arguments and the `receipt` its answer ended with.

Report a discovery result as Cadette states it: which hypotheses the programme supports and at what
false discovery rate. Do not promote a flagged observation to a finding the test did not support.

## Naming the molecule

The server is stateless and holds no project. Pass the molecule with every call as `_subject`,
using exactly one of:

- `sequence`: the bases or residues themselves
- `accession` with `source`: a public record (`search_records` finds one)
- `sample`: a bundled example (`list_samples` lists them)
- `file`: `{name, text}` or `{name, base64}` for a file the user gave you

Pass further records as `_files`, each with a `name`; they become the library documents that a
tool's `sequences`, `parts` or `document` arguments name — including a chromatogram, which is passed
as `{file: {name: "read_F.ab1", base64: "…"}}` and named in `document`. A tool that needs a subject and gets none refuses
by name: supply it, do not guess.

## Working on part of a record

No tool cuts a feature out of a record, and most tools act on the whole subject. Ten take a
`feature` argument and scope themselves to it, `translate_sequence` and `codon_usage_analysis`
among them. For every other tool, including `design_primers`, `gc_content`, `digest_fragments` and
`crispr_design_guides`, work a region this way:

1. `auto_annotate` (or `find_genes`) for the feature's `start` and `end`.
2. Pass `seq[start:end + 1]` as the `sequence` of `_subject` — the end is inclusive.
3. Reverse-complement that span first when the feature has `forward: false`, or the protein and the
   primers come out of the wrong strand.

Say which you did. "Primers for the resistance gene" designed on the whole plasmid amplifies the
whole plasmid, and the product length is the tell.

## Tools that need the user's email

`blast_search`, `ebi_align`, `check_primer_specificity` and `scan_protein_domains` submit jobs to EMBL-EBI,
which requires a contact address. Ask the user for theirs; never invent one.

## When a tool refuses on shape

A refusal naming a property or a value is about the SHAPE of the call, never the science, and the
answer is always in that tool's own input schema rather than in another attempt:

- Tables differ between tools of the same field. `relative_expression` takes `ct_table` as a header
  row of gene names with one row per sample, plus a separate `groups` line per sample, where
  neighbouring tools take a long table with Target, Sample and Cq columns.
- An enum is refused with "must be equal to one of the allowed values" and no list. Spell the value
  exactly as the tool's own description writes it — `t.test`, not `t_test` — and read the schema
  rather than guessing a second time.

## Coordinates and units

Established by calling each tool on an input whose answer was known in advance, not read off a
schema. Hold to these when you quote a position to the user or hand one tool's number to another:

- Positions are **0-based**. A feature, ORF, guide or primer footprint has an **inclusive** `end`,
  always on the forward strand, with a `forward` flag for which strand it is on; the thing's own
  sequence is the reverse complement of that span when `forward` is false.
- A fragment from `digest_fragments` has an **exclusive** `end` — `end - start` bases — and a
  fragment crossing the origin reports `end` below `start` with `wraps: true`.
- `find_restriction_sites` gives `top` and `bot`: the bases before the cut on each strand.
  Biopython's `Bio.Restriction` reports one more for the same cut.
- Alignment spans and the sentences built from them are **1-based and inclusive**.
- `gc_content` returns a fraction and `record_composition` a percentage, for the same quantity.
- `convert_mass_moles` answers in the units of `amount_unit` and `mass_unit`, defaulting to **pmol**
  and **ng**, and the result does not repeat them. Set them when you quote the number.

The full table, with the exchange that proved each row, is in `docs/protocol.md` under
"Coordinates, units and the conventions behind them".

## Reporting results: proofread against the synthesis block

- Each result carries `structuredContent`, and a result that makes a scientific claim also carries a
  synthesis block: the conclusion, then **what would undermine it**, then **how it was derived**
  (method, inputs, settings). A tool that only transforms its input — a reverse complement, a
  translation, a GC fraction — returns the value alone. Lead with the conclusion,
  quote the numbers as returned, and pass on every caveat that applies to the user's case. A caveat
  that says the input was wrong for the question (the whole record scored as one frame, the wrong
  genetic code, too few reads) comes before the number, not after it.
- Before you summarise, check your summary against the block: if your wording claims more than the
  conclusion does, use the block's wording.
- Each tool's metadata declares its assumptions, limits and validation. When the user's data falls
  outside a stated limit, say so.
- After designing or editing a sequence, `check_invariants` confirms the protein, frame and forbidden
  sites; after sequencing, `verify_construct` or `verify_read` compares the result to the design.
- Figures (maps, gels, trees, chromatograms, curves) arrive as images beside the JSON. Refer to
  them; do not redraw or re-describe the data.
- If a tool refuses because the science says no (an impossible design, input out of range), say so
  and explain the reason it gave. Do not work around it with an estimate.
