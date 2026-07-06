---
name: corpus-pipeline
description: Domain-agnostic build pipeline + agent team for constructing ANY curated reference corpus (a docs library, legal digest, recipe guide set, internal wiki, or similar). Use when you say "build a reference corpus", "run a content generation", "research→build→verify pipeline", "set up a QA-gated build loop", or "my knowledge base needs a build process". Defines the research → build → verify (GREEN/RED gate) → archive → commit loop, the five specialist roles (researcher/builder/verifier/gap-finder/archivist) and why each is separated, parallelization guidance, and the gap-loop that runs after shipping. NOT the theory of how to structure a skill/knowledge base itself (see skill-library-craft) and NOT adversarial field-testing of a shipped doc (see doc-playtest) — this skill is the build-time QA-gate mechanics that sit between them.
metadata:
  version: 1.0.1
---

# Corpus Pipeline — a QA-gated build loop for any reference corpus

A domain-agnostic build pipeline for constructing and maintaining a curated reference corpus:
a set of files meant to be looked up, not read cover-to-cover — documentation, legal digests,
recipe collections, internal wikis, API references, anything where correctness and freshness
matter more than prose flourish. It generalizes lessons from a 40+-skill TTRPG
reference-library project into principles any domain can reuse.

This skill is a **runbook**, not a content author. It tells you the loop, the roles, and the
gates. The actual research and writing happen in the five sibling agents it dispatches:
`corpus-researcher`, `corpus-builder`, `corpus-verifier`, `corpus-gap-finder`,
`corpus-archivist` (shipped alongside this skill — as user-level agents or in this
plugin's `agents/` directory).

## Boundary — what this skill is and isn't

| You want... | Go to |
|---|---|
| The build loop, gates, and agent roles for shipping corpus content | **this skill** |
| Theory of how to structure a skill/knowledge base itself — sharding, description-driven triggering, token economics, the file-size ceiling rationale, claim-tag vocabulary | `skill-library-craft` (sibling skill) |
| Adversarially field-testing a shipped doc/skill by having an agent actually try to use it | `doc-playtest` (sibling skill) |
| Verifying the TRUTH of researched claims (survey a topic, deep-dive a subtopic, adversarially check claims, audit coverage, final QA) | the `research-*` skill family (research-scout, deep-dive, verify-claims, gap-find, research-qa, research-loop) |

The research-\* family and this pipeline **compose**: `corpus-researcher` may invoke
research-scout/deep-dive/verify-claims/gap-find/research-qa internally to do its truth-checking
legwork. The research-\* family verifies research is TRUE; this pipeline QA-gates that research
gets correctly turned into a shipped ARTIFACT (byte-exact, source-grounded, under ceiling,
cross-linked, recorded). Different failure modes, different gates.

## Prerequisite: a project conventions file

Every project using this pipeline needs ONE file (its `CLAUDE.md`, or whatever the invoker
names) that defines, at minimum:
- the size ceiling for reference/record files (bytes and/or chars)
- where sources live and where research reports get saved
- the changelog/version/roadmap file locations and their conventions
- the house shape a reference file should follow (section order, cross-link style)

Every agent in this pipeline reads that file FIRST, as step 0, before doing anything else —
this is what keeps the agents themselves domain-agnostic. See `references/pipeline.md` for
exactly what the conventions file must define and a worked example.

## The generation loop

One unit of build work (call it a "generation," "wave," or whatever fits the project) moves
through six steps:

1. **Orient** — confirm the build unit's scope from the project's roadmap/plan file or the
   invoker's own instruction. Note any already-banked research or recorded rulings that
   constrain it.
2. **Research** (`corpus-researcher`) — a deep, multi-source pass BEFORE any writing, saved to
   the project's research location. Must capture every layer the corpus actually needs to be
   usable (not just names/facts — procedure, rationale, edge cases, whatever the domain
   requires). One pass is never automatically "done" — see the gap-loop below.
3. **Build** (`corpus-builder`) — writes/edits the target reference file(s) from the research
   report. Source-grounded, never from memory; unverifiable claims get marked `[UNVERIFIED]`
   rather than asserted. Honors the ceiling and split convention. Owns content + routing, NOT
   version/changelog/roadmap records — those are the archivist's job, never the builder's own.
4. **Verify** (`corpus-verifier`) — independent, READ-ONLY QA. Re-derives everything from disk
   rather than trusting the builder's self-report: ceilings (bytes AND chars), description
   caps plus the frontmatter parse-hazard scan (BOM before the fence, unquoted ` #` in the
   description, over-cap description — see `references/pipeline.md`), source-grounding by
   sampling claims against sources, cross-link resolution, any
   project verify scripts. Returns **GREEN** (all checks pass) or a numbered list of failures
   with evidence and the minimal fix each needs.
   - **GREEN → proceed** to record + commit.
   - **RED → loop back to the builder** with the failure list, then re-verify. Never advance
     on RED. This is the hard gate — nothing ships past a RED verdict.
5. **Archive** (`corpus-archivist`) — runs ONLY after GREEN. Bookkeeping only: append-only
   changelog entry (newest-first, with an archive-cascade if the live changelog nears the
   ceiling), version bump, roadmap checkbox + handoff note. Never touches reference content.
6. **Commit** — one commit per build unit, if the project uses version control. This is the
   checkpoint that makes every stop point safe — a run interrupted mid-loop always has a clean
   last-good state to resume from.

## Why the roles are separated

This is not bureaucracy for its own sake — each separation closes a specific failure mode:

- **The verifier can't edit** (no Write/Edit tool at all — enforced structurally, not just by
  instruction). A verifier that can fix what it finds will unconsciously under-report: "a fix
  you can't make is a fix you can't hide." Read-only-by-construction is what makes its GREEN
  verdict trustworthy.
- **The verifier doesn't trust the builder's self-report.** It re-derives every check from the
  files on disk and the sources, independently. A builder's own summary of what it did is a
  claim to verify, not a fact to accept.
- **The archivist is separate from the builder.** A builder that also writes its own changelog
  entry and flips its own roadmap checkbox can quietly ship past a gate it should have failed,
  or backdate/inflate its own record. Bookkeeping happens only after an independent GREEN, by
  a role with no stake in how the build went.
- **The gap-finder proposes, never edits.** Its job is to find what's missing (in the shipped
  corpus, or in a fresh research report) and hand back a decision-ready list — not to
  unilaterally expand scope.

## Parallelization guidance

The only thing that truly serializes is **concurrent edits to the same file**. Everything else
can run in parallel:

- Serial: any edit to a shared routing/index file, the changelog, or the roadmap — one writer
  at a time, applied by the lead (or a single dispatched integration step).
- Parallel: verify + gap-audit passes (read-only, many can run at once and should gate/direct
  the rest of the work); build passes across DISTINCT files (each builder instance writes only
  its own file(s) — no collision); research passes (always-on, lowest priority, yields to
  everything else).
- Keep concurrent fan-outs modest (roughly 1-2 simultaneous multi-agent fan-outs) — a much
  larger burst tends to trip transient rate limits and waste agents mid-task rather than
  actually go faster.

## The gap-loop — never ship a single pass

After a research pass, and again after a corpus ships, run `corpus-gap-finder`:

- **Mode B, mid-loop:** right after research, before build — audits the fresh report for thin
  coverage, `[UNVERIFIED]` claims left unresolved, and unmet verify-at-build items. Returns a
  re-research queue. Loop: **research → gap-find → re-research the gaps → repeat until the
  audit returns CLEAN.** Only then does the build step start.
- **Mode A, post-ship:** periodically, audits the shipped corpus against its own roadmap and
  outside best-practice, proposing new build units. This is recon, not a build trigger — the
  proposals wait for owner sign-off before becoming roadmap entries.

One research pass is never assumed complete. The loop is the deliverable, not any single draft.

## References

- `references/pipeline.md` — the fuller version: a worked generic example end-to-end, and
  exactly what a project's conventions file needs to define to plug into this pipeline.

## Provenance

Distilled from a 40+-skill TTRPG reference-library project's content-pipeline agent team. All
domain-specific content (game rules, terminology, source formats) has been stripped; only the
generalizable pipeline mechanics remain.
