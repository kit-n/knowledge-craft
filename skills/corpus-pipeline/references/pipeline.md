# Corpus Pipeline — full reference

This is the fuller companion to `SKILL.md`: a worked generic example of one full loop, and the
exact checklist for instantiating this pipeline in a new project.

## Instantiating the pipeline in a new project

The five agents (`corpus-researcher`, `corpus-builder`, `corpus-verifier`, `corpus-gap-finder`,
`corpus-archivist`) are already domain-agnostic — they read a project's conventions file as
their first step and take every path, ceiling, and record-location from it. You do not edit
the agents per project. You write ONE conventions file (commonly the project's `CLAUDE.md`)
that defines the following. If a field below is missing, the agents will ask rather than guess.

### Required fields in a project conventions file

| Field | What it answers | Example |
|---|---|---|
| **Size ceiling** | Max bytes AND chars per reference/record file before a split is required | "51,200 bytes and 51,200 chars per file" |
| **Split convention** | What to do when a file would exceed the ceiling | "split into a core/router file + numbered companion shards along topic seams" |
| **Sources location** | Where primary/authoritative material lives for grounding claims | "`sources/` — every drop logged in `sources/manifest.md`" |
| **Research output location** | Where research reports get saved | "`research/<unit-id>-<topic>.md`" |
| **House file shape** | Expected section order in a shipped reference file | "Overview / Contents / body sections / Worked example / Sources" |
| **Cross-link convention** | How internal links are written and what "resolves" means | "`§Section Name` anchors within a file; grep to confirm a target section exists" |
| **Changelog location + convention** | Where the changelog lives, its format, cascade rule | "`CHANGELOG.md`, newest-first, append-only; cascade oldest entries to `CHANGELOG-archive.md` past ceiling" |
| **Version scheme** | Where the version lives and how it bumps | "`version:` in each file's frontmatter, semver; minor = new content, patch = doc-only fix" |
| **Roadmap/plan file** | Where build units are tracked and how they're marked done | "`ROADMAP.md`, `- [ ]` / `- [x]` checklist lines, one per build unit" |
| **Description cap (if applicable)** | Max length for any description/metadata field the project ships | "≤1024 chars, if the project ships Claude Code skill files" |
| **Verify scripts (if any)** | Project-specific scripts the verifier should run | "`scripts/verify_links.py`, `scripts/verify_ceiling.py`" |

A minimal conventions file can be a single "Hard Conventions" section in an existing
`CLAUDE.md` — it does not need its own dedicated file, as long as the pipeline agents can find
it (tell them its path when you invoke them, if it isn't the default `CLAUDE.md`).

### The frontmatter parse-hazard check (mandatory when the project ships skill/metadata files)

If the corpus ships files whose routing depends on YAML frontmatter (Claude Code `SKILL.md`
files, or any metadata a platform parses to decide when to load the file), the verifier MUST
run a 3-check parse-hazard scan on every touched frontmatter file. All three hazards are
**silent at file level** — the file looks fine in an editor and no tool errors; only the
platform's rendered/registered list shows the damage:

1. **UTF-8 BOM (bytes `EF BB BF`) before the opening `---` fence** — the frontmatter fails to
   parse and the file becomes completely unroutable (a live hub skill was silently killed this
   way for an unknown period).
2. **Unquoted ` #` (space-hash) inside a plain-scalar `description:`** — YAML treats the rest
   of the line as a comment, so the advertised description truncates mid-sentence ("output #2"
   → reword to "output no.2", or quote the whole scalar).
3. **Description over the platform's character cap** (1024 CHARACTERS — not bytes — for
   Claude Code skills) — truncated or rejected by tooling.

Copy-paste PowerShell scan (per file):

```powershell
$f='<path>\SKILL.md'; $b=[IO.File]::ReadAllBytes($f); $d=((Get-Content $f | Select-String '^description:' | Select-Object -First 1).Line -replace '^description:\s*',''); "BOM: $(if($b.Length -ge 3 -and $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF){'FAIL'}else{'OK'}) | ' #' in description: $(if($d -match '\s#'){'FAIL'}else{'OK'}) | length $($d.Length)/1024: $(if($d.Length -le 1024){'OK'}else{'FAIL'})"
```

(Quoting the scalar makes ` #` legal YAML, and the quotes themselves count toward the measured
line here, not the real description — so treat a FAIL as "inspect", not auto-reject. After ANY
frontmatter edit, the platform's rendered skill/metadata list is the ground truth for "does it
route" — check it, not just the file.)

## Worked generic example: building "Topic 12" in a company internal wiki

Say a project ships an internal wiki as a set of curated Markdown reference files, with a
`CLAUDE.md` defining: 40,000-byte/char ceiling per file, sources in `sources/<team>/`, research
reports in `research/`, changelog at `CHANGELOG.md` (newest-first, cascades to
`CHANGELOG-archive.md`), version tracked per-file in frontmatter, roadmap at `ROADMAP.md`.

1. **Orient.** The invoker (or the roadmap's next unchecked line) names build unit "Topic 12:
   on-call escalation policy." No banked research exists yet.
2. **Research.** Dispatch `corpus-researcher` with the project root. It reads `CLAUDE.md`,
   confirms scope from `ROADMAP.md`, greps `sources/oncall/` for the current policy documents
   and past incident retros, and writes `research/topic-12-oncall-escalation.md`: scope, source
   list, findings organized by the sections the eventual page will need (trigger conditions,
   escalation chain, timing SLAs, exceptions), a contested register (two source docs disagree
   on the SLA window), and a verify-at-build checklist.
3. **Gap-check (Mode B).** Dispatch `corpus-gap-finder` in Mode B against that report. It flags
   the SLA disagreement as unresolved and notes the "exceptions" section is thin — one example,
   no coverage of holiday on-call. Returns a re-research queue of two items.
4. **Re-research.** `corpus-researcher` runs again, scoped only to those two items, and updates
   the report. `corpus-gap-finder` re-checks: CLEAN. Proceed to build.
5. **Build.** Dispatch `corpus-builder`. It reads `CLAUDE.md`, writes
   `wiki/oncall/escalation-policy.md` following the house shape, quotes the source documents for
   every claim (marking the still-disputed SLA window `[UNVERIFIED: source A says 15min, source
   B says 30min — needs owner ruling]` rather than picking one), measures the file at 18,400
   bytes / 18,400 chars (well under ceiling, no split needed), adds a routing line in the wiki's
   index page, and reports back what it built plus the note that the archivist still needs to
   version/record it.
6. **Verify.** Dispatch `corpus-verifier`. It re-reads `CLAUDE.md` independently, re-measures
   the file's bytes and chars itself (doesn't trust the builder's stated number), samples five
   claims and greps them against `sources/oncall/`, confirms the `[UNVERIFIED]` flag is
   appropriately used rather than hiding an unfounded claim, checks the routing line's link
   resolves, and finds one problem: a cross-link to `§Pager Rotation` that doesn't exist in the
   target file (it's called `§On-Call Rotation` there). Returns **RED**: one failure, with the
   exact line and the minimal fix (rename the anchor reference).
7. **Loop back.** `corpus-builder` fixes the one link. `corpus-verifier` re-checks: **ALL
   GREEN**.
8. **Archive.** Dispatch `corpus-archivist`. It bumps the new file's version to `1.0.0`,
   prepends a changelog entry ("Topic 12: on-call escalation policy — new page, 18,400 B/chars,
   1 cross-link, verifier GREEN, one SLA value flagged [UNVERIFIED] pending owner ruling"),
   confirms the live changelog is still under 40,000 bytes (no cascade needed yet), and flips
   the `ROADMAP.md` line from `- [ ]` to `- [x]` with a one-line handoff note.
9. **Commit.** One commit: `wiki/oncall/escalation-policy.md`, `wiki/oncall/index.md`,
   `CHANGELOG.md`, `ROADMAP.md`.
10. **Post-ship gap audit (Mode A, periodic).** Some time later, `corpus-gap-finder` in Mode A
    compares the shipped wiki against `ROADMAP.md` and outside best-practice (what comparable
    internal wikis cover), and proposes "Topic 19: on-call compensation policy" as a new gap —
    a proposal that waits for owner sign-off before becoming a roadmap line.

The same loop applies unchanged to a legal digest (sources = statutes/case law, ceiling might
be per-jurisdiction file, verify scripts might check citation format), a recipe collection
(sources = tested recipe originals, verify might check ingredient-unit consistency), or any
other curated reference corpus — only the conventions file's values change.

## Common failure modes this loop is designed to catch

- **Silent overflow** — a file that grew past the ceiling without a split; caught by the
  verifier's independent byte/char re-measurement (never trust a builder's self-reported size).
- **Silently unroutable metadata** — a UTF-8 BOM before the frontmatter fence, an unquoted
  ` #` in a plain-scalar description, or an over-cap description; invisible at file level,
  caught only by the verifier's frontmatter parse-hazard scan (above) and confirmed against
  the platform's rendered skill/metadata list.
- **Unfounded claims** — content asserted without a grounding source; caught by the verifier's
  claim-sampling step and by the builder's own `[UNVERIFIED]` discipline.
- **Dangling cross-links** — a link to a section that got renamed or never existed; caught by
  the verifier grepping the actual target.
- **Shipped-but-unrecorded work** — a build that never got a changelog entry or version bump;
  prevented by making archiving a separate mandatory step, not something the builder can skip
  or self-certify.
- **Thin research passed off as complete** — one shallow pass treated as done; caught by the
  gap-loop's CLEAN requirement before build even starts.
- **Advancing on RED** — shipping despite a failed verify; prevented structurally by giving the
  verifier no Write/Edit tool at all, so a RED verdict cannot be quietly patched around by the
  same role that reported it.
