_Based on the [Bioconductor Working Group Guidelines](https://workinggroups.bioconductor.org/working-group-and-committee-guidelines.html)._

---

## Description

The Bioconductor Agentic AI Working Group advances the effective, responsible, and equitable use of AI coding agents across the Bioconductor community, supporting the project's mission to facilitate rigorous and reproducible analysis and build a diverse, collaborative community. The working group creates and maintains agent skills and protocols that encode best practices, ensures cross-platform compatibility, establishes validation processes for citation and provenance, and provides training for developers and users of all experience levels.

## Lead

TBD (Levi Waldron, Sean Davis, or others)

## Initial Members

Levi Waldron, Sean Davis, Federico Marini, Sabuj Bhowmick, ...

## Relevant Links

* Bioconductor Skills [repository](https://github.com/bioconductor/ai-agent-skills) and [GitHub Pages site](https://bioconductor.github.io/ai-agent-skills/)
* [Other preliminary work](https://github.com/Bioconductor/ai-agent-skills/wiki)
* Join the [Working Group's Google Group](https://groups.google.com/g/bioc-agentic-ai) ("click "Ask to join group")

## Justification for Necessity

AI coding agents are powerful tools that can accelerate software development and data analysis, but performance is uneven between different agents, tasks, and users, and can lack the citation, provenance, and reproducibility that engender trust in tools. 

## Initial Goals

1. **Democratize AI-Augmented Development**  
   Lower barriers to adopting agentic AI tools so developers of all experience levels can accelerate their work without sacrificing quality or learning.

2. **Increase Transparency, Trustworthiness, and Reliability of Agentic Workflows**
   Translate Bioconductor's coding standards and statistical/computational protocols into machine-executable skills that AI agents can reliably follow, ensuring workflows provide citation, provenance, and trust metrics.

3. **Keep Workflows Agent-Agnostic**  
   Develop methods that work across platforms (Claude Code, GitHub Copilot, Gemini, Aider, etc.), in keeping with Bioconductor's longstanding commitment to interoperability.

## Scope of Work

### In Scope
- **Skill Development**: Creating, testing, and maintaining workflow orchestration skills for package development, analysis, documentation, and review.
- **Protocol Development**: Encoding known valid methods (e.g. from publications, workflows, vignettes) as composable protocols that will provide agents with provenance, citations, and trust metrics.
- **Standards Enforcement**: Automated validation of skills against structural and qualitative guidelines (CI/CD integration).
- **Documentation & Training**: Tutorials, workshops, and examples demonstrating effective agent use.
- **Cross-Platform Adaptation**: Ensuring skills work reliably across Claude Code, GitHub Copilot, Gemini Code Assist, and other agents.

### Out of Scope (for now)
- Model training or fine-tuning (we work with existing foundation models)
- Direct LLM API integration into Bioconductor infrastructure
- General-purpose AI safety or policy beyond our domain

---

**This wiki is a living document.** Feel free to edit; it is a git repo with a commit for every save.
