# CLAUDE.md — Conduct (conduct.is)

> **All coding standards, context, and operational instructions live in `AGENTS.md` at the project root.**
> Read it in full before making any changes.

## Before You Start

1. **Read `AGENTS.md`** — the complete entry point for all rules, product knowledge, and workflows.
2. **Read `PITFALLS.md`** — before writing any code. 41 numbered anti-patterns that have caused real problems.
3. **Read the QA audit skill** (`.agents/skills/qa-audit/SKILL.md`) — before closing any task. Mandatory verification gate.
4. **Consult `https://specification.website/`** — when your task touches HTML structure, metadata, headers, accessibility, or SEO.
5. **Check the other repo** — if your change could affect OpenConduct.org (`openconduct/` sibling directory). See AGENTS.md §2.
6. **Never add a framework, build step, or package manager** — these are deliberately static sites.
7. **Never hardcode color values** — use CSS custom properties from `:root`.
8. **Never let interface mockups read like available products** — the system is a proposal, not a live service.
