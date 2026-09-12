# Bioconductor Protocols: Architecture Design

> **Superseded 2026-09-12.** This page is a pointer only. The design it proposed is implemented; the specification, the decisions, and the plan live elsewhere now. **Don't write a protocol from this page** — several of its specifics are contradicted by decisions that shipped afterwards (see [What changed](#what-changed)).
>
> The full original text is preserved in this wiki's git history: [revision `35e0524`](https://github.com/Bioconductor/ai-agent-skills/wiki/Bioconductor-Protocols-proposal/35e0524c16ec4f8a91b2207d397d7272b16c9e4b).

## Where this lives now

The protocol standard is developed in **[`waldronlab/agent-protocol-standard`](https://github.com/waldronlab/agent-protocol-standard)**, not here. That move was deliberate: everything the standard defines — the status vocabulary, trust ranking, the `PROTOCOLS.yaml` fields, the shape of the Method Provenance block — is federation-wide semantics, and none of it is any one community's to decide. See [ADR 0007](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0007-host-the-runner-with-the-standard.md) there, and the amendment to this repository's own [ADR 0002](https://github.com/Bioconductor/ai-agent-skills/blob/devel/docs/adr/0002-federated-protocol-repositories.md).

| What you want | Where it is |
|---|---|
| **The format** — what a `protocol.md` must contain | [`PROTOCOL_STANDARD.md`](https://github.com/waldronlab/agent-protocol-standard/blob/main/PROTOCOL_STANDARD.md) |
| **The decisions**, and why each was made | [`docs/adr/`](https://github.com/waldronlab/agent-protocol-standard/tree/main/docs/adr) (0001–0008) |
| **The runner** that discovers, cites, and executes protocols | [`skills/protocol-runner`](https://github.com/waldronlab/agent-protocol-standard/tree/main/skills/protocol-runner) |
| **The federated registry** of protocol repositories | [`registry.yaml`](https://github.com/waldronlab/agent-protocol-standard/blob/main/registry.yaml) |
| **Starting your own protocol repository** | [`template/`](https://github.com/waldronlab/agent-protocol-standard/tree/main/template), plus the adoption steps in that repository's README |
| **Example protocol content** | [`waldronlab/agent-protocols`](https://github.com/waldronlab/agent-protocols) — an ordinary federation node with no special standing |

Bioconductor's role is unchanged and is described in the [Agentic AI Working Group proposal](https://github.com/Bioconductor/ai-agent-skills/wiki/Bioconductor-Agentic-AI-Working-Group-Proposal): this repository holds *skills*, and any Bioconductor community that wants to publish protocols does so as a federation node like anyone else.

## What changed

The architecture held up. The details did not — anything you copy from the archived revision will fail CI:

| The proposal said | Now | Where decided |
|---|---|---|
| `citations:` — an array of DOIs/PMIDs | `citation:` — a **single** string, the one primary-literature DOI or PMID where the method was published | [ADR 0003](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0003-protocol-provenance-and-resource-metadata-refinements.md), [ADR 0004](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0004-atomic-and-composite-protocols.md) |
| A `## References` section in the markdown body | Removed. The YAML `citation` field is the only source of truth | ADR 0003 |
| `## Materials (R Packages)` | `## Materials`, with **Software & Repositories** and **Databases & Reference Data** subsections — protocols are language- and ecosystem-agnostic | ADR 0003 |
| Nothing on upstream code or database artifacts | `upstream_repositories:` and `database_urls:` added, so an agent resolves them without scraping prose | ADR 0003 |
| No protocol history or review record | A mandatory `## History & Reviews` section plus a `reviews:` frontmatter array, CI-enforced to agree with each other | [ADR 0005](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0005-protocol-history-and-reviews.md) |
| One repository holding registry, tooling, and content | Split: standard and registry in `agent-protocol-standard`, content in `agent-protocols` | [ADR 0006](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0006-separate-standard-from-protocol-content.md) |
| The skill is `bioc-protocol-runner`, hosted here | `protocol-runner`, hosted with the standard. Removed from this repository | [ADR 0007](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0007-host-the-runner-with-the-standard.md) |
| Repository `waldronlab/ai-agent-protocols` | Renamed. GitHub redirects, but update pinned references | ADR 0006 |
| Copy `validate-protocol.R` and the workflows into your repo | Don't. Both are published as versioned composite actions, so a node can't silently drift from the standard it claims to enforce | ADR 0006 §3 |
| Registries may import other registries | No. `registry.yaml` is a flat list; federation happens by choice of root | [ADR 0008](https://github.com/waldronlab/agent-protocol-standard/blob/main/docs/adr/0008-flat-federation-instead-of-hierarchical-registries.md) |

Two things in the archived text are **not** superseded and are still being worked from:

- **The trust tier table** — tiers 1–5 with labels and entry criteria. It is the most complete statement of `trust_tier` semantics anyone wrote, and it is the starting point for [`agent-protocol-standard#22`](https://github.com/waldronlab/agent-protocol-standard/issues/22). Tier 4's Bioconductor framing no longer applies after ADR 0006, and tier 2 is now the subject of [#23](https://github.com/waldronlab/agent-protocol-standard/issues/23).
- **The popularity-signal design** (Crossref, `BiocPkgTools::biocDownloadStats()`, cranlogs) and the **vanity redirect service**. Both remain unfiled ideas rather than decisions.

## The phased roadmap

Replaced. The current plan — with a code review of what actually shipped — is maintained by the Waldron Lab against the live repositories rather than here.
