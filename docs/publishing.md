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

**Already true (checked 2026-12-19):**

- [x] All 359 tools carry a `title` and a `readOnlyHint`. The directory requires this. 40 of the 41
  tools that are not read-only also declare `destructiveHint: false`.
- [x] No catch-all tool takes an HTTP method. Reads and writes are separate tools.
- [x] Privacy policy is live: https://jean.meladlabs.workers.dev/privacy
- [x] Docs are live: https://jean.meladlabs.workers.dev/docs/api/mcp
- [x] `claude plugin validate ./plugin` and `claude plugin validate .` pass.

**Still to do:**

Each of these is a small edit you can make on github.com (open the file, click the pencil, commit).

- [ ] **Fix the URLs in the engine's `apps/web/server.json`.** The official MCP Registry lists
  `https://jeanslabs.vercel.app/mcp` (v2.0.0), which reaches the server only through a 308 redirect to
  `https://jeanpm.vercel.app/mcp`. Set `remotes[0].url` to `https://jeanpm.vercel.app/mcp`, and
  `websiteUrl` and the icon URLs to `https://jean.meladlabs.workers.dev/...`. Bump `version` to
  `2.1.0`, or the registry sync skips the change.
- [ ] **Give `run_workflow` a `destructiveHint`.** It is the one tool without one: `readOnlyHint: false`
  and nothing else (set in the engine's `apps/web/src/server/routes/mcp.ts`). It stores nothing, so
  `destructiveHint: false` is accurate. Reviewers check every tool.
- [ ] **Refresh the server description** in the same file. It still reads "cloning, primers, CRISPR,
  Sanger, alignment, qPCR, phylogenetics". Use the one-liner in §2.
- [ ] **Choose a license for the plugin folder.** The directory refuses a plugin without one. The
  folder holds only a manifest and instructions, not Jean's source, so a permissive license there
  (for example `"license": "MIT"` in `plugin/.claude-plugin/plugin.json`) leaves the server
  proprietary. This is your call.
- [ ] **Test as a custom connector** (§4) and run every tool family once in Claude.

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

**One-liner** (max 200)

```
A computational bench for molecular biology: Claude designs primers, constructs and CRISPR guides, simulates cloning, reads Sanger and qPCR data, and verifies clones. Calculated, never guessed.
```

**Description** (max 2,000)

```
Cadet turns Claude into a computational bench for molecular biology.

Claude reasons well, but a melting temperature, a Gibson overlap or a ΔΔCq recalled from memory can be fluent, confident and wrong, and a wrong primer costs a week. With Cadet, Claude calculates the answer with more than 340 validated scientific tools and shows its working.

Design: primers for every kind of PCR, Gibson and Golden Gate assemblies, CRISPR guides and complete knockout and knock-in packages, codon-optimised genes, qPCR assays, in-situ probes, barcodes and genetic circuits.

Simulate: restriction digests and gels, PCR products, multiplex screens, and Gibson, Golden Gate and Gateway reactions, run on paper before they are run at the bench.

Analyse: Sanger traces, qPCR and digital PCR runs, NGS reads, variants and copy number, differential expression and gene-set enrichment, phylogenies, antibodies, mass-spec proteomics, flow cytometry and small molecules.

Verify: prove the clone you got is the construct you designed, screen for vector contamination, and recover how a construct was made.

Fetch: search NCBI, EMBL-EBI, UCSC and UniProt, then hand the record straight to any tool.

Every engine is checked against the reference implementation of its field before it ships. Every result carries its method, parameters, inputs and caveats, so a reviewer can reproduce each number. Plasmid maps, gels, trees and chromatograms come back as figures.

Private by design: the server is stateless, so nothing you send is stored or carried between calls. No account, no API key, free.
```

**Categories** (1 to 5): choose whichever of the form's options are closest to life sciences or
science, research, health, and data and analytics. Life sciences first.

| Field | Value |
|---|---|
| Server URL | `https://jeanpm.vercel.app/mcp` |
| Transport | Streamable HTTP |
| Authentication | None |
| Documentation URL | `https://jean.meladlabs.workers.dev/docs/api/mcp` |
| Privacy policy URL | `https://jean.meladlabs.workers.dev/privacy` |
| Support contact | `https://github.com/genmnz/jean-by-project-melad/issues` (or a support email you check) |
| Company | Melad Labs |
| Website | `https://jean.meladlabs.workers.dev` |
| Icon | [`plugin/.claude-plugin/icon.png`](../plugin/.claude-plugin/icon.png) (1024 × 1024) |
| URL slug | `cadet` (**locked after publication**) |
| Test account | Not needed: there is no sign-in |

**Use cases** (paste one per field; pick the five strongest if the form takes fewer)

```
Clone a gene in one conversation: "Put EGFP into pET-28a by Gibson." Claude designs the primers with their overlaps, simulates the assembly, and predicts the diagnostic digest and gel, so the plan is checked before anything is ordered.
```

```
Plan a CRISPR knockout or knock-in end to end: Claude picks guides inside the target, builds a repair template with real homology arms, designs screening primers outside the arms, and lists the protocol and every oligo to buy, as one package.
```

```
Verify a clone from its sequencing result: Claude compares the reads with the construct you designed and reports every difference, where it is, and which feature it lands in.
```

```
Analyse a qPCR run: Cq values called from the raw amplification curves, relative expression by ΔΔCq with its uncertainty propagated, and melting temperatures from the melt curves.
```

```
Design a primer pair for any template and check it before ordering: melting temperatures, GC content, hairpins, self- and cross-dimers, and the product the pair will make.
```

```
Go from accession to answer: Claude fetches a record from NCBI, UniProt or EMBL-EBI and passes it straight to digest, translation, alignment or primer design, with no copying and pasting of sequences.
```

```
Build a phylogeny properly: Claude aligns the sequences, ranks substitution models by AIC or BIC, infers the tree by maximum likelihood, distance or Bayesian methods with branch support, and draws it.
```

```
Assess an antibody: Claude numbers the variable domains, flags developability liabilities, and proposes a humanised sequence by CDR grafting.
```

```
Interpret an RNA-seq experiment: differential expression between conditions, then gene-set enrichment on the result, each with the statistics behind it.
```

**Data handling**

```
Cadet is stateless. It does not store, log or share the sequences, files or arguments sent to it, and nothing is carried between calls. No account or personal data is collected. Tools that query public databases (NCBI, EMBL-EBI, UCSC, UniProt) send those services only the query the user asked for.
```

Then complete the compliance acknowledgments and submit. Anthropic scans the submission
automatically. When it is approved (as a Community connector by default), press **Publish**.

---

## 3. Plugin listing

The plugin lives in [`plugin/`](../plugin), and [`.claude-plugin/marketplace.json`](../.claude-plugin/marketplace.json)
makes this repository its marketplace.

```
plugin/
  .claude-plugin/plugin.json   name, version, links, icon
  .claude-plugin/icon.png      listing icon (used only the first time it is saved in the portal)
  .mcp.json                    the Jean server, type http
  skills/jean/SKILL.md         how to name the molecule (_subject), find tools, report results
```

**Submit to the directory:** portal → Submit new → **Plugin bundle** → point it at
`genmnz/jean-by-project-melad`, folder `plugin`. The repository must be public (it is). Its name and
description come from `plugin/.claude-plugin/plugin.json` and `plugin/README.md`, so they already
carry the Cadet copy.

**Available right away, before review**, once this folder is on `main`:

- **claude.ai or Desktop:** Customize → Plugins → Add → Add marketplace → `genmnz/jean-by-project-melad`,
  then install **Cadet** from it.
- **Claude Code:** `/plugin install jean --marketplace genmnz/jean-by-project-melad`

---

## 4. Try it yourself first (Pro)

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **Add custom connector**.
2. Name `Jean`, URL `https://jeanpm.vercel.app/mcp`, authentication **none**. Add, then Connect.
3. In a new chat: *"Find BamHI sites in GGATCCAAAA."* It should call `find_restriction_sites`.

Or use the prefilled **Add Jean as a connector** link in the README. Remove the custom connector before you install the listed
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
| Plugin `name` in `plugin.json` (`jean`) | Do not change it after publication. Change `displayName` instead. | — |

**This repository follows the server on its own.** The daily workflow
([`registry.yml`](../.github/workflows/registry.yml)) regenerates the README catalogue and
[`docs/tools/`](tools/README.md) from the live server, and republishes the registry entry when the
server reports a new version. To run it now, on github.com: Actions → *Sync MCP Registry listing and tool
reference* → Run workflow. When a domain from [`roadmap.md`](roadmap.md) ships, move its row from "coming" to
"live" there.

**Plugin users get a new version** when they update the marketplace (in Claude Code, `/plugin` →
Marketplaces → update). Auto-update is off by default for third-party marketplaces, and a user can turn
it on in the same place.

### Example: the MCP router

The router is already live. `https://jeanpm.vercel.app/mcp/discover` lists 6 tools (`find_tools`
searches the catalogue, `call_tool` runs a match), and `https://jeanpm.vercel.app/mcp/<section>` lists
one section, for example `/mcp/cloning`. The full endpoint lists all 359 tools, which costs every chat
a lot of context.

- **Tell people about it** (no resubmission): add the URL to the README and the docs page, and to the
  listing description in the portal (reviewed edit).
- **Make the plugin use it**: change `plugin/.mcp.json`'s `url` to `.../mcp/discover`, add a line to
  `skills/jean/SKILL.md` saying to call `find_tools` first, and bump `version` in `plugin.json` to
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
| **Plugin in this marketplace** | On github.com, edit `.claude-plugin/marketplace.json`: remove the entry from `plugins`, add `"renames": { "jean": null }`, optionally `"forceRemoveDeletedPlugins": true`, and commit to `main`. Never rename a published plugin without a `renames` entry. |
| **MCP Registry** | Published versions can never be deleted. Stop publishing new ones by disabling the workflow on github.com (Actions → the workflow → ⋯ → Disable workflow). |
| **For a single user** | claude.ai: Customize → Connectors (or Plugins) → Cadet → remove. Claude Code: `/plugin` → Installed → Cadet → uninstall; removing the `melad-labs` marketplace also uninstalls its plugins. |

Taking the server offline breaks every install at once. Do it only after the listings are gone.

---

**Sources:** [plugin manifest](https://code.claude.com/docs/en/plugins/manifest-reference.md) ·
[marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace.md) ·
[publishing plugins](https://code.claude.com/docs/en/plugins/publish.md) ·
[connector submission](https://claude.com/docs/connectors/building/submission.md) ·
[review criteria](https://claude.com/docs/connectors/building/review-criteria.md) ·
[after publishing](https://claude.com/docs/connectors/building/after-publishing.md) ·
[directory](https://claude.com/docs/directory/publish.md)
