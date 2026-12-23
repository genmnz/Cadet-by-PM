# Publishing Cadet to Claude: launch kit

Everything needed to list Cadet in Claude's directory, ship it as a plugin, update it and take it down.
Checked against Anthropic's docs and the live server on 2026-12-19. The listing name is **Cadet**;
the server, URLs and repository are unchanged.

There are two listings. Both are submitted in the same developer portal,
**[claude.ai/directory/manage](https://claude.ai/directory/manage)** ("Submit new"). Any paid plan,
including Pro, can submit.

| Listing | What a user gets | Submit as |
|---|---|---|
| **Connector** (do this first) | Cadet's tools in Claude chat, Desktop, Cowork and Claude Code | "MCP connector" |
| **Plugin** | The same connector plus a skill that teaches Claude how to call Cadet | "Plugin bundle", from [`plugin/`](../plugin) |

Anthropic's docs recommend listing the server as a connector and, separately, a plugin that points at
the same URL, so users don't see two copies of the tools.

---

## 0. Before you submit

**Already true (tool counts checked 2026-12-22, the rest 2026-12-19):**

- [x] All <!-- TOTAL:START -->407<!-- TOTAL:END --> tools the endpoint lists carry a `title` and a `readOnlyHint`. The directory requires this. 40 of the 41
  tools that are not read-only also declare `destructiveHint: false`.
- [x] No catch-all tool takes an HTTP method. Reads and writes are separate tools.
- [x] Privacy policy is live: https://cadet.by-pm.workers.dev/privacy
- [x] Docs are live: https://cadet.by-pm.workers.dev/docs/api/mcp
- [x] `claude plugin validate ./plugin --profile directory` finds nothing to report.

**Still to do:**

Each of these is a small edit you can make on github.com (open the file, click the pencil, commit).

- [x] **Registry name, title, description and URL** follow the rename in genmnz/cadet#1245:
  `io.github.genmnz/cadet`, "Cadet — Bioinformatics & Biotech", remote
  `https://cadett.vercel.app/mcp`. Merge that first. The sync here publishes the new entry
  only once the live server's title says Cadet. The old entry `io.github.genmnz/jean` stays in the
  registry at 2.0.0, because published versions cannot be deleted.
- [ ] **Give `run_workflow` a `destructiveHint`.** It is the one tool without one: `readOnlyHint: false`
  and nothing else (set in the engine's `apps/web/src/server/routes/mcp.ts`). It stores nothing, so
  `destructiveHint: false` is accurate. Reviewers check every tool.
- [x] The plugin folder carries an MIT license (`plugin/LICENSE`, and `license` in `plugin.json`). It
  covers only the manifest and instructions in that folder; the server stays proprietary.
- [x] **Tested as a custom connector** (§4).

---

## 1. Which button to press

Three places look alike. Only one of them publishes.

| Button | Where | What it does | Who sees it |
|---|---|---|---|
| **Create a plugin** | claude.ai → Customize → Plugins → Add | Writes a new plugin with Claude or in an editor | Only you |
| **Upload plugin** | claude.ai → Customize → Plugins → Add → Upload plugin | Installs a plugin from a folder, `.zip` or `.plugin` file (a zip holding one `.claude-plugin/plugin.json`) | Only you (Team and Enterprise can share inside the organisation) |
| **Submit new** | [claude.ai/directory/manage](https://claude.ai/directory/manage) | Sends a listing for review: **MCP connector** or **Plugin bundle** | Everyone, once published |

To publish Cadet, use **Submit new** twice: first **MCP connector**, then **Plugin bundle**. You do not
need to create or upload anything: the plugin is already in this repository.

**Claude Science.** "Claude Science: Life sciences" is a bundle Anthropic curates (PubMed, bioRxiv,
ChEMBL, ClinicalTrials.gov and others). Its docs describe no way for a third party to apply, and the
directory docs do not publish the category list. What you control: pick the closest life-science or
science categories in the form, make the listing strong, and once it is published, ask Anthropic about
featuring (at `mcp-review@anthropic.com`, or through the portal).

---

## 2. Connector listing: copy and paste

Submit new → **MCP connector**.

**Server name**

```
Cadet
```

**One-liner** (max 200; this one is 182)

```
A free, private research and discovery engine for the life sciences: 390+ tools in 61 domains, most validated, that flag what is unusual, test hypotheses and proofread their answers.
```

**Description** (max 2,000; this one is 1,913). It names every domain the server serves.

```
Cadet is a free, private research and discovery engine for the life sciences. Claude computes with 390+ tools across 61 domains, most of them validated against their field's reference software, instead of recalling numbers that can be fluent and wrong.

Discovery first: Cadet flags what is unusual (restriction sites a genome avoids, codon-usage outliers, gene trees that reject the species tree, assays drifting from circulating genomes), tests each finding by falsification with the false discovery rate controlled, and ranks the next experiment by what it would teach.

Proofreading built in: an answer that makes a scientific claim is an expert-designed synthesis block (the conclusion, what would undermine it, how it was derived), and every tool declares its assumptions, limits and validation, so Claude checks its story against the engine's. Requests it cannot answer are refused by name, never guessed.

Domains: novelty discovery, experimental design, public data and literature (NCBI, EMBL-EBI, UCSC, UniProt), BLAST; phylogenetics, dN/dS, genetic code, gene finding, repeats and mobile elements, population genetics; digests and gels, ligation, Gibson, Golden Gate, recombination, assembly plans, annotation, provenance, GenBank, ENA and Addgene export; primer design, PCR, Tm, qPCR and ddPCR, fragment analysis; CRISPR, mutagenesis; codon optimisation, RBS and operons, genetic circuits, DNA origami, barcodes, in-situ probes; Sanger traces, alignment, read mapping, BAM, contamination, methylation (long-read and bisulfite), cgMLST; variants, copy number, RNA-seq and enrichment, splicing, RNA editing, ribosome profiling; protein properties, domains, proteomics, antibodies, structure and fold comparison; cheminformatics; flow and mass cytometry; bench calculations.

Free and private: no account or key. What you send is used for that answer and not kept; tool arguments and results are never logged; no ads, data sales or training.
```

**Categories** (1 to 5): choose whichever of the form's options are closest to life sciences or
science, research, health, and data and analytics. Life sciences first.

| Field | Value |
|---|---|
| Server URL | `https://cadett.vercel.app/mcp?via=claude-directory` (the `via` tag only labels usage counts, so you can see how many people came from the directory; the server answers the same with or without it) |
| Transport | Streamable HTTP |
| Authentication | None |
| Documentation URL | `https://cadet.by-pm.workers.dev/docs/api/mcp` |
| Privacy policy URL | `https://cadet.by-pm.workers.dev/privacy` |
| Support contact | `https://github.com/genmnz/Cadet-by-PM/issues` (or a support email you check) |
| Company | Project Melad |
| Website | `https://cadet.by-pm.workers.dev` |
| Icon | [`plugin/.claude-plugin/icon.png`](../plugin/.claude-plugin/icon.png) (1024 × 1024) |
| URL slug | `cadet` (**locked after publication**) |
| Test account | Not needed: there is no sign-in |

**Use cases** (paste one per field, in this order; if the form takes fewer, keep the first ones: they lead with discovery and proofreading)

```
Find what is unusual in a genome: Claude asks which restriction sites a phage avoids beyond what its composition predicts, and which genes use codons their own genome does not explain, then tests each finding with the false discovery rate controlled.
```

```
Check that a published diagnostic assay still works: Claude measures how often its primers and probe mismatch the genomes circulating now, and where in each oligo the mismatches sit.
```

```
Decide whether a gene is worth pursuing as a drug target: Claude compiles the evidence into a dossier and tests the hypothesis against public expression and GWAS data by sequential falsification.
```

```
Get answers you can check: every result comes with the engine's conclusion, what would undermine it and how it was derived, so Claude passes on the caveat that matters (the wrong reading frame, the wrong genetic code, too few reads) instead of a confident number.
```

```
Clone a gene in one conversation: "Put EGFP into pET-28a by Gibson." Claude designs the primers with their overlaps, simulates the assembly, and predicts the diagnostic digest and gel, so the plan is checked before anything is ordered.
```

```
Plan a CRISPR knockout or knock-in end to end: Claude picks and scores guides, surveys off-targets, builds a repair template with real homology arms, designs screening primers outside the arms, and lists the protocol and every oligo to buy.
```

```
Verify a clone from its sequencing result: Claude compares the reads with the construct you designed and reports every difference, where it is, and which feature it lands in.
```

```
Analyse a qPCR run: Cq values called from the raw amplification curves, relative expression by ΔΔCq with its uncertainty propagated, reference genes ranked by stability, and a MIQE checklist.
```

```
Read a genome with the right genetic code: Claude infers which code a mitochondrial, ciliate or metagenomic sequence actually uses before translating it, optimising it or calling variant effects.
```

```
Build a phylogeny and test for selection: Claude aligns the sequences, picks the substitution model, infers a tree with branch support, and estimates dN/dS across the codon alignment.
```

```
Analyse a flow cytometry experiment: quality control, compensation, auto-gating, FlowSOM clustering and differential abundance between conditions, from the FCS files.
```

```
Interpret an RNA-seq experiment: differential expression between conditions, gene-set enrichment on the result, and the splice junctions that change between groups.
```

```
Plan the experiment before running it: how many samples a t-test, ANOVA or RNA-seq design needs for the power you want, and the effect size a pilot supports.
```

```
Assess an antibody: Claude numbers and types the chains, finds CDR canonical classes and developability liabilities, and proposes a humanised sequence by CDR grafting.
```

```
Go from accession to answer: Claude fetches a record from NCBI, UniProt or EMBL-EBI and passes it straight to any tool, with no copying and pasting of sequences.
```

**Data handling**

```
Cadet needs no account and collects no personal data. The sequences, files and parameters sent with a call are used to compute that answer and are not kept; nothing is carried between calls, and tool arguments and results are never logged. To count usage, each request records the tool name, client, host-reported country, status and duration, with a one-way identifier that changes monthly in place of the IP address. Tools that query public databases (NCBI, EMBL-EBI, UCSC, UniProt) send those services only the query the user asked for. No ads, no data sales, no model training.
```

Then complete the compliance acknowledgments and submit. Anthropic scans the submission
automatically. When it is approved (as a Community connector by default), press **Publish**.

---

## 3. Plugin listing

The plugin lives in [`plugin/`](../plugin). This repository is deliberately **not** a marketplace: with a
`marketplace.json` at the root, the directory scans the whole repository and refuses it, because of the
catalogue script, the workflow, and generated docs over 256 KB. Keep everything the plugin needs inside
`plugin/`, and keep only Markdown, JSON and images there.

```
plugin/
  .claude-plugin/plugin.json   name, version, links, icon
  .claude-plugin/icon.png      listing icon (used only the first time it is saved in the portal)
  .mcp.json                    the Cadet server, type http
  skills/cadet/SKILL.md         how to name the molecule (_subject), find tools, report results
  README.md                    the listing text the directory reads
  LICENSE                      MIT, for the plugin folder only; the Cadet server stays proprietary
```

**Installing it before the listing is live.** A plugin can only be installed through a marketplace:
`claude plugin install <path>` is refused, and `claude plugin marketplace add genmnz/Cadet-by-PM`
fails with "Marketplace file not found" because there is no `marketplace.json` at the root. So the
manifest lives at [`docs/marketplace.json`](marketplace.json) instead, which `marketplace add` takes
as a URL, and which names the plugin by repository and path:

```bash
claude plugin marketplace add https://raw.githubusercontent.com/genmnz/Cadet-by-PM/main/docs/marketplace.json
claude plugin install cadet@cadet-by-pm
```

Checked on 2026-12-23 with Claude Code 2.1.357: the marketplace is accepted, the plugin installs
from `plugin/` on the default branch and reports `enabled`. Keeping the manifest out of the root is
what lets the directory go on validating `plugin/` alone.

**Submit to the directory:** portal → Submit new → **Plugin bundle**. In the **Repository** field paste
the folder's link, not the repository's:

```
https://github.com/genmnz/Cadet-by-PM/tree/main/plugin
```

That fills in the path `plugin` and the branch `main`. Without the path, the portal validates the
repository root, which is not a plugin: it reports "No plugin.json", a missing license, and findings
in the docs and the workflow that are not part of the plugin. The repository must be public (it is).
The plugin's name and description come from `plugin/.claude-plugin/plugin.json` and
`plugin/README.md`.

**Before the listing is live**, anyone can still use the server itself, as a custom connector (§4) or in
Claude Code with `claude mcp add --transport http cadet https://cadett.vercel.app/mcp`. Once the plugin
is published, it installs from the directory.

---

## 4. Try it yourself first (Pro)

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **Add custom connector**.
2. Name `Cadet`, URL `https://cadett.vercel.app/mcp`, authentication **none**. Add, then Connect.
3. In a new chat: *"Find BamHI sites in GGATCCAAAA."* It should call `find_restriction_sites`.

Or use the prefilled **Add Cadet as a connector** link in the README. Remove the custom connector before you install the listed
one, or the tools appear twice.

---

## 5. Updating

**What changes what:**

| You changed… | What to do | Who sees it |
|---|---|---|
| Tools: new domain, new tool, a fix | Deploy the engine. Users get the tools at once. Then send a listing edit in the portal so the tool names shown on the listing match (reviewed). | Every connector and plugin user, at their next session |
| Server name, description, version | Edit `apps/web/server.json` in the engine **and bump `version`**, then deploy | MCP Registry, at the next daily sync |
| Connector tagline, description, categories, links, icon, support contact | Portal → your connector → edit → save → submit for review | Directory, once approved |
| Connector name | Portal. A published name change goes through re-review. | Directory, once approved |
| Connector URL slug | **Cannot be changed** after publication | — |
| Plugin name, description or skill | Edit the files in `plugin/` on github.com, **bump `version` in `plugin.json`**, commit to `main`, then portal → **Check for new commits**. Each version is re-scanned; the old one keeps serving until the new one passes. | Directory and plugin users |
| Plugin contact, data answer, tracked branch, auto-publish | Portal → plugin → Settings (self-serve) | — |
| Plugin repository or folder | Cannot be changed. It needs a new submission. | — |
| Plugin `name` in `plugin.json` (`cadet`) | Do not change it after publication. Change `displayName` instead. | — |

**This repository follows the server on its own.** The daily workflow
([`registry.yml`](../.github/workflows/registry.yml)) regenerates the README catalogue and
[`docs/tools/`](tools/README.md) from the live server, and republishes the registry entry when the
server reports a new version. To run it now, on github.com: Actions → *Sync MCP Registry listing and tool
reference* → Run workflow. When a domain from [`roadmap.md`](roadmap.md) ships, move its row from "coming" to
"live" there.

**Plugin users get a new version** once it passes the directory's scan (§5 table: bump `version`, then
**Check for new commits** in the portal).

### Example: the MCP router

The router is already live. `https://cadett.vercel.app/mcp/discover` lists 6 tools (`find_tools`
searches the catalogue, `call_tool` runs a match), and `https://cadett.vercel.app/mcp/<section>` lists
one section, for example `/mcp/cloning`. The full endpoint lists every tool, which costs every chat
a lot of context.

- **Tell people about it** (no resubmission): add the URL to the README and the docs page, and to the
  listing description in the portal (reviewed edit).
- **Make the plugin use it**: change `plugin/.mcp.json`'s `url` to `.../mcp/discover`, add a line to
  `skills/cadet/SKILL.md` saying to call `find_tools` first, and bump `version` in `plugin.json` to
  `2.2.0`. Try the URL as a custom connector first (§4).
- **Make the connector use it**: the listed URL is part of the reviewed listing, so change it in the
  portal and expect re-review. A second listing (for example "Cadet (lite)") is the alternative.

The same pattern holds for any new capability: if it is behind the same URL, deploying is enough. If
it needs a new URL or new instructions, change the plugin (bump the version) or the listing (portal
review).

---

## 6. Taking it down

| What | How |
|---|---|
| **Directory connector** | Email `mcp-review@anthropic.com` and ask for the listing to be removed. The portal has no delist button for connectors. The same address handles edits the portal cannot make. |
| **Directory plugin** | Portal → plugin → **Delist plugin**. It can take a while to disappear from every app, and relisting is a request. Before publication: **Withdraw submission** or **Delete draft**. |
| **MCP Registry** | Published versions can never be deleted. Stop publishing new ones by disabling the workflow on github.com (Actions → the workflow → ⋯ → Disable workflow). |
| **For a single user** | claude.ai: Customize → Connectors (or Plugins) → Cadet → remove. Claude Code: `/plugin` → Installed → Cadet → uninstall. |

Taking the server offline breaks every install at once. Do it only after the listings are gone.

---

**Sources:** [plugin manifest](https://code.claude.com/docs/en/plugins/manifest-reference.md) ·
[marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace.md) ·
[publishing plugins](https://code.claude.com/docs/en/plugins/publish.md) ·
[connector submission](https://claude.com/docs/connectors/building/submission.md) ·
[review criteria](https://claude.com/docs/connectors/building/review-criteria.md) ·
[after publishing](https://claude.com/docs/connectors/building/after-publishing.md) ·
[directory](https://claude.com/docs/directory/publish.md)
