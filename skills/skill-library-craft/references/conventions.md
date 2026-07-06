# Skill Library Craft — Conventions Checklist

A copyable, parameterized hard-convention set for a new skill-library project. Adopt as-is,
or fill in the `<placeholders>` and adjust numbers deliberately (see the WHY in
`references/principles.md` before loosening anything — the numbers encode reasoning, not
habit). Treat every row as a rule with a rationale, not a suggestion.

## 0. Parameters to fill in once, per project

| Parameter | Default | Set to |
|---|---|---|
| `<skills-dir>` | wherever your project's skills folder lives (user-level or project-level) | ______ |
| File-size ceiling | 51,200 bytes AND 51,200 characters | ______ |
| `description:` cap | 1024 characters | ______ |
| Version scheme | semver (major.minor.patch) | ______ |
| Line-ending convention | LF | ______ |

## 1. Structural conventions

- [ ] **Every skill is a folder under `<skills-dir>` whose name equals its `name:`
      frontmatter field.** Mismatches silently break tooling that keys off the folder name.
- [ ] **Every `SKILL.md` opens with YAML frontmatter**: `name:`, `description:`,
      `metadata: version:` at minimum. No skill ships without all three.
- [ ] **The `SKILL.md` body is a router, not the payload**, for any skill big enough to
      have a `references/` directory — see principles.md §1. A "Reference Files — When to
      Read What" table is the expected shape once there is more than one reference file.
- [ ] **New skills fitting an existing hub/sub-hub register there** (principles.md §5) —
      never invent a new top-level hub for content that already has an owning sub-hub.

## 2. The file-size ceiling

- [ ] **Every `references/*.md` and `CHANGELOG*.md` file stays ≤ the ceiling in BOTH bytes
      and characters**, checked separately (principles.md §4.2). Verify before shipping:
  ```powershell
  (Get-Item "<file>").Length              # bytes — must be <= ceiling
  (Get-Content "<file>" -Raw).Length      # characters — must be <= ceiling
  ```
  ```bash
  wc -c "<file>"      # bytes
  ```
- [ ] **Over ceiling → split along a natural seam** (alphabetical, chronological, by
      topic/chapter) — never at an arbitrary offset. Register the new file in the owning
      routing table the same change (an orphaned shard is as bad as no shard).
- [ ] **Roadmap/plan files that are explicitly a running log** (not read whole by the
      model in normal operation) may be declared exempt from the ceiling — but only if
      every consumer of the file is instructed to grep/slice it, never read it whole. State
      the exemption explicitly in the file or its owning skill; don't leave it implicit.
- [ ] **Line-ending convention is pinned and enforced** (e.g. `core.autocrlf` off in a git
      repo, or an editor-config rule) so byte counts stay exact and reproducible across
      contributors/machines.

## 3. Description discipline

- [ ] **`description:` ≤ the cap, re-checked after every edit** (principles.md §2, §4.1's
      cap logic applies the same way). A description over cap either gets truncated
      silently by tooling or rejected outright, depending on the platform — don't find out
      which the hard way.
  ```powershell
  (Select-String -Path "<file>" -Pattern '^description:').Line.Length
  ```
- [ ] **Frontmatter parse-hazard scan on every touched `SKILL.md`** (principles.md §2.4) —
      three silent killers, all invisible at file level; only the platform's rendered skill
      list shows the damage:
      1. **UTF-8 BOM (bytes `EF BB BF`) before the opening `---` fence** → frontmatter fails
         to parse → the skill is completely unroutable.
      2. **Unquoted ` #` (space-hash) inside a plain-scalar `description:`** → YAML comment →
         the advertised description truncates mid-sentence. Reword ("#2" → "no.2") or quote
         the whole scalar deliberately — never leave a bare ` #`.
      3. **Description over the cap** — ≤1024 CHARACTERS (not bytes), re-measured after every
         edit.
      Copy-paste 3-check scan:
  ```powershell
  $f='<skill-dir>\SKILL.md'; $b=[IO.File]::ReadAllBytes($f); $d=((Get-Content $f | Select-String '^description:' | Select-Object -First 1).Line -replace '^description:\s*',''); "BOM: $(if($b.Length -ge 3 -and $b[0] -eq 0xEF -and $b[1] -eq 0xBB -and $b[2] -eq 0xBF){'FAIL'}else{'OK'}) | ' #' in description: $(if($d -match '\s#'){'FAIL'}else{'OK'}) | length $($d.Length)/1024: $(if($d.Length -le 1024){'OK'}else{'FAIL'})"
  ```
      After ANY frontmatter edit, check the platform's rendered skill list — it is the ground
      truth for "does it route", the file is not.
- [ ] **Descriptions are written as trigger catalogs**: literal phrases a user/agent would
      actually type, not a summary of contents. Include at least one negative-routing
      pointer to the nearest sibling skill once siblings exist.
- [ ] **Relationship/coordination notes that don't need to drive routing go in the body**
      (a `## Coordination` section), not in the description — the description budget is for
      triggering only.

## 4. Versioning and change records

- [ ] **Every shipped change bumps `metadata: version:`.** A reasonable default: minor for
      a new file/feature, patch for a doc-only correction, major for a breaking
      restructure (rename/merge/retire).
- [ ] **`CHANGELOG.md` is append-only, newest-first.** Never rewrite or delete a shipped
      entry.
- [ ] **Cascade past the ceiling by relocating the OLDEST entries byte-identical** into
      `CHANGELOG-archive.md`, then `-archive-2.md`, and so on. No rewording during a
      cascade — copy exactly.
- [ ] **A content corpus keeps its own index/manifest as ground truth**
      (`references/_manifest.md` or `_index.md` or similar) — trust it over any separate
      roadmap "what's next" note, which can go stale. Read the manifest in full before
      adding to a corpus you didn't just finish working in.

## 5. Ship gate (verify-before-ship)

Run this sequence before treating any change as shipped — order matters, each gate blocks
the next:

1. [ ] **Source-grounded.** Every factual claim traces to an installed/authoritative
       source, quoted, not recalled. Ungroundable claims are flagged `[UNVERIFIED]`
       (see `references/claim-tags.md`), never silently asserted.
2. [ ] **Ceilings pass.** Every touched file re-checked in both bytes and characters (§2).
3. [ ] **Description caps + frontmatter parse-hazards pass.** Every touched `description:`
       re-checked against the cap, and every touched `SKILL.md` passes the 3-check
       parse-hazard scan — no BOM before the fence, no unquoted ` #` in the description,
       length ≤ cap (§3).
4. [ ] **Cross-links resolve.** Any reference to another file/skill by name actually
       exists at that name.
5. [ ] **Independent verification, not self-report.** Whoever authored the change is not
       the sole check that it's correct — a second read (human, reviewer agent, or a
       scripted verifier) confirms gates 1–4 before the change is recorded as shipped.
6. [ ] **Record, in order: CHANGELOG entry → version bump → any roadmap checkbox.** Then
       commit (if under version control) with an explicit file list, one commit per
       logical unit of work.

## 6. Ownership and concurrency

- [ ] **Only concurrent edits to the *same file* need to serialize.** Independent files can
      be built in parallel; a shared routing/registry file (a hub's `SKILL.md`, the
      `CHANGELOG.md`) should have one writer at a time.
- [ ] **Giant single lines get anchor-based guarded edits, never hand-edited
      read-modify-write** — see principles.md §7 for the pattern and the reasoning.

## 7. What requires a human decision, not a default

Some changes are structural enough that a convention checklist shouldn't silently
pre-authorize them. Treat at least the following as requiring an explicit go-ahead from the
project owner before executing, however your project defines that authorization:

- [ ] Merging, renaming, or retiring a skill.
- [ ] Moving content between skills/corpora (changes the routing topology).
- [ ] Changing a shared convention itself (the ceiling number, the description cap, the
      versioning scheme) — changing the rule that governs everything else is not a
      routine edit.
- [ ] Adding a new top-level hub (as opposed to registering under an existing one).

---

Cross-reference: the WHY behind every numbered convention above lives in
`references/principles.md`. This file is intentionally just the checklist — read the
principles doc before loosening or reinterpreting any row here.
