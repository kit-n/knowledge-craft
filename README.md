# knowledge-craft

Skills and agents for engineering **curated knowledge libraries** that Claude can actually
use — and for proving they work before you ship them.

Distilled from a 40+-skill TTRPG reference-library project (thousands of pages of source
material turned into a QA-gated, token-efficient skill family). Everything here is the
domain-agnostic method; none of the original content ships with it.

## What's inside

| Component | Kind | What it does |
|---|---|---|
| `skill-library-craft` | skill | The theory: how to design, shard, version, and token-budget a Claude skill library. Includes a standalone principles doc. |
| `corpus-pipeline` | skill | The build loop: research → build → verify (GREEN/RED gate) → archive → commit, run by five specialist agents. |
| `doc-playtest` | skill | The field test: an operator/challenger agent pair adversarially "plays" any doc, runbook, or skill and reports every gap. |
| `corpus-researcher/-builder/-verifier/-gap-finder/-archivist` | agents | The pipeline's five roles. The verifier is deliberately read-only. |
| `doc-operator`, `doc-challenger` | agents | The playtest pair. Both read-only. |
| `hoard-organizer` | agent | Safely dedups, curates, sorts, and catalogs any large file collection under a per-collection policy file. |

## The two ideas that carry everything

**Progressive disclosure.** A skill is not a document Claude reads; it is a *routing surface*.
The description (always in context) decides *when* to load; the SKILL.md body (loaded on
trigger) says *how* to act and where the details live; `references/` files (loaded on demand)
hold the actual weight. Most skill libraries fail by putting stage-3 content at stage 1 and
paying for it in every session. `skill-library-craft` covers the full economics: description
trigger-catalogs, the ~50 KB file ceiling and index-then-split sharding, per-session loadouts,
append-only CHANGELOGs, and the hazards (BOM-invisible skills, giant lines, double-loading).

**Grounding over memory.** A knowledge library is only trustworthy if Claude *quotes it
instead of guessing*. That takes doctrine, not hope: claim tags on every load-bearing fact
(`[SOURCED]` / `[OFFICIAL]` / `[DISPUTED]` / `[MYTH]` / `[CHANGED vX→vY]` / `[UNVERIFIED]`),
a "never state it from memory — read the digest" rule wired into every description, and a
build pipeline where an independent **read-only verifier** gates every unit (a fix you can't
make is a fix you can't hide), a **gap-finder loops until CLEAN**, and nothing ships from a
single pass.

## Install

**As a Cowork / claude.ai plugin:** install `knowledge-craft.plugin` (or zip this directory
with the `.claude-plugin/` manifest at its root).

**As loose Claude Code components:** copy `skills/*` into `~/.claude/skills/` and `agents/*`
into `~/.claude/agents/`. Don't do both in the same environment — double-loading the same
skill costs context in every session.

## Quick start

- "Design a skill library for my &lt;domain&gt; docs" → `skill-library-craft`
- "Set up a QA-gated build loop for my knowledge base" → `corpus-pipeline`
- "Playtest this runbook — can a new hire actually follow it?" → `doc-playtest`
- "Dedup and sort my downloads folder" → `hoard-organizer`

## License

Pending — see repository metadata.
