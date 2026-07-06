---
name: skill-library-craft
description: Domain-agnostic theory for engineering Claude Code skill libraries. Load for "design a skill", "write a SKILL.md", "my skill won't trigger", "shard/split this skill", "build a knowledge base for Claude", "skill description best practices", "make Claude quote a source not guess", "changelog/versioning for skills", "why is my context so expensive", "progressive disclosure", "50KB skill file limit", "claim tags for a fact corpus", "methodology vs content skill", "hub/sub-hub architecture", or before designing/reviewing/sharding any skill. Covers SKILL.md anatomy, description triggering, the 3 progressive-disclosure stages, token economics (standing tax, loadouts, cache discipline), the ~50KB ceiling + sharding, hub/sub-hub/shard architecture, append-only CHANGELOGs, the giant-line hazard, source-grounding doctrine, claim tags, and the methodology-skill pattern. NOT research loops (research-* family), the build pipeline (corpus-pipeline), or doc field-testing (doc-playtest).
metadata:
  version: 1.0.1
---

# Skill Library Craft — engineering knowledge bases as Claude Code skills

A domain-agnostic distillation of what makes a *library of skills* — a knowledge base shipped
as Claude Code skills rather than a single prompt or document dump — actually work: trigger
reliably, stay affordable, and tell the truth. It generalizes lessons learned building a
40+-skill reference-library project (a TTRPG rules/content system) into principles any
domain can reuse: legal statutes, cooking recipes, a company's internal policy corpus, a
product's API reference, a genealogy archive, anything where an AI needs to consult a large
body of facts instead of recalling them.

This is a **teaching + conventions pack**, not a build pipeline and not a research
methodology. Read `references/principles.md` once, in full, before designing, reviewing, or
auditing any skill or skill family — it is written to also work standalone, pasted into a
claude.ai Project instructions field, independent of this skill wrapper.

## When to use / when NOT to use

**Use this skill when you need to:**
- Design a new skill or skill family from scratch, or decide whether something should be
  one skill, a hub + shards, or a methodology skill + content corpus.
- Diagnose why a skill isn't triggering, or write/fix its `description:`.
- Decide when and how to split ("shard") a reference file or a skill.
- Understand why enabled skills cost tokens even when unused, and set up loadouts.
- Adopt a source-grounding discipline so an AI quotes an authoritative source instead of
  guessing, and a claim-tagging system for a fact corpus (disputed claims, myths, official
  rulings, version deltas, unverified claims).
- Set up an append-only CHANGELOG / versioning convention for a skill family.

**Do NOT use this skill for:**

| You actually want... | Go to |
|---|---|
| Running a research workflow to populate a knowledge base with sourced claims | the `research-*` skill family (research-scout, deep-dive, verify-claims, gap-find, research-qa, research-loop) |
| The build pipeline / builder-agent mechanics for turning research into shipped corpus files | `corpus-pipeline` (sibling skill, built in parallel) |
| Adversarially field-testing a shipped skill/doc by having an agent actually try to use it | `doc-playtest` (sibling skill, built in parallel) |
| A specific domain's facts (rules, recipes, statutes...) | that domain's own content skill — this skill has none |

## Reference Files — When to Read What

| File | Read it when... |
|---|---|
| `references/principles.md` | **Start here, always.** The centerpiece: progressive disclosure, description-driven triggering, token economics, the file-size ceiling and sharding, hub/sub-hub/shard architecture, CHANGELOG conventions, the giant-line hazard, and the grounding doctrine — each with the *why*, not just the rule. Self-contained; safe to paste elsewhere. |
| `references/conventions.md` | You are about to start or audit a project and want a copy-pasteable, parameterized checklist of hard conventions (ceilings, description cap, versioning, append-only records, ship gate) to adopt as-is. |
| `references/claim-tags.md` | You are designing or auditing a fact corpus (guides, entries, Q&A) and need the generalized claim-tag vocabulary (`[SOURCED]` / `[DISPUTED]` / `[MYTH]` / `[OFFICIAL]` / `[CHANGED vX→vY]` / `[UNVERIFIED]`) plus the adaptable 7-section "expert guide" template. |

## Provenance

Distilled from a 40+-skill TTRPG reference-library project. All domain-specific content
(game rules, terminology, source formats) has been stripped; only the generalizable skill-
engineering theory remains.
