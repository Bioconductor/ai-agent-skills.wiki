# Bioconductor Protocols: Architecture Design

> **Status**: Revised 2026-08-08. This document supersedes the original proposal and incorporates all resolved design decisions. See [Decision Log](#decision-log) for the complete record.

---

## Vocabulary

| Term | Meaning |
|---|---|
| **Atomic protocol** | Smallest independently citable method unit (e.g., "compute read coverage") |
| **Workflow** | A named, ordered composition of atomic protocols forming a complete analysis |
| **Agent skill** | Orchestration logic in `bioconductor/ai-agent-skills` telling the agent *how* to find and invoke protocols |
| **Protocol repository** | Any GitHub repo publishing a conforming `PROTOCOLS.yaml` index |
| **Trust tier** | 1-5 quality signal (review tier) displayed to the user |

---

## Decision Log

All conflicts between this proposal and the implementation plan have been resolved.

| # | Decision | Resolution |
|---|----------|-----------|
| 1 | Primary repository | `waldronlab/ai-agent-protocols` |
| 2 | Hierarchy | Two-level: repository → protocol (no collection layer) |
| 3 | File structure | Single file with YAML frontmatter (`protocol.md`) |
| 4 | YAML field naming | snake_case |
| 5 | Federation registry | `registry.yaml` in the protocols repo |
| 6 | Dependency references | name + repository + version (cross-repo capable) |
| 7 | Index format | `PROTOCOLS.yaml` (CI-generated) |
| 8 | bioc-howto migration | No — start fresh, keep `bioc-howto` skill as-is |
| 9 | Dependency semantics | Execution (sequential); agent manages data flow |
| 10 | Dependency depth (Phase 1) | Single-level only |
| 11 | Trust metrics | Centrally computed by CI/CD; deferred to future release |
| 12 | DOI taxonomy | `protocol_doi`, `repository_doi`, `publication_doi`, `citations` |
| 13 | ADR split | Federation model in `ai-agent-skills`; protocol standard in `ai-agent-protocols` |

---

## Repository Layout: `waldronlab/ai-agent-protocols`

```
waldronlab/ai-agent-protocols/
│
├── docs/
│   └── adr/
│       └── 0001-protocol-standard.md ← protocol format & trust model decisions
│
├── protocols/
│   ├── quality-control-16s/
│   │   └── protocol.md              ← method content + YAML frontmatter
│   ├── taxonomic-classification/
│   │   └── protocol.md
│   └── ...
│
├── PROTOCOLS.yaml                    ← CI-generated machine-readable index
├── PROTOCOL_STANDARD.md             ← format specification & contributor guide
├── registry.yaml                     ← registered community protocol repos
│
├── scripts/
│   ├── validate-protocol.R          ← CI validation script
│   └── generate-protocols-yaml.R    ← generates PROTOCOLS.yaml from frontmatter
│
└── .github/
    └── workflows/
        ├── validate.yml              ← runs on PR
        └── generate-index.yml        ← runs on push to main
```

---

## ADR Split

Architectural decisions are split between the two repositories based on ownership:

| ADR | Repository | Scope |
|-----|-----------|-------|
| `docs/adr/0002-federated-protocol-repositories.md` | `bioconductor/ai-agent-skills` | Federation model, runner skill contract, citation mandate — how the skills ecosystem discovers and invokes protocols |
| `docs/adr/0001-protocol-standard.md` | `waldronlab/ai-agent-protocols` | Protocol file format, YAML schema, DOI taxonomy, trust tiers, composability, index format — what a protocol *is* |

**Principle**: Each repo owns ADRs about its own architecture. The skills repo defines *how agents find and run protocols*. The protocols repo defines *what a protocol looks like*.

---

## DOI Model

### Four-field taxonomy

| Field | What it identifies | Author declares? | Example |
|-------|-------------------|------------------|---------|
| `protocol_doi` | The protocol artifact itself (protocols.io, Zenodo record) | Yes | `10.17504/protocols.io/XXXXX` |
| `repository_doi` | The whole repository (Zenodo concept DOI) | Yes | `10.5281/zenodo.XXXXXXX` |
| `publication_doi` | The peer-reviewed paper that describes/validates this protocol | Yes | `10.1038/s41586-019-1238-8` |
| `citations` | Other literature the protocol references in its methods | Yes | `["10.xxxx/...", "PMID:12345"]` |

The key distinction: `publication_doi` is provenance *about the protocol* ("this protocol was peer-reviewed in this paper"), while `citations` are references *used by the protocol* ("this protocol's methodology is based on these papers"). Both appear in the agent's citation output.

### Citing a specific protocol

A specific protocol is identified by:

1. **In prose / methods section**: name the protocol explicitly alongside any DOIs
   > *"Following the 'Quality Control for 16S' protocol (Waldron et al., waldronlab/ai-agent-protocols v1.0.0, doi:10.5281/zenodo.XXXXXXX)"*

2. **Machine-parseable**: the `name` field in YAML frontmatter — agents use this for structured citation output

3. **Stable versioned URL** (human-navigable):
   `https://github.com/waldronlab/ai-agent-protocols/tree/v1.0.0/protocols/quality-control-16s/protocol.md`

### Citation logic in the runner

- If `protocol_doi` is present → cite it directly
- Else if `repository_doi` is present → cite `repository_doi` + protocol name/version/date
- Always include `publication_doi` if present
- Always include all `citations` entries

### Optional: per-protocol DOI

High-impact or independently submitted protocols may receive their own DOI via:
- **protocols.io**: export and publish → `dx.doi.org/10.17504/protocols.io.XXXXX`
- **F1000Research / JOSS**: full peer-review submission → journal DOI
- **Zenodo individual upload**: upload protocol alone → individual DOI

---

## Metadata Schema

Each protocol is a **single markdown file** with YAML frontmatter, located at `protocols/{protocol-name}/protocol.md`. All YAML fields use **snake_case**.

### Protocol file format

```yaml
---
name: quality-control-16s
description: Quality control pipeline for 16S rRNA amplicon sequencing data
version: 1.0.0
authors:
  - name: Levi Waldron
    orcid: 0000-0003-2725-0694        # optional but recommended
date: 2026-08-08
status: stable                         # draft | stable | deprecated | superseded
license: CC-BY-4.0                     # optional, recommended

# DOI provenance (all optional)
protocol_doi: ~                        # DOI for this specific protocol
repository_doi: ~                      # DOI for the repository (Zenodo)
publication_doi: ~                     # peer-reviewed paper describing this protocol

# Literature references
citations:                             # DOIs/PMIDs this protocol cites
  - "10.1038/nmeth.3869"
  - "PMID:27214047"

# Execution dependencies (Phase 1: single-level only)
protocols_used:
  - name: taxonomic-classification
    repository: waldronlab/ai-agent-protocols
    version: "1.2.0"                   # exact version pin required

# Packages used
key_packages:
  - curatedMetagenomicData
  - mia

# Discovery
category: metagenomics
tags: [16s, quality-control, amplicon]
---

# Quality Control for 16S rRNA Amplicon Sequencing

Brief overview (1-2 sentences).

## Materials (R Packages)

<!-- Maps to protocols.io "reagents/materials" section -->
- `curatedMetagenomicData` (Bioconductor) — [DOI](https://doi.org/10.18129/B9.bioc.curatedMetagenomicData)
- `mia` (Bioconductor)

## Steps

### Step 1: Load and inspect data
...code and explanation...

### Step 2: Filter low-quality samples
...

## Notes

- Additional context...

## References

<!-- DOI-keyed list — agents must propagate these as Level 2 citations -->
- doi:10.1038/nmeth.3869  Pasolli et al. 2017, *Nature Methods* — curatedMetagenomicData
```

### Required fields

| Field | Type | Description |
|-------|------|-------------|
| `name` | string | Unique kebab-case identifier |
| `description` | string | One-line description |
| `version` | string | Semantic version |
| `authors` | array | At least one author with `name` |
| `date` | date | Creation or last modification date |
| `status` | enum | `draft`, `stable`, `deprecated`, `superseded` |

### Optional fields

| Field | Type | Description |
|-------|------|-------------|
| `license` | string | License identifier (default: CC-BY-4.0) |
| `protocol_doi` | string | DOI for this protocol |
| `repository_doi` | string | DOI for the repository |
| `publication_doi` | string | DOI for peer-reviewed paper |
| `citations` | array | DOIs/PMIDs referenced by this protocol |
| `protocols_used` | array | Execution dependencies (name + repository + version) |
| `key_packages` | array | Primary R/Bioconductor packages |
| `category` | string | Domain category |
| `tags` | array | Searchable tags |
| `orcid` | string | Author ORCID (within `authors` entries) |

---

## Protocol Content Format

Compatible with protocols.io step-by-step structure:

| `protocol.md` section | protocols.io field |
|---|---|
| `# Title` | `title` |
| Opening paragraph | `description` |
| `## Materials` | `reagents` (repurposed for packages) |
| `## Steps / ### Step N` | `steps[]` (ordered list) |
| `## Notes` | `guidelines` |
| `## References` | `bibliography` |

A future export script (`scripts/export-protocolsio.R`) will convert `protocol.md` → protocols.io JSON payload for API upload. GitHub remains the source of truth; protocols.io becomes a publication/discovery mirror with its own DOI.

---

## Trust Model

### Tier definition

| Tier | Label | Entry criteria |
|---|---|---|
| **5** | `journal_reviewed` | Published in F1000Research, JOSS, protocols.io (with editorial review), or equivalent |
| **4** | `bioconductor_approved` | Merged into a Bioconductor-maintained protocols repo via PR with human review + CI pass |
| **3** | `community_registered` | In a repo listed in `registry.yaml`; schema-valid |
| **2** | `conforming_unregistered` | Valid `PROTOCOLS.yaml` found by user-provided URL; not in registry |
| **1** | `unverified` | Referenced but not schema-validated |

> **Phase 1**: Trust tiers are defined in the schema but trust score computation (download stats, citation counts, composite scores) is **deferred** to a future release. The schema reserves space for a `trust` block in `PROTOCOLS.yaml` that the CI/CD pipeline will populate later.

### Future: Popularity signals (public, no telemetry)

| Signal | Source | API / tool |
|---|---|---|
| `protocol_doi_citations` | Citations of this protocol's individual DOI | Crossref REST API / OpenAlex |
| `cited_paper_citations` | Sum of citations of papers listed in `## References` | Crossref REST API |
| `bioc_package_downloads` | Monthly downloads of Bioconductor packages listed in `key_packages` | `BiocPkgTools::biocDownloadStats()` |
| `cran_package_downloads` | Monthly downloads of CRAN packages listed in `key_packages` | cranlogs JSON API |

A scheduled GitHub Action (future Phase 2) will compute these signals and attach them to `PROTOCOLS.yaml`. Protocol authors declare *provenance*; the *pipeline* computes *trust*.

---

## Two-Level Citation Mandate

Every time an agent applies a protocol, it **must** emit both levels:

```markdown
## Method Provenance

### Protocol Citation (Level 1)
Following: Waldron L et al. "Quality Control for 16S rRNA Amplicon Sequencing"
Repository: waldronlab/ai-agent-protocols, protocol: quality-control-16s v1.0.0
Repository DOI: https://doi.org/10.5281/zenodo.XXXXXXX
Trust tier: 4 — bioconductor_approved
License: CC-BY-4.0

### Primary Literature to Cite (Level 2)
This protocol implements methods from:
- Pasolli E et al. (2017). "Accessible, curated metagenomic data through ExperimentHub."
  Nature Methods. https://doi.org/10.1038/nmeth.3869
```

Level 2 citations are extracted from the `## References` section of `protocol.md`. Their DOIs are machine-parseable, so agents can format them in any citation style (APA, Vancouver, BibTeX, etc.) on request.

---

## Composability: Execution Dependencies

Protocols can declare sequential execution dependencies on other protocols via `protocols_used`. Dependencies are:

- **Execution-based**: the agent must execute dependency protocols before the main protocol
- **Sequential**: the agent manages data flow between protocols (no formal input/output contract)
- **Cross-repository**: dependencies reference protocols by `name` + `repository` + `version`
- **Version-pinned**: exact version is required for reproducibility

### Phase 1 constraints

- **Single-level only**: A → B is supported; A → B → C is not
- Circular dependency detection at validation time (CI)
- All dependencies must exist in the federation's merged index

### Dependency resolution

```yaml
protocols_used:
  - name: taxonomic-classification
    repository: waldronlab/ai-agent-protocols
    version: "1.2.0"
```

The runner executes dependencies in declared order, then the main protocol. Citation blocks include all protocols in the execution chain.

---

## The `bioc-protocol-runner` Skill (`bioconductor/ai-agent-skills`)

This is the **only** protocol-related artifact in `bioconductor/ai-agent-skills`. It contains no protocol content — only the logic to **find, evaluate, apply, and cite** protocols from a federated network of repositories.

The analogy: the skill is like `R` itself; protocol repositories are like CRAN/Bioconductor. The runner knows how to discover and run packages; the content lives elsewhere.

---

### The Protocol Index: `PROTOCOLS.yaml`

Each protocol repository generates a `PROTOCOLS.yaml` index via CI on push to main. The runner fetches this file for discovery.

```yaml
spec_version: "1.0.0"
repository: waldronlab/ai-agent-protocols
generated_at: "2026-08-08T00:00:00Z"
protocols:
  - name: quality-control-16s
    description: Quality control pipeline for 16S rRNA amplicon sequencing data
    version: "1.0.0"
    status: stable
    authors:
      - name: Levi Waldron
        orcid: 0000-0003-2725-0694
    date: "2026-08-08"
    category: metagenomics
    tags: [16s, quality-control, amplicon]
    key_packages: [curatedMetagenomicData, mia]
    protocol_doi: ~
    repository_doi: ~
    publication_doi: ~
    citations: ["10.1038/nmeth.3869"]
    protocols_used:
      - name: taxonomic-classification
        repository: waldronlab/ai-agent-protocols
        version: "1.2.0"
    protocol_url: https://raw.githubusercontent.com/waldronlab/ai-agent-protocols/main/protocols/quality-control-16s/protocol.md
```

---

### The Federated Registry

The **federation registry** lives in each protocols repo as `registry.yaml`. It maps trusted protocol repositories to their index URL:

```yaml
registries:
  - name: waldronlab/ai-agent-protocols
    description: "Waldron Lab analysis protocols"
    index_url: https://raw.githubusercontent.com/waldronlab/ai-agent-protocols/main/PROTOCOLS.yaml
    trust_tier: 4
    approved_by: levi-waldron
    registered_date: 2026-08-08
```

Adding a repository to the registry requires a PR. CI validates that the submitted `PROTOCOLS.yaml` is schema-valid before the PR can merge. This PR review is the lightweight human gate for tier-3 status.

**Unregistered repositories** can still be used by providing their index URL directly to the agent — they receive tier 2 trust and the agent warns the user.

---

### How community members create their own protocol repository

The path for a lab, working group, or individual contributor:

```
1. Create a new GitHub repo following PROTOCOL_STANDARD.md
   (Future: fork a protocols-template repo with pre-configured CI)

2. Add protocols following the standard format
   (single protocol.md file with YAML frontmatter per protocol)

3. Set up CI: validate-protocol.R + generate-protocols-yaml.R

4. Create a GitHub release → optionally connect Zenodo → repository gets a DOI

5. OPTIONAL: Open a PR to an existing registry.yaml
   to register at tier 3 (community-registered)
   CI validates PROTOCOLS.yaml schema → human approves PR

6. OPTIONAL: Submit individual protocols to protocols.io or F1000Research
   → individual DOIs → upgrade to tier 5
```

---

### `bioc-protocol-runner` skill step-by-step logic

This is what the SKILL.md instructs the agent to do:

```
1. DISCOVER
   a. Fetch registry.yaml from the configured protocols repository
   b. For each registered entry, fetch its PROTOCOLS.yaml
   c. Merge all protocol entries into a single list

2. MATCH
   a. Match user's stated task to protocols by: title keywords, tags, category, description
   b. If multiple matches, rank by: trust tier (desc), then status (stable first)

3. PRESENT
   a. Show top 1-3 matches with provenance info (authors, DOIs, status)
   b. For each: title, repository, version, brief description
   c. Ask user to confirm selection
   d. Display status — warn if "draft", refuse if "deprecated"

4. RESOLVE DEPENDENCIES
   a. Check protocols_used in the selected protocol
   b. Verify each dependency exists in the federation's merged index
   c. Phase 1: support single-level only; error on deeper nesting
   d. Order: execute dependencies first (in declared order), then main protocol

5. FETCH & CITE
   a. For each protocol in the execution chain:
      - Fetch protocol.md from its protocol_url
      - Parse ## References section for Level 2 DOIs
   b. Emit the full Method Provenance block BEFORE executing steps:
      - Level 1: Each protocol's name, version, authors, date, DOIs
      - Level 2: All entries from ## References / citations across the chain
   c. Citation logic:
      - If protocol_doi present → cite it directly
      - Else if repository_doi present → cite repository_doi + name/version/date
      - Always include publication_doi if present
      - Always include all citations entries

6. EXECUTE
   a. Follow protocol steps in order
   b. Adapt code to user's actual file paths, organism, parameters
   c. If a step cannot be followed exactly, note the departure inline

7. RECORD DEPARTURES
   a. After execution, emit a "Departures from protocol" section listing
      any deviations (different package version, different parameter, etc.)
   b. Departures are normal and expected — the record is what matters
```

---

## protocols.io Integration (Future)

### Strategy: GitHub as source of truth, protocols.io as publication mirror

```
waldronlab/ai-agent-protocols (GitHub)
  ↓  scripts/export-protocolsio.R
protocols.io
  → DOI: dx.doi.org/10.17504/protocols.io.XXXXX (per-protocol)
  → Indexed in protocols.io search
  → Citable independently of GitHub/Zenodo
```

The export script handles:
- Converting `## Materials` packages → protocols.io reagents (software type)
- Converting `### Step N: Title` → protocols.io `steps[n]` objects
- Mapping `## References` DOIs → protocols.io bibliography entries
- Setting `authors`, `keywords`, `guidelines` from YAML frontmatter

---

## Phased Roadmap

### Phase 1a — Federation ADR (`bioconductor/ai-agent-skills`)

1. Write ADR `docs/adr/0002-federated-protocol-repositories.md` — federation model, runner contract, citation mandate

### Phase 1b — Protocol Standard (`waldronlab/ai-agent-protocols`)

2. Create repository `waldronlab/ai-agent-protocols`
3. Write ADR `docs/adr/0001-protocol-standard.md` — protocol format, DOI model, trust tiers, composability
4. Write `PROTOCOL_STANDARD.md` — format spec and contributor guide
5. Write `scripts/validate-protocol.R` — CI validation
6. Write `scripts/generate-protocols-yaml.R` — generates `PROTOCOLS.yaml` from frontmatter
7. Set up GitHub Actions workflows (validate on PR, generate index on push)
8. Create `registry.yaml` with single entry: `waldronlab/ai-agent-protocols`
9. Create initial test protocols (at least one standalone, one with dependency)

### Phase 1c — Runner Skill (`bioconductor/ai-agent-skills`)

10. Create `skills/bioc-protocol-runner/SKILL.md` with steps 1-7 above
11. Add to `SKILLS.md` under new **Protocols** category
12. Keep existing `bioc-howto` skill as-is

### Phase 2 — Trust, Popularity & Community

13. Implement trust score computation in CI (Crossref, BiocPkgTools, cranlogs)
14. Add trust display to runner skill (tier label + popularity signals)
15. Add configurable trust floor to runner
16. Publish `protocols-template` repo for community contributors
17. Open `registry.yaml` to community PRs
18. Support deep dependency resolution (A → B → C)
19. Optional: migrate bioc-howto content into protocol format

### Phase 3 — protocols.io Mirror

20. Build `export-protocolsio.R`
21. Record `protocol_doi` from protocols.io in frontmatter
22. Citation output: prefer individual DOI when present

### Phase 4 — Federation & Peer Review

23. Publish `PROTOCOLS.yaml` spec as a community standard
24. F1000Research submission guidance: tier-4 → tier-5 upgrade path
25. Workflow DOIs: metadata schema + Zenodo deposit for composed workflows
26. Vanity redirect service: `protocols.bioconductor.org/{id}` → versioned GitHub URL

### Deferred

- Literature text-mining pipeline (after community protocols established)
- Agent invocation telemetry (if ever — current plan: public signals only)

---

## Open Questions (Narrowed)

> [!NOTE]
> **protocols.io publishing cadence**: Since protocols.io requires OAuth 2.0 for writes, the export step is semi-manual for the pilot (maintainer runs `scripts/export-protocolsio.R` and authenticates). A GitHub Action with a stored API token can automate this later. The priority for Phase 1 is format compatibility; automated publishing is Phase 3.

> [!NOTE]
> **`cited_paper_citations` as the primary early popularity signal**: New Zenodo DOIs start at 0 citations, so `protocol_doi_citations` will be 0 for all pilot protocols initially. `cited_paper_citations` (citation counts of the papers in `## References`) is the most meaningful popularity signal from day one — it reflects the established track record of the underlying science.

> [!NOTE]
> **Stable short URLs for protocols**: Versioned GitHub URLs are long. A vanity redirect service (e.g., `protocols.bioconductor.org/howtos/quality-control-16s` → latest GitHub URL) would make methods sections cleaner. This is independent of DOIs and could be implemented as a simple GitHub Pages redirect. Deferred to Phase 4.
