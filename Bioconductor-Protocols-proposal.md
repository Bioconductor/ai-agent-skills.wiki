# Bioconductor Protocols: Architecture Design

---

## Vocabulary

| Term | Meaning |
|---|---|
| **Atomic protocol** | Smallest independently citable method unit (e.g., "compute read coverage") |
| **Collection** | A versioned, DOI-minted group of related atomic protocols (e.g., "Bioconductor HowTos") |
| **Workflow** | A named, ordered composition of atomic protocols forming a complete analysis |
| **Agent skill** | Orchestration logic in `bioconductor/ai-agent-skills` telling the agent *how* to find and invoke protocols |
| **Protocol repository** | Any GitHub repo publishing a conforming `PROTOCOLS.yaml` index (Phase 2+) or `PROTOCOLS.md` table (Phase 1) |
| **Trust score** | Multi-dimensional quality signal (review tier + popularity) displayed to the user |

---

## Repository Layout: `bioconductor/protocols`

```
bioconductor/protocols/
│
├── collections/
│   └── bioc-howtos/                     ← pilot collection
│       ├── COLLECTION.yaml              ← collection-level metadata + DOI
│       ├── compute-read-coverage/
│       │   ├── protocol.md              ← method content + embedded references
│       │   └── metadata.yaml            ← protocol-level metadata
│       ├── extract-promoter-sequences/
│       │   ├── protocol.md
│       │   └── metadata.yaml
│       └── ...                          ← 11 more protocols
│
├── workflows/                           ← future: composed sequences
│
├── PROTOCOLS.md                         ← Phase 1: human-readable index (hand-maintained)
├── PROTOCOLS.yaml                       ← Phase 2+: machine-readable index (CI-generated)
├── PROTOCOL_STANDARD.md                 ← format specification
├── registry.yaml                        ← registered community protocol repos
└── scripts/
    ├── update-popularity.R              ← Phase 2: scheduled citation + download stats refresh
    ├── generate-protocols-yaml.R        ← Phase 2: generates PROTOCOLS.yaml from metadata.yaml files
    ├── export-protocolsio.R             ← Phase 3: export to protocols.io
    └── validate-protocol.R             ← CI validation script (Phase 1)
```

---

## DOI Model

### Primary: per-collection DOI via GitHub Release → Zenodo

A **collection** is the primary citable unit. Publishing is **semi-manual**: a maintainer creates a GitHub release, which triggers the Zenodo webhook and auto-deposits a new version.

```
Maintainer creates GitHub Release v1.0.0
  → Zenodo webhook fires automatically
  → New Zenodo deposit created
  → Concept DOI:   10.5281/zenodo.XXXXXXX   ← always resolves to latest version
  → Version DOI:   10.5281/zenodo.YYYYYYY   ← frozen snapshot of this release
```

The **concept DOI** is what you put in a paper's methods section — it is stable across collection updates. The **version DOI** is what you record in `COLLECTION.yaml` and in reproducibility logs to pin an exact snapshot.

### Citing a specific protocol within a collection

DOI fragments (`#anchor`) are **not standard and not reliable** — browsers strip them before the DOI proxy sees them, and Zenodo landing pages have no such anchors. Instead, a specific protocol is identified by:

1. **In prose / methods section**: name the protocol explicitly alongside the collection DOI
   > *"Following the 'Compute Per-Base Read Coverage' protocol (Morgan et al., Bioconductor HowTos v1.0.0, doi:10.5281/zenodo.XXXXXXX)"*

2. **Machine-parseable**: the `protocol-id` field in metadata — agents use this for structured citation output, not appended to the DOI

3. **Stable versioned URL** (human-navigable, not a DOI):
   `https://github.com/bioconductor/protocols/tree/v1.0.0/collections/bioc-howtos/compute-read-coverage/protocol.md`
   This is recorded in `metadata.yaml` as `github-url` at release time.

### Optional: per-protocol DOI

High-impact or independently submitted protocols may receive their own DOI via:
- **protocols.io**: export and publish → `dx.doi.org/10.17504/protocols.io.XXXXX` (own DOI per protocol, no collection needed)
- **F1000Research / JOSS**: full peer-review submission → journal DOI
- **Zenodo individual upload**: upload `protocol.md` + `metadata.yaml` alone → individual DOI

When a protocol has its own DOI, it is recorded in `metadata.yaml` as `doi.individual` and the agent cites it directly. The collection DOI is then supplementary.

### Collection versioning

When **any** atomic protocol changes (even a single protocol update), the collection is re-released as a new GitHub release, generating a new version DOI. The concept DOI is unaffected. Individual protocols carry their own `version` field in `metadata.yaml` so readers can see which protocol version they are using within a given collection release.

### Pilot: bioc-howtos collection

The 13 existing how-tos become the `bioc-howtos` collection. First GitHub release → first Zenodo DOI. Authors credited per-protocol in `metadata.yaml`.

---

## Metadata Schema (v0.1)

### `COLLECTION.yaml` — collection-level

```yaml
collection-id: bioc-howtos
title: "Bioconductor HowTos"
description: "Atomic protocols for common Bioconductor genomics tasks"
version: 1.0.0
date: 2026-07-20
authors:
  - name: "Bioconductor Community"
    url: https://bioconductor.org
doi:
  zenodo-concept: ~           # filled after first Zenodo deposit
  zenodo-version: ~           # version-specific DOI
license: CC-BY-4.0
protocols-io-collection: ~   # protocols.io collection ID if mirrored there
bioc-release: "3.21"
```

### `metadata.yaml` — per atomic protocol

```yaml
protocol-id: compute-read-coverage
title: "Compute Per-Base Read Coverage from a BAM File"
version: 1.0.0
date: 2026-07-20
collection: bioc-howtos        # must match parent collection-id

authors:
  - name: "Martin Morgan"
    orcid: "0000-0002-5874-8148"
    affiliation: "Roswell Park Comprehensive Cancer Center"

license: CC-BY-4.0             # inherited from collection if absent

doi:
  individual: ~                # null unless this protocol has its own DOI
  collection: ~                # filled from COLLECTION.yaml at release time
  fragment: compute-read-coverage
  protocols-io: ~              # dx.doi.org/10.17504/protocols.io.XXX if mirrored

# Composability
inputs:
  - type: BAM file
    description: "Aligned sequencing reads (.bam + .bai index)"
outputs:
  - type: RleList
    description: "Per-base read depth, one Rle per chromosome"
requires-protocols: []         # protocol-ids this one builds on

# Trust
trust:
  tier: 4                      # 1-5 (see trust model below)
  tier-label: bioconductor-approved
  peer-review-doi: ~           # journal DOI if tier 5
  peer-review-venue: ~         # e.g. "F1000Research Bioconductor channel"

# Popularity (updated by scheduled job — never edited manually)
popularity:
  protocol-doi-citations: 0           # Crossref citations of doi.individual (if set)
  cited-paper-citations: 0           # sum of Crossref citations of papers in References
  bioc-package-downloads:            # BiocPkgTools::biocDownloadStats()
    GenomicAlignments: 0
  cran-package-downloads: {}         # cranlogs API
  popularity-updated: ~             # ISO date of last update

# Provenance
provenance:
  source: hand-authored              # hand-authored | community | text-mined (future)

# Discovery
category: genomics
tags: [bam, coverage, GenomicAlignments, sequencing]
packages:
  bioconductor: [GenomicAlignments, pasillaBamSubset]
  cran: []
bioc-release: "3.21"
```

---

## Protocol Content Format: `protocol.md`

Compatible with protocols.io step-by-step structure:

```markdown
---
# Frontmatter is minimal — full metadata lives in metadata.yaml
protocol-id: compute-read-coverage
collection: bioc-howtos
---

# Compute Per-Base Read Coverage from a BAM File

Brief overview (1-2 sentences).

## Materials (R Packages)

<!-- Maps to protocols.io "reagents/materials" section -->
- `GenomicAlignments` (Bioconductor) — [10.18129/B9.bioc.GenomicAlignments](https://doi.org/10.18129/B9.bioc.GenomicAlignments)
- `pasillaBamSubset` (Bioconductor, example data)

## Steps

### Step 1: Load reads from a BAM file

...code and explanation...

### Step 2: Compute genome-wide coverage

...

### Step 3: Extract coverage for a specific chromosome

...

## Notes

- `coverage()` and `slice()` are generic functions...

## References

<!-- DOI-keyed list — agents must propagate these as Level 2 citations -->
- doi:10.1371/journal.pcbi.1003118  Lawrence et al. 2013, *PLOS Comp Biol* — GenomicRanges
- doi:10.18129/B9.bioc.GenomicAlignments  Morgan et al. — GenomicAlignments package
```

### Why this structure is protocols.io-compatible

protocols.io protocols have: **title → description → materials → step list → notes → references**. The `protocol.md` sections map directly:

| `protocol.md` section | protocols.io field |
|---|---|
| `# Title` | `title` |
| Opening paragraph | `description` |
| `## Materials` | `reagents` (repurposed for packages) |
| `## Steps / ### Step N` | `steps[]` (ordered list) |
| `## Notes` | `guidelines` |
| `## References` | `bibliography` |

An export script (`scripts/export-protocolsio.R`) converts `protocol.md` + `metadata.yaml` → protocols.io JSON payload for API upload. This keeps GitHub as the source of truth while protocols.io becomes a publication/discovery mirror with its own DOI.

---

## Trust Model

### Tier definition

| Tier | Label | Entry criteria |
|---|---|---|
| **5** | `journal-reviewed` | Published in F1000Research, JOSS, protocols.io (with editorial review), or equivalent |
| **4** | `bioconductor-approved` | Merged into `bioconductor/protocols` via PR with human review + CI pass |
| **3** | `community-registered` | In a repo listed in `registry.yaml`; schema-valid |
| **2** | `conforming-unregistered` | Valid `PROTOCOLS.json` found by user-provided URL; not in registry |
| **1** | `unverified` | Referenced but not schema-validated |

The 13 pilot how-tos start at **tier 4** (bioconductor-approved) as they are being migrated under maintainer oversight.

### Popularity signals (public, no telemetry)

| Signal | Source | API / tool |
|---|---|---|
| `protocol-doi-citations` | Citations of this protocol's individual DOI | Crossref REST API / OpenAlex |
| `cited-paper-citations` | Sum of citations of papers listed in `## References` | Crossref REST API |
| `bioc-package-downloads` | Monthly downloads of Bioconductor packages listed in `packages.bioconductor` | `BiocPkgTools::biocDownloadStats()` or `http://bioconductor.org/packages/stats/bioc/bioc_pkg_stats.tab` |
| `cran-package-downloads` | Monthly downloads of CRAN packages listed in `packages.cran` | `cranlogs` JSON API: `https://cranlogs.r-pkg.org/downloads/total/last-month/{pkg}` |

`cited-paper-citations` is a proxy for the intellectual lineage of the protocol — if the papers it implements are widely cited, the method is well-established even if the protocol document itself is new.

A **scheduled GitHub Action** (`update-popularity.yml`, runs monthly) calls `scripts/update-popularity.R`, updates `popularity.*` fields in each `metadata.yaml`, and opens a PR for automatic merge if CI passes.

### Trust display to user

Agents surface trust when presenting a protocol:

```
Protocol: "Compute Per-Base Read Coverage"
  Tier:       ████████░░  bioconductor-approved (4/5)
  Popularity: package downloads 142k/month (GenomicAlignments)
              method citations ~847 (Lawrence et al. 2013)
  Collection DOI: 10.5281/zenodo.XXXXXXX  (Bioconductor HowTos v1.0.0)
  Individual DOI: none (consider protocols.io submission)
```

---

## Two-Level Citation Mandate

Every time an agent applies a protocol, it **must** emit both levels:

```markdown
## Method Provenance

### Protocol Citation (Level 1)
Following: Morgan M et al. "Compute Per-Base Read Coverage from a BAM File"
Collection: *Bioconductor HowTos* v1.0.0, protocol: compute-read-coverage
Collection DOI: https://doi.org/10.5281/zenodo.XXXXXXX
Versioned URL: https://github.com/bioconductor/protocols/tree/v1.0.0/collections/bioc-howtos/compute-read-coverage/protocol.md
Trust tier: 4 — bioconductor-approved
License: CC-BY-4.0

### Primary Literature to Cite (Level 2)
This protocol implements methods from:
- Lawrence M et al. (2013). "Software for Computing and Annotating Genomic Ranges."
  PLOS Computational Biology. https://doi.org/10.1371/journal.pcbi.1003118
- Morgan M et al. GenomicAlignments R/Bioconductor package.
  https://doi.org/10.18129/B9.bioc.GenomicAlignments
```

Level 2 citations are extracted from the `## References` section of `protocol.md`. Their DOIs are machine-parseable, so agents can format them in any citation style (APA, Vancouver, BibTeX, etc.) on request.

---

## The `bioc-protocol-runner` Skill (`bioconductor/ai-agent-skills`)

This is the **only** protocol-related artifact in `bioconductor/ai-agent-skills`. It contains no protocol content — only the logic to **find, evaluate, apply, and cite** protocols from a federated network of repositories.

The analogy: the skill is like `R` itself; protocol repositories are like CRAN/Bioconductor. The runner knows how to discover and run packages; the content lives elsewhere.

---

### The Protocol Index: Phased Approach

The runner needs a way to discover what protocols exist in a repository. The format evolves across phases to balance simplicity now with federation later.

#### Phase 1: `PROTOCOLS.md` — hand-maintained markdown table

For the pilot, `PROTOCOLS.md` is the index. It already exists as the human-readable catalog and is updated by the maintainer when adding protocols. **No CI generation needed.** An LLM agent can parse a markdown table reliably.

```markdown
<!-- PROTOCOLS.md — hand-maintained in bioconductor/protocols -->
| protocol-id | title | tags | category |
|---|---|---|---|
| compute-read-coverage | Compute Per-Base Read Coverage | bam, coverage | genomics |
| extract-promoter-sequences | Extract Promoter Sequences | promoter, BSgenome | genomics |
```

The runner fetches this file and uses it as the discovery index. For a centrally-maintained single-collection pilot with one maintainer, this is sufficient.

#### Phase 2+: `PROTOCOLS.yaml` — CI-generated per repository

Once federation opens (multiple community repos, frequent additions), hand-maintaining PROTOCOLS.md becomes a merge-conflict bottleneck. Each repo switches to a CI-generated `PROTOCOLS.yaml`:

```yaml
# PROTOCOLS.yaml — auto-generated by generate-protocols-yaml.R on push to main
spec-version: "1.0"
collection-id: bioc-howtos
title: "Bioconductor HowTos"
collection-doi: 10.5281/zenodo.XXXXXXX
trust-tier: 4
license: CC-BY-4.0
protocols:
  - protocol-id: compute-read-coverage
    title: "Compute Per-Base Read Coverage from a BAM File"
    version: "1.0.0"
    tags: [bam, coverage, GenomicAlignments, sequencing]
    category: genomics
    packages:
      bioconductor: [GenomicAlignments]
      cran: []
    individual-doi: ~
    protocol-url: https://raw.githubusercontent.com/bioconductor/protocols/main/collections/bioc-howtos/compute-read-coverage/protocol.md
    metadata-url: https://raw.githubusercontent.com/bioconductor/protocols/main/collections/bioc-howtos/compute-read-coverage/metadata.yaml
```

The CI workflow (`generate-protocols-yaml.R`) walks all `collections/*/metadata.yaml` files and assembles this index on every push to `main`. **The `protocols-template` repo ships this workflow pre-configured**, so community contributors get it automatically when they fork the template.

**Who generates it**: Each contributor repo generates its own `PROTOCOLS.yaml` using the template's CI. This is what makes federation real — the runner fetches each repo's own index independently. Without per-repo generation, every protocol would still require a PR to the central repo.

Key design choices:
- `trust-tier` is set at collection level; individual protocols cannot self-declare a higher tier than their collection
- URLs point to `main` for discovery; the runner records the exact URL it fetched in the provenance block for reproducibility
- YAML is consistent with `metadata.yaml`, `registry.yaml`, and `COLLECTION.yaml` throughout the project

---

### The Federated Registry

The **central registry** lives in `bioconductor/protocols/registry.yaml`. It maps protocol repositories to their index URL and assigns a trust tier:

```yaml
# registry.yaml — maintained in bioconductor/protocols
registries:
  - name: bioconductor/protocols
    description: "Official Bioconductor protocols (bioc-howtos and future collections)"
    index-url: https://raw.githubusercontent.com/bioconductor/protocols/main/PROTOCOLS.md  # Phase 1
    # index-url: https://raw.githubusercontent.com/bioconductor/protocols/main/PROTOCOLS.yaml  # Phase 2+
    trust-tier: 4                       # bioconductor-approved
    approved-by: bioconductor-core

  - name: waldronlab/protocols          # Phase 2+ example
    description: "Waldron Lab multi-omics analysis protocols"
    index-url: https://raw.githubusercontent.com/waldronlab/protocols/main/PROTOCOLS.yaml
    trust-tier: 3                       # community-registered
    approved-by: levi-waldron
    registered-date: 2026-09-01
```

Adding a repository to the registry requires a PR to `bioconductor/protocols`. In Phase 2+, CI validates that the `PROTOCOLS.yaml` is schema-valid before the PR can merge. This PR review is the lightweight human gate for tier-3 status.

**Unregistered repositories** can still be used by providing their index URL directly to the agent — they receive tier 2 trust and the agent warns the user.

---

### How community members create their own protocol collection

The path for a lab, working group, or individual contributor:

```
1. Fork bioconductor/protocols-template (Phase 2+)
   Pre-configured with:
   - CI: validate-protocol.R (runs on every PR)
   - CI: generate-protocols-yaml.R (runs on push to main → commits PROTOCOLS.yaml)
   - Zenodo GitHub integration setup instructions
   - PROTOCOL_STANDARD.md reference

2. Add protocols following PROTOCOL_STANDARD.md
   (same protocol.md + metadata.yaml format)

3. Create a GitHub release → Zenodo auto-deposits → collection gets a DOI

4. OPTIONAL: Open a PR to bioconductor/protocols/registry.yaml
   to register at tier 3 (community-registered)
   CI validates PROTOCOLS.yaml schema → human approves PR

5. OPTIONAL: Submit individual protocols to protocols.io or F1000Research
   → individual DOIs → upgrade to tier 5
```

Contributors who don't want to maintain a full repo can submit protocols via PR directly to `bioconductor/protocols` — these get tier-4 status after human review, with no CI setup required on their part.

---

### `bioc-protocol-runner` skill step-by-step logic

This is what the SKILL.md instructs the agent to do:

```
1. DISCOVER
   Phase 1:
   a. Fetch PROTOCOLS.md from bioconductor/protocols (single source)
   b. Parse the markdown table to get protocol list

   Phase 2+:
   a. Fetch registry.yaml from bioconductor/protocols
   b. For each registered entry, fetch its PROTOCOLS.yaml
   c. If user has provided additional index URLs, fetch those too (tier 2)
   d. Merge all protocol entries into a single ranked list

2. MATCH
   a. Match user's stated task to protocols by: title keywords, tags, category
   b. Filter by trust floor (default: tier 4; user can lower)
   c. If multiple matches, rank by: trust tier (desc) then cited-paper-citations (desc)

3. PRESENT
   a. Show top 1-3 matches with trust display (tier label + popularity signals)
   b. For each: title, collection, DOI, version, brief description
   c. Ask user to confirm selection (or proceed if only one good match)
   d. WARN if selected protocol is below tier 4

4. FETCH
   a. Fetch the selected protocol.md from its protocol-url
   b. Fetch metadata.yaml from its metadata-url
   c. Parse ## References section for Level 2 DOIs
   d. Record the exact URL and fetch timestamp in the provenance block

5. CITE
   a. Emit the full Method Provenance block (Level 1 + Level 2) BEFORE executing any steps
   b. This block is the reproducibility record; user should save it

6. EXECUTE
   a. Follow protocol steps in order
   b. Adapt code to user's actual file paths, organism, parameters
   c. If a step cannot be followed exactly, note the departure inline

7. RECORD DEPARTURES
   a. After execution, emit a "Departures from protocol" section listing
      any deviations (different package version, different parameter, etc.)
   b. Departures are normal and expected — the record is what matters
```

### Configurable trust floor

```yaml
# Per-user or per-repo configuration (e.g. in .github/bioc-protocol.yaml)
bioc-protocol-runner:
  trust-floor: 4                    # default: bioconductor-approved
  extra-registries:                 # Phase 2+: additional index URLs to search
    - https://raw.githubusercontent.com/waldronlab/protocols/main/PROTOCOLS.yaml
  allow-unregistered: false         # if true, user can provide ad-hoc URLs (tier 2)
  citation-style: apa               # apa | vancouver | bibtex | plain
```

---

## protocols.io Integration

### Strategy: GitHub as source of truth, protocols.io as publication mirror

```
bioconductor/protocols (GitHub)
  ↓  scripts/export-protocolsio.R
protocols.io collection
  → DOI: dx.doi.org/10.17504/protocols.io.XXXXX (per-protocol)
  → Indexed in protocols.io search
  → Citable independently of GitHub/Zenodo
```

### Compatibility mapping

The export script handles:
- Converting `## Materials` packages → protocols.io reagents (software type)
- Converting `### Step N: Title` → protocols.io `steps[n]` objects
- Mapping `## References` DOIs → protocols.io bibliography entries
- Setting `authors`, `keywords`, `guidelines` from `metadata.yaml`

### Benefit

Authors who prefer protocols.io as their primary citation venue (especially those publishing in bioRxiv/journals that already reference protocols.io DOIs) can get a `dx.doi.org/10.17504/protocols.io.XXXXX` URL. This is recorded in `metadata.yaml` `doi.protocols-io`.

---

## Phased Roadmap

### Phase 1 — Foundation (pilot: bioc-howtos collection)

**`bioconductor/protocols` repo**
1. Create repo
2. Migrate 13 how-tos → `collections/bioc-howtos/` with `protocol.md` + `metadata.yaml` per protocol
3. Write `COLLECTION.yaml` for bioc-howtos; add author ORCIDs
4. Write and run CI: `validate-protocol.R` (schema validation on every PR)
5. Set up Zenodo GitHub integration → first collection DOI on first release
6. Publish `PROTOCOL_STANDARD.md` (format spec + contributor guide)
7. Hand-maintain `PROTOCOLS.md` table as the discovery index (updated per PR)
8. `registry.yaml` with single entry: `bioconductor/protocols` pointing to `PROTOCOLS.md`

**`bioconductor/ai-agent-skills` repo**
9. Rename/replace `bioc-howto` skill → `bioc-protocol-runner` SKILL.md
10. Phase 1 DISCOVER logic: fetch `PROTOCOLS.md` from `bioconductor/protocols`, parse table
11. Implement steps 2-7 (Match → Present → Fetch → Cite → Execute → Record)
12. Default trust floor: tier 4

### Phase 2 — Index Automation, Popularity, Composability & Community

13. Write `generate-protocols-yaml.R` — walks `collections/*/metadata.yaml`, emits `PROTOCOLS.yaml`
14. Add GitHub Actions workflow: runs on push to main, commits generated `PROTOCOLS.yaml`
15. Update `registry.yaml` to point to `PROTOCOLS.yaml` instead of `PROTOCOLS.md`
16. Update runner DISCOVER logic to handle both `PROTOCOLS.md` (legacy) and `PROTOCOLS.yaml`
17. Implement `update-popularity.R` scheduled Action (Crossref + BiocPkgTools + cranlogs)
18. Add `inputs:` / `outputs:` / `requires-protocols:` to all metadata (composability)
19. Publish `protocols-template` repo (includes validate + generate CI workflows + Zenodo setup)
20. Open `registry.yaml` to community PRs; CI validates submitted `PROTOCOLS.yaml`
21. Configurable trust floor + `extra-registries` in `bioc-protocol-runner`

### Phase 3 — protocols.io Mirror

22. Build `export-protocolsio.R` — convert format + push to protocols.io via API (semi-manual)
23. Record `doi.protocols-io` in metadata for exported protocols
24. Citation output: prefer individual DOI (protocols.io/journal) when present over collection DOI

### Phase 4 — Federation & Peer Review

25. Publish `PROTOCOLS.yaml` spec as a community standard
26. F1000Research submission guidance: tier-4 → tier-5 upgrade path documented
27. Workflow DOIs: metadata schema + Zenodo deposit for composed workflows
28. Vanity redirect service: `protocols.bioconductor.org/{id}` → versioned GitHub URL

### Deferred

- Literature text-mining pipeline (after community protocols established)
- Agent invocation telemetry (if ever — current plan: public signals only)

---

## Open Questions (Narrowed)

> [!NOTE]
> **protocols.io publishing cadence**: Since protocols.io requires OAuth 2.0 for writes, the export step is semi-manual for the pilot (maintainer runs `scripts/export-protocolsio.R` and authenticates). A GitHub Action with a stored API token can automate this later. The priority for Phase 1 is format compatibility; automated publishing is Phase 3.

> [!NOTE]
> **`cited-paper-citations` as the primary early popularity signal**: New Zenodo DOIs start at 0 citations, so `protocol-doi-citations` will be 0 for all pilot protocols initially. `cited-paper-citations` (citation counts of the papers in `## References`) is the most meaningful popularity signal from day one — it reflects the established track record of the underlying science.

> [!NOTE]
> **Stable short URLs for protocols**: Versioned GitHub URLs are long. A vanity redirect service (e.g., `protocols.bioconductor.org/howtos/compute-read-coverage` → latest GitHub URL) would make methods sections cleaner. This is independent of DOIs and could be implemented as a simple GitHub Pages redirect. Deferred to Phase 4.
