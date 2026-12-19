# Publishing Jean to Claude: launch kit

Everything needed to list Jean in Claude's directory, ship it as a plugin, update it and take it down.
Checked against Anthropic's docs and the live server on 2026-12-19.

There are two listings. Both are submitted in the same developer portal,
**[claude.ai/directory/manage](https://claude.ai/directory/manage)** ("Submit new"). Any paid plan,
including Pro, can submit.

| Listing | What a user gets | Submit as |
|---|---|---|
| **Connector** (do this first) | Jean's tools in Claude chat, Desktop, Cowork and Claude Code | "MCP connector" |
| **Plugin** | The same connector plus a skill that teaches Claude how to call Jean | "Plugin bundle", from [`plugin/`](../plugin) |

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
  Sanger, alignment, qPCR, phylogenetics". Use the one-liner in §1.
- [ ] **Choose a license for the plugin folder.** The directory refuses a plugin without one. The
  folder holds only a manifest and instructions, not Jean's source, so a permissive license there
  (for example `"license": "MIT"` in `plugin/.claude-plugin/plugin.json`) leaves the server
  proprietary. This is your call.
- [ ] **Test as a custom connector** (§3) and run every tool family once in Claude.

---

## 1. Connector listing: copy and paste

**Server name** (max 100)

```
Jean by Melad Labs
```

**One-liner** (max 200)

```
Bioinformatics and biotech tools Claude can compute with: design constructs and primers, simulate cloning and PCR, analyze Sanger, qPCR and NGS, and verify clones.
```

**Description** (max 2,000)

```
Jean gives Claude a validated bioinformatics and biotech suite, so it computes scientific answers instead of recalling them. Ask for a melting temperature, a Gibson overlap, a ΔΔCq, a phylogeny or a peptide mass, and Claude runs the calculation and shows how it got there.

Design: constructs and assemblies, every kind of primer and oligo, CRISPR guides, codon-optimized genes, RBS sites and operons, in-situ probes, barcodes, genetic circuits and variant libraries.

Simulate: restriction digests and gels, PCR products, multiplex screens, and Gibson, Golden Gate and Gateway reactions, run on paper before they are run at the bench.

Analyze: Sanger traces and NGS reads, qPCR and digital PCR runs, variants and copy number, differential expression and enrichment, phylogenies, mass-spec proteomics, antibodies, structures and small molecules.

Verify: prove the clone you got is the construct you designed, screen for vector contamination, and recover how a construct was made.

Public data: search and fetch records from NCBI, EMBL-EBI, UCSC and UniProt, then hand them to any tool.

Every engine is checked against the reference implementation of its field before it ships. Every result carries its method, parameters, inputs and caveats, so a reviewer can reproduce each number. Figures such as plasmid maps, gels, trees and chromatograms come back as images.

The server is stateless: nothing you send is stored or carried between calls. No account, no API key, free.
```

**Categories** (pick 1 to 5 from the portal's list): Science / Research, Data & Analytics, Developer tools,
Education.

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
| URL slug | `jean` (**locked after publication**, choose carefully) |

**Use cases** (paste one per field)

```
Design primers for a cloning project and check their melting temperatures, hairpins and dimers before ordering.
```

```
Plan a Gibson or Golden Gate assembly, then simulate the digest and gel to confirm the fragments before going to the bench.
```

```
Read a Sanger trace against the designed plasmid to verify a clone, and explain any mismatches.
```

```
Analyze a qPCR run: amplification efficiency, ΔΔCq with uncertainty, and melt-curve QC.
```

```
Build a phylogeny from a set of sequences and report model choice and branch support.
```

**Data handling**

```
Jean is stateless. It does not store, log or share the sequences, files or arguments sent to it, and nothing is carried between calls. No account or personal data is collected. Tools that query public databases (NCBI, EMBL-EBI, UCSC, UniProt) send those services only the query the user asked for.
```

**Test account:** not needed. The server has no authentication. A test account is asked for only in
Verified review.

Then complete the compliance acknowledgments and submit. Anthropic scans the submission
automatically. When it is approved (as a Community connector by default), press **Publish**.

---

## 2. Plugin listing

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
`genmnz/jean-by-project-melad`, folder `plugin`. The repository must be public (it is). Reuse the
copy from §1.

**Available right away, before review**, once this folder is on `main`:

- **claude.ai or Desktop:** Customize → Plugins → Add → Add marketplace → `genmnz/jean-by-project-melad`,
  then install **Jean** from it.
- **Claude Code:** `/plugin install jean --marketplace genmnz/jean-by-project-melad`

---

## 3. Try it yourself first (Pro)

1. Open [claude.ai/customize/connectors](https://claude.ai/customize/connectors) → **Add custom connector**.
2. Name `Jean`, URL `https://jeanpm.vercel.app/mcp`, authentication **none**. Add, then Connect.
3. In a new chat: *"Find BamHI sites in GGATCCAAAA."* It should call `find_restriction_sites`.

Or use the prefilled **Add Jean as a connector** link in the README. Remove the custom connector before you install the listed
one, or the tools appear twice.

---

## 4. Updating

**What changes what:**

| You changed… | What to do | Who sees it |
|---|---|---|
| Tools: new domain, new tool, a fix | Deploy the engine. Nothing to resubmit. | Every connector and plugin user, at their next session |
| Server name, description, version | Edit `apps/web/server.json` in the engine **and bump `version`**, then deploy | MCP Registry, at the next daily sync |
| Listing text, tool names in the listing, categories | Edit in the portal. A reviewer approves it. | Directory |
| Display name | Edit in the portal. This triggers a full re-review. | Directory |
| Plugin files (skill text, `.mcp.json`) | Edit `plugin/`, **bump `version` in `plugin.json`**, push to `main` | Plugin users after they update |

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
  `2.2.0`. Try the URL as a custom connector first (§3).
- **Make the connector use it**: the listed URL is part of the reviewed listing, so change it in the
  portal and expect re-review. A second listing (for example "Jean (lite)") is the alternative.

The same pattern holds for any new capability: if it is behind the same URL, deploying is enough. If
it needs a new URL or new instructions, change the plugin (bump the version) or the listing (portal
review).

---

## 5. Taking it down

| What | How |
|---|---|
| **Directory connector** | Email `mcp-review@anthropic.com` and ask for the listing to be removed. The portal has no delist button for connectors. |
| **Directory plugin** | Delist it in the portal. |
| **Plugin in this marketplace** | On github.com, edit `.claude-plugin/marketplace.json`: remove the entry from `plugins`, add `"renames": { "jean": null }`, optionally `"forceRemoveDeletedPlugins": true`, and commit to `main`. Never rename a published plugin without a `renames` entry. |
| **MCP Registry** | Published versions can never be deleted. Stop publishing new ones by disabling the workflow on github.com (Actions → the workflow → ⋯ → Disable workflow). |
| **For a single user** | claude.ai: Customize → Connectors (or Plugins) → Jean → remove. Claude Code: `/plugin` → Installed → Jean → uninstall; removing the `melad-labs` marketplace also uninstalls its plugins. |

Taking the server offline breaks every install at once. Do it only after the listings are gone.

---

**Sources:** [plugin manifest](https://code.claude.com/docs/en/plugins/manifest-reference.md) ·
[marketplaces](https://code.claude.com/docs/en/plugins/create-marketplace.md) ·
[publishing plugins](https://code.claude.com/docs/en/plugins/publish.md) ·
[connector submission](https://claude.com/docs/connectors/building/submission.md) ·
[review criteria](https://claude.com/docs/connectors/building/review-criteria.md) ·
[after publishing](https://claude.com/docs/connectors/building/after-publishing.md) ·
[directory](https://claude.com/docs/directory/publish.md)
