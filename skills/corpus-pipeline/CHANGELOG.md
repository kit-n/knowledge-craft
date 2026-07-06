# Changelog — corpus-pipeline

Newest-first, append-only. Never rewrite a shipped entry.

## 1.0.1 — 2026-07-06

Patch: wired the frontmatter parse-hazard check (UTF-8 BOM before the `---` fence; unquoted
` #` in a plain-scalar description; description over the character cap) into the verify step.
`SKILL.md` step 4 now names it; `references/pipeline.md` gains the mandatory 3-check scan
section with a copy-paste PowerShell one-liner and a new "silently unroutable metadata"
failure mode. Driven by the 2026-07-06 routing audit (a BOM had silently unrouted a live hub
skill; an unquoted ` #` truncated a sibling's advertised description). `corpus-verifier`
agent check 2 extended in the same change.

## 1.0.0 — initial release

Shipped the domain-agnostic corpus build pipeline: `SKILL.md` (runbook — generation loop,
role-separation rationale, parallelization guidance, gap-loop) and
`references/pipeline.md` (project-instantiation checklist + worked generic example). Paired
with five new user-global agents in `~/.claude/agents/`: `corpus-researcher`,
`corpus-builder`, `corpus-verifier`, `corpus-gap-finder`, `corpus-archivist`. Distilled from a
40+-skill TTRPG reference-library project's content-pipeline agent team; all domain-specific
content stripped.
