Preliminary work, followed by proposed next steps. 

# Preliminary work

* See [GH Pages site](https://bioconductor.github.io/ai-agent-skills/)
* Sean Davis wrote an [Agentic Coding Intro](https://github.com/seandavi/agentic-coding-intro) to help beginners get started
* A federated protocol standard grew out of the [protocols proposal](https://github.com/Bioconductor/ai-agent-skills/wiki/Bioconductor-Protocols-proposal) and now lives in [waldronlab/agent-protocol-standard](https://github.com/waldronlab/agent-protocol-standard) — the format, the tooling, the registry, and the `protocol-runner` skill. Protocols themselves live in federated content repositories; the first is [waldronlab/agent-protocols](https://github.com/waldronlab/agent-protocols). The `bioc-protocol-runner` skill has been removed from this repo and renamed; see the amendment to [ADR 0002](https://github.com/Bioconductor/ai-agent-skills/blob/devel/docs/adr/0002-federated-protocol-repositories.md).
* Vince Carey proposed an [R-package + pkgdown](https://github.com/vjcitn/BiocAgentSkills) approach to hosting skills (skills copied over from this site)
* Levi Waldron and Marcel Ramos created the [BiocReviews](https://github.com/LiNk-NY/BiocReviews) GitHub workflow for AI-augmented package review
* Levi Waldron produced a [security audit](https://github.com/waldronlab/BiocSecurityAudit) of TAB and core-maintained Bioconductor packages (private repo, ask for access)
* Two GitHub Actions in this repo validate skills for structure (mechanistically) and maintenance of the entire repo design (LLM-based action)

# Next steps

## this repo

- keep `bioc-howto` as-is. Migrating it into protocol format was considered and declined — starting fresh was cheaper than converting, and the two formats serve different purposes (a skill teaches an agent *how* to do something; a protocol is a citable record of a *published method*)
- decide whether Bioconductor publishes protocols of its own, as a federation node registered in [registry.yaml](https://github.com/waldronlab/agent-protocol-standard/blob/main/registry.yaml). Nothing here needs to change for that — a node needs a `PROTOCOLS.yaml` and a PR to the registry
- initiate Agentic Coding Working Group

## Security Audit

Continue with existing core set of packages, and:
* Try using another agent to verify/exploit vulnerabilities
* Try using another agent to create patches

## Package review

* Look for true positive / true negative packages, e.g.:
    - “rotate” in EBImage (for EBImage objects) and in SpatialData (for SpatialData objects) conflict. ggtree defines `rotate` that conflicts with BiocGenerics. Also the ecolitk package. These conflicts are hard to find for reviewers and would be good to automatically detect system-wide.

* Get more people to try [BiocReviews](https://github.com/LiNk-NY/BiocReviews) on different packages and solicit feedback.

# Process

* Use this repo's [issues](https://github.com/Bioconductor/ai-agent-skills/issues) and potentially a [project board](https://github.com/Bioconductor/ai-agent-skills/projects). 
* Encourage interested collaborators to submit issues and PRs to this repo
* Create some "good first issues" and track tests and results etc occurring at different sites, like BiocReviews
