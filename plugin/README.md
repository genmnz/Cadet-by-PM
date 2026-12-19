# Cadet

**A computational bench for molecular biology, inside Claude.**

Claude reasons well, but a melting temperature, a Gibson overlap or a ΔΔCq recalled from memory can be
fluent, confident and wrong. A wrong primer costs a week. Cadet gives Claude more than 340 validated
scientific tools, so it calculates the answer and shows how it got there.

## What Claude can do with Cadet

- **Design:** primers for every kind of PCR, Gibson and Golden Gate assemblies, CRISPR guides and
  complete knockout packages, codon-optimised genes, qPCR assays, probes and barcodes.
- **Simulate:** digests and gels, PCR products, and Gibson, Golden Gate and Gateway reactions, before
  anything reaches the bench.
- **Analyse:** Sanger traces, qPCR runs, NGS reads and variants, differential expression and enrichment,
  phylogenies, antibodies, proteomics, flow cytometry and small molecules.
- **Verify:** prove the clone you got is the construct you designed, and screen for contamination.
- **Fetch:** records from NCBI, EMBL-EBI, UCSC and UniProt, handed straight to any tool.

## Why you can trust the numbers

Each engine is checked against the reference implementation of its field before it ships. Each result
carries its method, parameters, inputs and caveats, so a reviewer can reproduce every number. Plasmid
maps, gels, trees and chromatograms come back as figures.

## Private by design

The server is stateless. Nothing you send is stored or carried between calls. No account, no API key,
free.

## What this plugin contains

- The Cadet MCP server: `https://jeanpm.vercel.app/mcp` (Streamable HTTP, no authentication)
- A skill that teaches Claude to name the molecule each tool works on, find the right tool, and report
  results with their derivation

Documentation: https://jean.meladlabs.workers.dev/docs/api/mcp ·
Privacy: https://jean.meladlabs.workers.dev/privacy ·
Support: https://github.com/genmnz/jean-by-project-melad/issues
