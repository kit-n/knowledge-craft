# Changelog — skill-library-craft

Append-only, newest entry first. Never rewrite or delete a shipped entry.

## 1.0.1 — 2026-07-06

Patch: added the frontmatter parse-hazard discipline from the 2026-07-06 routing audit.
`references/principles.md` gains §2.4 (the three silent routing killers: UTF-8 BOM before the
`---` fence → skill unroutable; unquoted ` #` in a plain-scalar description → YAML-comment
truncation; description over the 1024-CHARACTER cap — and why the rendered skill list, not
the file, is ground truth). `references/conventions.md` §3 gains the mandatory 3-check scan
row with a copy-paste PowerShell one-liner, and ship-gate 3 in §5 now requires the scan to
pass alongside the description cap.

## 1.0.0 — 2026-07-02

Initial ship. Clean-room generalization of a 40+-skill TTRPG reference-library project's
skill-engineering methodology into a domain-agnostic teaching pack.

- `SKILL.md` — trigger-catalog description; routing body pointing to the three reference
  files.
- `references/principles.md` — the centerpiece. Progressive disclosure (3 stages + costs),
  description-driven triggering (trigger catalogs + negative routing), token economics
  (standing tax, loadouts, prompt-cache discipline), the ~50KB/51,200 byte-and-char file
  ceiling (with the bytes-vs-characters rationale) and sharding along natural seams,
  hub/sub-hub/shard architecture with the register-in-nearest-hub rule, append-only
  CHANGELOG with archive cascade, the giant-line hazard and its mitigations, the
  source-grounding doctrine ("quote the source, never from memory"), and the
  methodology-skill (discipline-vs-content) pattern. Written to stand alone if pasted into
  a claude.ai Project.
- `references/conventions.md` — parameterized, copy-pasteable hard-convention checklist:
  ceilings, description cap, versioning, append-only records, a 6-step ship gate, ownership/
  concurrency rules, and a short list of changes that require an explicit owner decision
  rather than a default.
- `references/claim-tags.md` — the generalized six-tag claim system (`[SOURCED]`,
  `[DISPUTED]`, `[MYTH]`, `[OFFICIAL]`, `[CHANGED vX→vY]`, `[UNVERIFIED]`), each with the
  discipline behind it and a decision guide, plus an adaptable 7-section "expert guide"
  template for hand-authored corpora.

Cross-references sibling skills `corpus-pipeline` (build pipeline/agents) and `doc-playtest`
(adversarial doc field-testing), built in parallel, and the `research-*` skill family for
research workflows — none of their content is duplicated here.
