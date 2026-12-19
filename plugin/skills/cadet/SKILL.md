---
name: cadet
description: Use Cadet's MCP tools whenever a life-science answer must be computed rather than recalled, such as a melting temperature, primer, restriction digest, Gibson or Golden Gate assembly, CRISPR guide, Sanger trace, qPCR ΔΔCq, alignment, phylogeny, variant, peptide mass or molecule property. Also covers how to name the molecule a tool acts on.
---

# Computing biology with Cadet

Cadet's tools compute; they do not estimate. When a question needs a number or a sequence that
would otherwise come from memory (Tm, ΔG, overlaps, cut sites, Cq statistics, tree support, masses),
call the matching Cadet tool and report its result, rather than answering from recall.

## Finding the tool

- The listing carries each tool's opening description. Call `describe_tools` with the names you are
  considering to read their full text before choosing.
- If this connection is a domain endpoint (`/mcp/qpcr`, `/mcp/crispr`, …) it holds only that field's
  tools. When the task needs a tool from another field, say which one, rather than approximating it
  with a tool that is present.
- Several tools chain naturally (design, then simulate, then verify). `list_workflow_templates` shows
  the shipped chains, and `run_workflow` runs one.

## Naming the molecule

The server is stateless and holds no project. Pass the molecule with every call as `_subject`,
using exactly one of:

- `sequence`: the bases or residues themselves
- `accession` with `source`: a public record (`search_records` finds one)
- `sample`: a bundled example (`list_samples` lists them)
- `file`: `{name, text}` or `{name, base64}` for a file the user gave you

Pass further records as `_files`; their records become the library documents that a tool's
`sequences`, `parts` or `document` arguments name. A tool that needs a subject and gets none refuses
by name: supply it, do not guess.

## Reporting results

- Each result carries `structuredContent` and a derivation (method, parameters, inputs, caveats).
  Quote the numbers as returned and pass on the caveats.
- Figures (maps, gels, trees, chromatograms, curves) arrive as images beside the JSON. Refer to
  them; do not redraw or re-describe the data.
- If a tool refuses because the science says no (an impossible design, input out of range), say so
  and explain the reason it gave. Do not work around it with an estimate.
