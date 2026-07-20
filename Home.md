Preliminary work, followed by proposed next steps. 

# Preliminary work

* See [GH Pages site](https://bioconductor.github.io/ai-agent-skills/)
* Sean Davis wrote an [Agentic Coding Intro](https://github.com/seandavi/agentic-coding-intro) to help beginners get started
* Plan to move bioc-howtos that are in this repo to a separate "protocols" repo, to be the first of federated repo skills: [proposal](https://github.com/Bioconductor/ai-agent-skills/wiki/Bioconductor-Protocols-proposal)
* Vince Carey proposed an [R-package + pkgdown](https://github.com/vjcitn/BiocAgentSkills) approach to hosting skills (skills copied over from this site)
* Levi Waldron and Marcel Ramos created the [BiocReviews](https://github.com/LiNk-NY/BiocReviews) GitHub workflow for AI-augmented package review
* Levi Waldron produced a [security audit](https://github.com/waldronlab/BiocSecurityAudit) of TAB and core-maintained Bioconductor packages (private repo, ask for access)
* Two GitHub Actions in this repo validate skills for structure (mechanistically) and maintenance of the entire repo design (LLM-based action)

# Next steps

## this repo

- move howtos to the first federated protocols repo ([proposal](https://github.com/Bioconductor/ai-agent-skills/wiki/Bioconductor-Protocols-proposal))
- remove bioc-howto skill and implement run-bioc-protocol skill (see above)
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
