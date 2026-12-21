# Practical Guidelines for Preserving Intellectual Lineage

These guidelines describe lightweight practices for preserving the intellectual history of software projects.

They are intended for developers, maintainers, researchers, and organizations, including those using AI coding agents.

The goal is not to impose formal citation requirements on every change. It is to make intellectual contributions visible without slowing down development.

## 1. Investigate before reimplementing

When developing a feature, algorithm, or design that may exist elsewhere:

- Look for related implementations in other projects.
- Consult relevant documentation and publications.
- Investigate the history of the relevant functionality when available.
- Identify possible sources of inspiration.

AI tools can help with this investigation, but their findings should be verified.

## 2. Distinguish different kinds of contributions

Not all relationships between implementations are the same.

| Relationship | Meaning |
|---|---|
| Direct reuse | Existing code is reused. |
| Adaptation | An existing implementation is modified or extended. |
| Conceptual inspiration | An idea or design is adopted independently. |
| Independent implementation | Similar functionality is implemented without reusing code. |
| Independent discovery | A similar idea is reached independently. |

These distinctions matter. Acknowledging intellectual inspiration does not imply code reuse, and similarity alone does not establish historical influence.

## 3. Record relevant origins

When a contribution is inspired by another project or publication, record the connection where it is useful:

- Commit messages.
- Source code comments.
- Technical documentation.
- Design proposals and pull requests.
- Research publications.

Prefer specific references, such as project names, publications, URLs, and relevant versions or commits.

## 4. Preserve historical context

When functionality is rewritten, replaced, or significantly redesigned:

- Retain relevant historical references.
- Document important design changes.
- Preserve the relationship with previous implementations.
- Avoid losing attribution simply because the original code no longer exists.

## 5. Recognize independent work

Intellectual lineage should not become a mechanism for inventing connections.

If similar ideas were developed independently, document that distinction when relevant. If the origin is uncertain, say so rather than asserting an unsupported relationship.

## 6. Use AI to investigate intellectual history

AI coding agents can help:

- Search related implementations and documentation.
- Compare algorithms and design decisions.
- Investigate repository and commit histories.
- Identify possible relationships between projects.
- Prepare historical summaries and technical comparisons.

AI-generated conclusions should be treated as hypotheses, not evidence. Historical claims require verification, and people involved should be given an opportunity to review interpretations of their contributions.

## 7. Keep the process lightweight

These guidelines should facilitate collaboration, not become a barrier to contributions.

Not every implementation needs a literature review. Not every commit needs a citation. The objective is to preserve meaningful connections when they are discovered.

**The principle is simple: build on previous work, acknowledge meaningful inspiration, and help future developers understand how ideas evolved.**
