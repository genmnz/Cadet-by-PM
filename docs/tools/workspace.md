# 🖥️ Workbench state

_Tools that read or write the open project inside the Cadet workbench. Over this stateless endpoint there is no open project, so they matter only to the in-app assistant._

20 tools. Generated from the live server by `scripts/catalogue.py`; do not edit by hand. How to call any of them: [protocol](../protocol.md). All sections: [index](README.md).

## Contents

| Tool | What it answers |
|---|---|
| [`add_notebook_figure`](#add_notebook_figure) | Add this drawing to the lab notebook as a figure. |
| [`check_value`](#check_value) | Does this value meet its threshold, and should the pipeline continue? |
| [`describe_project`](#describe_project) | What files does this project hold, what does each carry, and which tool reads it? |
| [`enzyme_collection`](#enzyme_collection) | Which enzymes does this saved collection hold, which can the cut catalog resolve, and how often does each cut the record? |
| [`get_open_record`](#get_open_record) | Which record is open in the editor? |
| [`get_selection`](#get_selection) | What is the region selected on the canvas, as a record? |
| [`list_experiments`](#list_experiments) | Which lab-notebook entries match this search, newest first? |
| [`list_inventory`](#list_inventory) | What is in my registry, where is it, and how much of it is left? |
| [`list_library`](#list_library) | Which sequence documents does the project hold? |
| [`list_traces`](#list_traces) | Which Sanger trace files does this project hold? |
| [`load_record`](#load_record) | What does a named project document hold, as a record? |
| [`pick_first`](#pick_first) | Which branch of a conditional pipeline actually ran? |
| [`place_entity`](#place_entity) | Where is this entity, after moving it? |
| [`plan_next_tools`](#plan_next_tools) | Which tools can run on what this run produced, what would each add, and what is the shortest chain to the output I want? |
| [`protein_topology`](#protein_topology) | Which residues of this protein are inside, in a transmembrane helix, or outside, by the HMM-TM model? |
| [`record_experiment`](#record_experiment) | Write this text into the lab notebook. |
| [`register_entity`](#register_entity) | What accession does this new entity get, and what does the registry now hold? |
| [`remember_lab_preference`](#remember_lab_preference) | Remember the polymerase, primer window and expression host this lab uses. |
| [`save_enzyme_collection`](#save_enzyme_collection) | Save these enzymes as a named collection. |
| [`use_entity`](#use_entity) | How much of this is left after the run used some of it? |

---

### add_notebook_figure

**Add notebook figure**: _Add this drawing to the lab notebook as a figure._

Put a drawing that is on screen into the lab notebook as a numbered figure: a chart, gel, map or any other picture a tool drew on the stage. It is appended to the entry the user has open (or to the one you name), captioned with the drawing, the tool that drew it and what that tool concludes now, and numbered where it falls, exactly as the Export panel and a chart's own menu do it. Vector drawings stay vector.

<sub>returns new records · runs locally on the engine · long-running</sub>

**Assumes:**
- The drawing is on screen: a figure is taken from the live picture.

**Does not:**
- Writes to the notebook held in this browser.

**No scientific claim:** Stores a picture the app already drew; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `drawing` | string |  |  |  | the drawing to take, by its name (a chart's title, e.g. "Melt curve"). Leave it out to take the first drawing of the tab. |
| `tab` | string |  |  |  | the stage tab or the tool surface id it shows (e.g. `qpcr-curves`). Leave it out for the tab the user is looking at. |
| `entry_id` | string |  |  |  | append to this entry instead of the open one; with neither, a new entry is started and named after the drawing. |
| `caption` | string |  |  |  | a caption to use instead of the generated one. Leave it out unless the user asked for wording: the generated caption names the drawing, the tool and its reading. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `entry_id` | string |  | the entry the figure went into |
| `figure` | number |  | its figure number in that entry, as the preview and every export print it |
| `caption` | string |  | the caption written |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "add_notebook_figure",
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

### check_value

**Check value**: _Does this value meet its threshold, and should the pipeline continue?_

A QC gate. Compares a wired value against a threshold and PASSES or FAILS the pipeline there: every node downstream of a failed gate is skipped, so a run stops at the first check that does not hold. This is how a pipeline expresses 'only continue if the clone is right'.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- The threshold given is the real acceptance criterion.

**Does not:**
- Compares one value; a table needs check_rows.

**No scientific claim:** Compares a value with a threshold and stops the run; the science is in whatever produced the value.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `value` | number | **yes** |  |  | the value to check · wire a number (cut count, product size, tip count, Tm) or any output; a list is compared by its length. |
| `operator` | `"=="` · `"!="` · `">"` · `">="` · `"<"` · `"<="` · `"between"` · `"in"` · `"not_in"` · `"contains"` · `"is_true"` · `"not_empty"` |  | `">="` |  | how to compare. Values: == (equals), != (does not equal), > (greater than), >= (at least), < (less than), <= (at most), between (between (inclusive)), in (is one of), not_in (is none of), contains (contains text), not_empty (is not empty). |
| `threshold` | number |  |  |  | the value to compare against. Leave it unset and wire `against` instead to compare two steps. Only when operator is == or != or > or >= or < or <=. |
| `against` | number |  |  |  | optional: compare against another step's value instead of the fixed threshold. When wired, this wins over `threshold`. Only when operator is == or != or > or >= or < or <=. |
| `against_factor` | number |  | `1` |  | multiply the compared-against value by this first, so `at least twice the smallest band` is one gate rather than an arithmetic step. Only when operator is == or != or > or >= or < or <=. |
| `against_offset` | number |  | `0` |  | then add this, so `within 50 bp of the predicted size` is expressible against a computed value. Only when operator is == or != or > or >= or < or <=. |
| `min` | number |  |  |  | lower bound, inclusive. Only when operator is between. |
| `max` | number |  |  |  | upper bound, inclusive. Only when operator is between. |
| `set` | string[] |  |  |  | the values the checked value must be one of (or none of), compared as text, so `1` matches 1. Only when operator is in or not_in. |
| `text` | string |  |  |  | the text the value must contain. Only when operator is contains. |
| `label` | string |  |  |  | what this gate is checking, in your words: it becomes the message when the gate fails (e.g. 'single EcoRI site'). |
| `report_only` | boolean |  | `false` |  | report the verdict instead of stopping the run: wire `passed` (or `failed`) into another step's condition to choose a branch. |
| `record` | string |  |  |  | optional: the record this gate is guarding. It comes straight back out of the `record` output when the check passes, so the gate sits in the middle of a chain. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `passed` | boolean |  | whether the check held. As a gate this is true whenever it is read downstream, since a failure stops the run; with `report_only` on it is the real verdict, for driving a branch |
| `failed` | boolean |  | the opposite verdict, so the ELSE arm of a branch needs no extra step. Only meaningful with `report_only` on |
| `record` | object or null |  | the guarded record, unchanged · wire it into the next node's $subject to make that step conditional on this check |
| `value` | any |  | the value that was checked, passed straight through so the gate can sit mid-chain |
| `message` | string |  | what was compared, in words |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "check_value",
  "arguments": {
    "value": "<number>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### describe_project

**Describe project**: _What files does this project hold, what does each carry, and which tool reads it?_

Describe the project the way the copilot is told about it: every file, what it carries and which tool reads it, which files are indexed or paired with each other, the codon-usage tables a tool resolves by name, and each small text file (4 KB or less) attached whole. Over the API or MCP it describes the files sent as _files; in the app it describes the open project and adds the readings the panels and open documents produced.

<sub>read-only · runs locally on the engine · long-running</sub>

**Does not:**
- Describes what the importer read from each file; a file it could not read is listed with its reason, not described.

**No scientific claim:** Describes the project's files as the copilot is told about them; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `title` | string |  |  |  | the project's name, for the header line when the files were sent with the call. In the app the open project's own title is used. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `text` | string |  | the project section (and, in the app, the readings section) exactly as the copilot receives it, one line per fact |
| `files` | number |  | how many files it describes |
| `unread` | any |  | files sent with the call that the importer could not read, each with its reason. They are not in the project, exactly as a file the app refuses at import is not |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "describe_project",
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

### enzyme_collection

**Enzyme collection**: _Which enzymes does this saved collection hold, which can the cut catalog resolve, and how often does each cut the open record?_

Resolve one of your saved enzyme collections to the enzyme names in it, so a later step can scan, digest or design with 'my Golden Gate set' by name instead of whatever happens to be selected. Names the collection, says which of its enzymes the cut catalog can resolve and which it cannot, and (when a record is open) how many times each one cuts it. Left unnamed it answers for the collection that is currently active, and says that is what it did.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- Enzyme names resolve against the bundled REBASE cut catalog.

**Does not:**
- A name the catalog does not hold is reported, never guessed.
- Counts cuts on the open record only.

**Validated:** against the reference implementation by 2 golden suites.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `name` | string |  |  |  | the collection to resolve, by the name it has in the Enzyme Collections panel. Left unset, the active collection is used; with none active, the whole catalog is in scope and this says so rather than returning an empty set. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `enzymes` | any |  | the enzyme names in the collection, ready to wire into any tool's `enzymes` parameter: the resolvable ones only, so a downstream digest never refuses on a name this step already knew was unusable |
| `collection` | string |  | the collection this answered for, or 'the whole catalog' when nothing is scoped |
| `count` | number |  | how many enzymes resolved · branch on this rather than counting the array |
| `unresolved` | any |  | names in the collection that the bundled cut catalog does not carry, usually a custom enzyme defined in the panel or a supplier spelling. Reported rather than dropped: a set that silently shrinks is the reason a digest comes back short |
| `census` | any |  | what this collection does to the open record, counted once: bases scanned, whether the scan wrapped the origin, names asked and resolved, total cuts, and how many enzymes cut it once, twice or more. Absent when nothing is open. This is the collection panel's own reading, so the sentence the door returns and the numbers it returns cannot disagree |
| `cutting` | any |  | per enzyme, how many times it cuts the OPEN record: absent when nothing is open, because a cut count with no molecule behind it is a number nobody asked for |
| `singleCutters` | any |  | the enzymes cutting the open record exactly once: the ones a linearization or a directional clone can use. Empty when nothing is open |
| `available` | any |  | every collection you have, by name, with its size and whether it is the active one, so a run that named the wrong collection can say what the right names were |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "enzyme_collection",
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

### get_open_record

**Get open record**: _Which record is open in the editor?_

Return the plasmid/sequence currently open in the editor. Emits it as a `record`, so it is the SOURCE node of a pipeline: wire its record into any downstream node's $subject.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Reads the editor's state; with nothing open there is no record.

**No scientific claim:** Hands on the open record unchanged; it computes nothing.

**Arguments**

_No arguments beyond the shared `_subject` and `_files`._

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the open sequence record (subject for downstream nodes) |
| `sequence` | string |  | the sequence 5'→3' |
| `length` | number | bp | length in bp |
| `name` | string |  | record name |
| `circular` | boolean |  | topology (true = circular) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "get_open_record",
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

### get_selection

**Get selection**: _What is the region selected on the canvas, as a record?_

The region selected on the canvas, as its own record. This is what makes a highlighted stretch a pipeline INPUT: wire its record into any node's subject and that step runs on the selection rather than on the whole molecule.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Reads the selection; with none there is no record.

**No scientific claim:** Hands on the selected region unchanged.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `reverse_complement` | boolean |  | `false` |  | emit the bottom strand of the selection (what a feature on the minus strand actually reads). |
| `pad` | number |  | `0` | 0–10000 | extend the selection by this many bases on each side, clamped to the molecule (or wrapped, on a circular one). In bp. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the selected region as a linear record (subject for downstream nodes) |
| `sequence` | string |  | the selected bases 5'→3' |
| `start` | number |  | 0-based start on the parent molecule |
| `end` | number |  | end on the parent, exclusive |
| `length` | number | bp | length in bp |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "get_selection",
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

### list_experiments

**List experiments**: _Which lab-notebook entries match this search, newest first?_

Your lab-notebook entries, newest first: id, title, tags, collection, when they changed, and the @plasmid / !action / &gel cross-references each one names. Filter by a tag, by collection, or by text in the title and body, so a run can find the entry it is continuing instead of starting a second one about the same experiment.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Only the notebook held in this browser.

**No scientific claim:** Lists the user's own notebook entries; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `search` | string |  |  |  | match on title or body text, case-insensitively. Left unset, every entry is listed. |
| `tag` | string |  |  |  | only entries carrying this tag. |
| `collection` | string |  |  |  | only entries filed in this collection. |
| `limit` | number |  | `20` | 1–200 | how many entries to return, newest first. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `entries` | any |  | the matching entries: id, title, tags, collection, created_at, updated_at, the three cross-reference lists and the body length. The BODY itself is not here: a notebook is long and a listing is for finding, so read one with the id this gives you |
| `count` | number |  | how many matched · branch on this rather than counting the array |
| `total` | number |  | how many entries the notebook holds in all, so a filter that matched nothing can say whether the notebook is empty or the filter was wrong |
| `collections` | any |  | every collection you have, with how many entries it holds |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_experiments",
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

### list_inventory

**List inventory**: _What is in my registry, where is it, and how much of it is left?_

What your lab registry holds: every entity with its accession, kind, amount, where it physically sits, its barcode and what it was made from, and which ones are at or below the minimum you set. Search the way you would in the panel: accession, name, kind, barcode, note, location path and field values, all terms matching. Use it before registering something to find out whether it is already there.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Only the registry held in this browser.

**No scientific claim:** Reports the user's own inventory; computes nothing about a molecule.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `search` | string |  | `""` |  | narrow to entities matching every term, over accession, name, kind, barcode, note, location path and declared field values. Left unset, everything is listed. |
| `lowOnly` | boolean |  | `false` |  | only entities at or below the minimum you set for them. An entity with no minimum or no recorded amount is never low, because absence is not zero. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `entities` | any |  | the matching entities, each with its accession, kind, amount, location path, barcode, declared fields, whether it is low, and the accessions it was made from |
| `count` | number |  | how many matched: branch on this rather than counting the array |
| `low` | any |  | the accessions at or below their minimum, so a run can re-order or warn without filtering the list again |
| `containers` | any |  | every container, with its grid, how many slots are filled, and what it sits inside: the places `place_entity` will accept |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_inventory",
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

### list_library

**List library**: _Which sequence documents does the project hold?_

List the project's sequence documents (id, name, length, topology, kind).

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Lists names and lengths; it opens nothing.

**No scientific claim:** Lists the project's documents; it computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `kind` | `"plasmid"` · `"fragment"` · `"amplicon"` · `"protein"` |  |  |  | restrict to one document kind (all kinds when unset). Kind is derived from the record itself: `amplicon` is provenance, not a file property, so documents read from disk are never classified as one. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `items` | any |  | the library entries |
| `count` | number |  | number of entries |
| `ids` | any |  | just the entry ids, in the same order: the list to scatter a per-document step over |
| `names` | any |  | just the entry names, in the same order |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_library",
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

### list_traces

**List traces**: _Which Sanger trace files does this project hold?_

List the Sanger trace files in this project (.ab1 / .abi / .scf / .ztr): the list a batch runs over. Wire its `names` into a trace reader's For-each so every read in the project is processed in one pipeline, instead of one node per read.

<sub>read-only · runs locally on the engine · long-running</sub>

**No scientific claim:** Lists the project's trace files; computes nothing.

**Arguments**

_No arguments beyond the shared `_subject` and `_files`._

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `names` | any |  | the trace file names, in project order: the list to scatter a trace reader over |
| `ids` | any |  | their project file ids, in the same order (unambiguous where two names match) |
| `count` | number |  | how many traces that is |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "list_traces",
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

### load_record

**Load record**: _What does a named project document hold, as a record?_

Read a CHOSEN project document as a record: the pipeline's data-reader source, for running on a specific file instead of whatever happens to be open in the editor. Wire its `record` into any downstream node's $subject.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Reads the stored document; it does not check it.

**No scientific claim:** Reads a stored document unchanged; it computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `document` | string | **yes** |  |  | the project document to read: its id, or its exact name (`list_library` lists them). |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `record` | object or null |  | the chosen document as a record (subject for downstream nodes) |
| `sequence` | string |  | the sequence 5'→3' |
| `length` | number | bp | length in bp |
| `name` | string |  | document name |
| `circular` | boolean |  | topology (true = circular) |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "load_record",
  "arguments": {
    "document": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### pick_first

**Pick first**: _Which branch of a conditional pipeline actually ran?_

Rejoin two branches: takes the outputs of several conditional steps and emits the first one that actually ran. This is how a two-way branch comes back together: wire both arms in, and whichever arm ran is what continues.

<sub>read-only · runs locally on the engine</sub>

**Does not:**
- Emits the first arm that ran; it does not compare the arms.

**No scientific claim:** Rejoins branches of a pipeline; it computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `values` | string[] |  |  |  | the branches to choose between, in preference order. Wire one output from each arm. |
| `fallback` | string |  |  |  | what to emit when NO branch ran. Leave empty to make that an error instead, which is usually what you want, because silently continuing with nothing is how a pipeline reports a result it never computed. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `value` | any |  | the first branch that produced anything |
| `record` | object or null |  | the same value when it is a record, so it can drive a downstream $subject |
| `index` | number |  | which branch it came from (0 = the first wired) |
| `ranCount` | number |  | how many branches produced anything. More than 1 means the conditions were not exclusive |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "pick_first",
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

### place_entity

**Place entity**: _Where is this entity, after moving it?_

Put a registered entity in a container, at a slot: Box 3 A4, or a shelf that has no slots. The slot names are the ones on the hardware (A1 to I9 for a 9 x 9 box, A1 to H12 for a 96-well plate). A slot the container has not got, a slot that already holds something, a kind the container does not take and a full container are each refused by name. Pass no container to take it out of wherever it is.

<sub>returns new records · runs locally on the engine</sub>

**Does not:**
- Writes to the registry held in this browser.

**No scientific claim:** Records where a sample sits in the user's own registry.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `id` | string | **yes** |  |  | the accession to move, as `register_entity` or `list_inventory` gives it. |
| `container` | string |  |  |  | the container to put it in, by its name or its id, as `list_inventory` lists them. Leave it out to take the entity out of wherever it is. |
| `slot` | string |  |  |  | the slot within the container, for a container with a grid. Leave it out for a shelf, which holds without slots. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `location` | string |  | where it now sits, as the whole path (`Freezer −80 › Box 3 › A4`), or empty when it was taken out |
| `free` | any |  | the slots still empty in that container, so a run placing several does not have to ask again between them |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "place_entity",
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

### plan_next_tools

**Plan next tools**: _Which tools can run on what this run produced, what would each add, and what is the shortest chain to the output I want?_

What can run next, and what each next step would add. Give it a tool whose run just finished (or the output types in hand) and it returns the tools whose own declared inputs those outputs fill, each with the parameter the wire lands on, the question that tool answers, its limits, what grades it, whether it is seeded, asynchronous, writing or leaving the machine, and which of its DECLARED data files the run in hand already read, so a step that would re-read the same table can be told apart. Few tools declare the data they read, so an empty list is no claim that a step brings independent evidence. Ask for a `target_type` and it returns the shortest chains of tools that reach it. The hand-offs are the workflow builder's own port graph, so a step it names is a wire the builder would draw.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- A hand-off is a declared domain-typed output meeting a declared input of the same type: the builder's own rule.
- What a candidate claims and reads is its own declared contract.

**Does not:**
- Only declared types: a tool whose parameter is untyped `json` accepts anything by the builder's rule, so those are listed apart and the type proves nothing about the hand-off.
- It ranks nothing: scientific usefulness is not a property of the graph, so the contract fields are reported for the caller to weigh.
- Shared evidence is shared data FILES, not shared assumptions.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `after` | string |  |  |  | the tool whose run just finished: its declared outputs are what is in hand. Leave unset and give `output_types` instead. |
| `output_types` | string[] |  |  |  | the port types in hand, when no single tool produced them (`record`, `sequence`, `sites`, `bands`, `starsites`, `counts`, `svg`, `series`, `matrix`, `protocol`, `codonTable`, `tree`, `alignment`, `variantSet`, `measurement`, `expressionTable`, `peptideEvidence`, `residueSites`, `structure`, `guideSet`, `molecule`, `allelicProfile`, `geneSet`, `cellTable`, `doseResponse`). |
| `target_type` | string |  |  |  | optional: the output type you want to reach. Returns the shortest chains of tools that get there. |
| `max_steps` | number |  | `3` | 1–6 | longest chain to consider when a `target_type` is given. |
| `read_only` | boolean |  | `false` |  | keep only steps that write nothing. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `count` | number |  | how many tools can consume these outputs by their declared types |
| `tools` | any |  | the candidates, in catalog order: the parameter each wire lands on, the question that tool answers, its limits, what grades it, and what it reads |
| `untyped` | any |  | tools declaring an untyped parameter the builder would let this be wired into: a wire the graph cannot vouch for |
| `paths` | any |  | the shortest chains of tools reaching `target_type`, when one was asked for |
| `outputs` | any |  | the types the walk started from |
| `port_types` | any |  | the carrier contract of every port type named in this answer: what it carries, the shape a producer fills, its defining format, and the carrier it refines |
| `message` | string |  | what was walked, in words |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "plan_next_tools",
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

### protein_topology

**Protein topology**: _Which residues of this protein are inside, in a transmembrane helix, or outside, by the HMM-TM model?_

Transmembrane topology of a protein by the HMM-TM 114-state hidden Markov model (JUCHMME, Bagos et al.), decoded residue by residue into inside / transmembrane-helix / outside runs. Reports the labelled path, the runs as residue spans, and the per-residue posterior. Needs the trained model, which the host loads once per session: this refuses by name when it has not been.

<sub>read-only · runs locally on the engine</sub>

**Assumes:**
- JUCHMME's trained 114-state model applies to this protein's family.
- The host has loaded the trained model; without it the tool says so.

**Does not:**
- A posterior per residue is the model's confidence, not an experimental topology.
- Signal peptides can be mistaken for helices, which the labelled path shows.

**Validated:** against the reference implementation by 1 golden suite.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `protein` | string | **yes** |  |  | the protein sequence (unambiguous one-letter codes); wire it from translate_sequence. |
| `decoding` | `"viterbi"` · `"posterior-viterbi"` · `"optimal-accuracy"` · `"n-best"` |  | `"viterbi"` |  | which decoder: 'viterbi' the single most probable state path (default, and the fast one); 'posterior-viterbi' and 'optimal-accuracy' re-decode over the posterior; 'n-best' beams over label SEQUENCES rather than states and is a genuinely different algorithm, and much slower on a long chain. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `path` | string |  | one label per residue, in sequence order |
| `segments` | any |  | runs of one label as 1-based inclusive residue spans |
| `helices` | number |  | how many runs are transmembrane helices: 0 means no helix was predicted, which for a cytosolic protein is the right answer and not a failure |
| `summary` | string |  | the topology in words: how many helices and which side the N-terminus is on, or that none was predicted |
| `logProb` | number |  | log probability of the decoded path, in nats |
| `decoding` | string |  | which decoder produced this path |
| `posterior` | any |  | per-residue posterior probability of each label: the confidence behind the path |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "protein_topology",
  "arguments": {
    "protein": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### record_experiment

**Record experiment**: _Write this text into the lab notebook._

Write what just happened into your lab notebook: a new entry, or more text appended to one you name. The body is markdown and its @plasmid / !action / &gel references are extracted as you write, so an entry made by a run is cross-linked exactly like one you typed, and carries the `automated` tag, so you can always tell which is which. Use it to end a pipeline with a record of itself instead of a reminder to write one.

<sub>returns new records · runs locally on the engine · long-running</sub>

**Does not:**
- Writes to the notebook held in this browser.

**No scientific claim:** Stores the user's text; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `title` | string |  |  |  | the entry title. A new entry needs one. On an append, giving a title RENAMES the experiment, so leave it out to keep the name it has. |
| `body_md` | string | **yes** |  |  | the entry body, markdown. `@plasmid-name`, `!action-id` and `&gel-id` references in it are extracted into the entry's cross-reference lists, which is what makes a notebook searchable by construct. |
| `entry_id` | string |  |  |  | append to this entry instead of creating one: the id `list_experiments` returns. A pipeline that runs twice should append to its own entry rather than leaving two. |
| `tags` | string[] |  |  |  | tags to file it under, beyond the `automated` tag every entry written here carries. |
| `collection` | string |  |  |  | file it in this collection, creating the collection if it does not exist: the notebook's own grouping, the same one the panel lists. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `entry_id` | string |  | the entry written · pass it back to append to this same experiment next time |
| `created` | boolean |  | true for a new entry, false when text was appended to an existing one |
| `title` | string |  | the title it now carries |
| `tags` | any |  | the tags as stored, including `automated`: the engine caps and cleans these, so read them back rather than assuming |
| `crossRefs` | any |  | the @plasmid / !action / &gel references the engine extracted from the body: empty lists are a real answer and mean the body named no construct, which is worth noticing in an entry about one |
| `collection` | string |  | the collection it is filed in, or an empty string when it is filed in none |
| `unresolved` | any |  | `{ references, citations }`: every `@` / `!` / `&` reference in the stored body that names nothing in this workspace, as written, and every citation key that is not a DOI, PMID or PMCID. Empty lists mean every reference resolves; fix and append when they are not. Null when the write ran without the check (a blocking workflow run) |
| `bodyChars` | number |  | the stored body length. The engine caps a body at 1,000,000 bytes, so a long append can be shorter here than what was sent: read it rather than assuming the write was whole |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "record_experiment",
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

### register_entity

**Register entity**: _What accession does this new entity get, and what does the registry now hold?_

Register something in your lab registry: a plasmid, a strain, an oligo tube, a prep: anything you want to find again. It gets a stable accession derived from the kind you name (a plasmid becomes PLA-0001), never reused. Say how much there is and in what unit, the barcode printed on the tube, and a minimum to be warned at. Register what a pipeline just made so the next person can find it.

<sub>returns new records · runs locally on the engine</sub>

**Does not:**
- Writes to the registry held in this browser.
- A barcode already on something else is refused rather than duplicated.

**No scientific claim:** Records an entity in the user's own registry.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `name` | string | **yes** |  |  | what you call it. |
| `kind` | string | **yes** |  |  | your own word for what this is: plasmid, strain, oligo, antibody. It also sets the accession prefix, so the same word always gives the same series. |
| `amount` | number |  |  |  | how much there is now; leave it out if it has not been measured. |
| `unit` | `"ng"` · `"µg"` · `"mg"` · `"g"` · `"nL"` · `"µL"` · `"mL"` · `"L"` · `"fmol"` · `"pmol"` · `"nmol"` · `"µmol"` · `"mmol"` · `"mol"` · `"vial"` · `"tube"` · `"plate"` |  |  |  | the unit the amount is in: ng, µg, mg, g, nL, µL, mL, L, fmol, pmol, nmol, µmol, mmol, mol, vial, tube, plate. |
| `barcode` | string |  | `""` |  | what is printed on the tube. Kept unique across the registry, so a clash is refused naming what already carries it. |
| `minimum` | number |  | `0` |  | warn when the amount falls to or below this. 0 is no minimum, and an entity without one is never low. |
| `minimumUnit` | `"ng"` · `"µg"` · `"mg"` · `"g"` · `"nL"` · `"µL"` · `"mL"` · `"L"` · `"fmol"` · `"pmol"` · `"nmol"` · `"µmol"` · `"mmol"` · `"mol"` · `"vial"` · `"tube"` · `"plate"` |  |  |  | the minimum’s unit. Left unset, it is the amount’s own unit. |
| `notes` | string |  | `""` |  | anything else worth finding it by. |
| `externalId` | string |  | `""` |  | the record this IS at its own authority, as a reference rather than a copy: taxon:559292, addgene:50005. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `id` | string |  | the accession it was given: wire this into `place_entity` or `use_entity` rather than searching for the name again |
| `entity` | any |  | the whole entity as the registry now holds it |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "register_entity",
  "arguments": {
    "name": "<string>",
    "kind": "<string>",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### remember_lab_preference

**Remember lab preference**: _Remember the polymerase, primer window and expression host this lab uses._

Remember what this lab uses, so the PCR program, primer design and codon optimization start on it: the polymerase, the primer length and GC windows, and the expression host. Use it when the user says what they use ("we use Q5", "our primers are 20 to 24 nt"). Saved where the user reads and edits it, Settings · Lab; each panel still says when it is showing the lab's choice, and a project can still choose otherwise. Enzyme supplier order is saved in Enzyme Collections, not here.

<sub>returns new records · runs locally on the engine</sub>

**Does not:**
- Stored in this browser.

**No scientific claim:** Stores the user's preferences; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `polymerase` | `"keep"` · `"taq"` · `"dbd"` |  | `"keep"` |  | the polymerase family the PCR program starts on, or `keep` to leave the saved one as it is. Values: keep (Keep as saved), dbd (Phusion / Q5 (DNA-binding domain)). |
| `polymerase_product` | `"generic"` · `"takara-taq"` · `"takara-ex-taq"` · `"takara-la-taq"` · `"takara-ex-premier"` · `"primestar-gxl"` · `"primestar-hs"` · `"primestar-max"` · `"primestar-longseq"` · `"cloneamp-hifi"` · `"speedstar-hs"` · `"terra-direct"` · `"titanium-taq"` · `"advantage-hd"` · `"qiagen-taq"` · `"qiagen-hotstartaq"` |  | `"generic"` |  | the cataloged product within that family, or `generic` for the preset alone. Values: generic (Generic preset (no datasheet)), takara-taq (Takara Bio · TaKaRa Taq / EmeraldAmp GT), takara-ex-taq (Takara Bio · TaKaRa Ex Taq / EmeraldAmp MAX), takara-la-taq (Takara Bio · TaKaRa LA Taq), takara-ex-premier (Takara Bio · TaKaRa Ex Premier), primestar-gxl (Takara Bio · PrimeSTAR GXL DNA Polymerase), primestar-hs (Takara Bio · PrimeSTAR HS DNA Polymerase), primestar-max (Takara Bio · PrimeSTAR Max DNA Polymerase Ver.2), primestar-longseq (Takara Bio · PrimeSTAR LongSeq DNA Polymerase), cloneamp-hifi (Takara Bio · CloneAmp HiFi PCR Premix), speedstar-hs (Takara Bio · SpeedSTAR HS DNA Polymerase), terra-direct (Takara Bio · Terra PCR Direct Polymerase Mix), titanium-taq (Takara Bio · Titanium Taq DNA Polymerase), advantage-hd (Takara Bio · Advantage HD Polymerase Mix), qiagen-taq (QIAGEN · Taq DNA Polymerase), qiagen-hotstartaq (QIAGEN · HotStarTaq DNA Polymerase). Only when polymerase is not keep. |
| `primer_length_min` | number |  |  | ≥ 1 | shortest primer, nt. |
| `primer_length_max` | number |  |  | ≥ 1 | longest primer, nt. |
| `primer_gc_min` | number |  |  | 0–100 | lowest primer GC, %. |
| `primer_gc_max` | number |  |  | 0–100 | highest primer GC, %. |
| `expression_host` | string |  |  |  | the organism codon optimization targets: a scientific name or an NCBI taxonomy id. |
| `clear` | (`"polymerase"` · `"primer_length"` · `"primer_gc"` · `"expression_host"`)[] |  |  |  | preferences to forget, so those panels start on their own defaults again. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `preferences` | any |  | every lab preference as saved after this call; null where none is set |
| `changed` | any |  | which preferences this call set or cleared |
| `reading` | string |  | the saved preferences in one sentence, as the assistant reads them each turn |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "remember_lab_preference",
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

### save_enzyme_collection

**Save enzyme collection**: _Save these enzymes as a named collection._

Save a set of enzymes as a named collection in your Enzyme Collections panel, so a scan that found the enzymes worth keeping ends by keeping them instead of asking you to retype the list. Every name is checked against the cut catalog first and an unknown one refuses the whole save by name, because a collection that silently lost two enzymes is worse than one that was never made. An existing collection is never overwritten unless you say so.

<sub>returns new records · runs locally on the engine</sub>

**Does not:**
- Names the catalog cannot resolve are kept and reported.

**No scientific claim:** Stores the user's choice of enzymes; computes nothing.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `name` | string | **yes** |  |  | what to call the collection, as it will read in the panel. |
| `enzymes` | string[] | **yes** |  |  | the enzyme names to save: wire these from a scan (enzyme_cut_counts, digest_fragments) or from enzyme_collection rather than typing them, so the set is one the engine has already resolved. |
| `replace` | boolean |  | `false` |  | overwrite a collection that already has this name. Left false, a name clash refuses and says which collection it would have replaced. |
| `activate` | boolean |  | `true` |  | make it the active collection, which is what the panel does when you create one: every enzyme parameter that is left unset then scopes to it. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `collection` | string |  | the name it was saved under |
| `count` | number |  | how many enzymes it holds |
| `created` | boolean |  | true for a new collection, false when an existing one of the same name was replaced |
| `enzymes` | any |  | the names as saved, de-duplicated in the order given: wireable straight into a scan |
| `active` | boolean |  | whether this collection is now the one an unset enzyme parameter resolves to |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "save_enzyme_collection",
  "arguments": {
    "name": "<string>",
    "enzymes": [],
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---

### use_entity

**Use entity**: _How much of this is left after the run used some of it?_

Take an amount out of a registered entity (because a step used it) or transfer it into another entity, which records that the receiver came from the source. Units convert within mass, volume, moles and counts; taking more than is left is refused with how much there is. This is how an inventory stays true after a pipeline has run.

<sub>returns new records · runs locally on the engine</sub>

**Does not:**
- Writes to the registry held in this browser.
- A volume is never converted to a mass: that needs a concentration you state.

**No scientific claim:** Updates amounts in the user's own registry.

**Arguments**

| Argument | Type | Required | Default | Range | Description |
|---|---|---|---|---|---|
| `id` | string | **yes** |  |  | the accession to take from. |
| `amount` | number | **yes** |  |  | how much to take out. |
| `unit` | `"ng"` · `"µg"` · `"mg"` · `"g"` · `"nL"` · `"µL"` · `"mL"` · `"L"` · `"fmol"` · `"pmol"` · `"nmol"` · `"µmol"` · `"mmol"` · `"mol"` · `"vial"` · `"tube"` · `"plate"` | **yes** |  |  | the unit it is in. |
| `into` | string |  |  |  | the accession to transfer it into. Left out, the amount is used up; given, the total is conserved and the receiver records that it came from the source. |

Plus [`_subject` and `_files`](../protocol.md#naming-the-molecule-_subject), shared by every tool that acts on a record.

<details><summary><b>Output</b> (<code>structuredContent</code>)</summary>

| Field | Type | Unit | Description |
|---|---|---|---|
| `left` | any |  | what the source holds now, as a value and its unit |
| `low` | boolean |  | whether the source is now at or below the minimum set for it: the moment to re-order, reported from the same rule the panel marks with |
| `received` | any |  | what the receiving entity holds now, when the amount was transferred rather than used up |

</details>

<details><summary><b>Minimal call</b></summary>

```json
{
  "name": "use_entity",
  "arguments": {
    "id": "<string>",
    "amount": "<number>",
    "unit": "ng",
    "_subject": {
      "sequence": "<bases, or use accession / sample / file>"
    }
  }
}
```

</details>

[↑ top](#contents)

---
