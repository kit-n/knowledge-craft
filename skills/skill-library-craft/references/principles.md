# Skill Library Craft — Principles

A standalone distillation of how to engineer a *library of skills* for Claude Code (or,
read generally, any system that loads instructions/knowledge into an LLM's context on
demand). Every rule below carries its WHY, not just its shape — copy the reasoning, not
just the numbers, into a new domain.

This document is self-contained. It can be pasted whole into a claude.ai Project's
"Project instructions" field and used without the rest of this skill folder.

> Provenance: distilled from a 40+-skill TTRPG reference-library project. Examples below
> use a generic **cooking-recipes** corpus and a generic **legal-statutes** corpus as
> stand-ins for "swap in your domain here."

---

## 1. Progressive disclosure — the three loading stages

A Claude Code skill is a folder (folder name = skill name) containing a `SKILL.md` with
YAML frontmatter, optionally accompanied by a `references/` directory, scripts, evals, and
examples. What matters is not the folder shape but *when each part enters the model's
context*:

| Stage | What loads | When | Cost |
|---|---|---|---|
| 1. Enabled | The `description:` field only | Every single turn of every session where the skill is enabled | Paid always, whether or not the skill is ever used |
| 2. Triggered | The `SKILL.md` body | Once, when the model decides the skill is relevant | Paid once per session it fires |
| 3. On demand | Individual files under `references/` | Only when the triggered body's own routing tells the model to read one | Paid per file actually opened |

**Why this matters:** each stage is a different pricing tier. A description is cheap
per-token but paid on *every* turn regardless of use — so it must be small and precise. A
`SKILL.md` body is paid once but still competes for context with everything else in the
session — so it should be short and mostly a *router*, not the payload itself. The actual
knowledge — the bulk of a recipe corpus, a statute text, a rules digest — belongs in
`references/`, read only when actually needed.

**Consequence for how you write a `SKILL.md` body:** for anything beyond a small skill, the
body's real job is a **"Reference Files — When to Read What" routing table** — one row per
reference file, stating in plain language when to open it. The body should get the model to
the *one* right file, not restate that file's contents. Example shape:

```markdown
## Reference Files — When to Read What

| File | Read it when... |
|---|---|
| references/statutes-index.md | You need to locate a statute by topic or citation |
| references/statutes-a-m.md | The index points you to a statute whose title starts A-M |
| references/statutes-n-z.md | The index points you to a statute whose title starts N-Z |
```

**Index-then-split** is the same idea applied recursively: instead of one huge
`statutes.md`, ship a small `statutes-index.md` (title → which shard) plus alphabetical (or
topical, or chronological) shards. A single lookup then costs two small reads instead of one
enormous one. This is the same reasoning that drives §5's hub/sub-hub/shard architecture,
just applied at file granularity instead of skill granularity.

---

## 2. Description-driven triggering

**The single most important mechanic to internalize:** for every *enabled* skill, only its
`description:` field is ever in the model's context by default. The model decides whether to
load the rest of a skill purely by reading descriptions side-by-side against the user's
request — nothing else is visible until it fires.

### 2.1 Write descriptions as trigger catalogs, not summaries

A description that merely *states what a skill is* ("Recipe knowledge base covering
international cuisines") will not fire reliably on a terse, in-the-moment request like "how
long do I braise this" or "what's a substitute for buttermilk." The description has to
anticipate the literal phrases a user or agent will actually type.

**Weak (summary style):**
> "Reference material for cooking recipes and techniques."

**Strong (trigger-catalog style):**
> "Recipe and cooking-technique reference — braising times, ingredient substitutions,
> conversion tables, doneness temperatures. Use for 'how long do I braise X', 'substitute
> for buttermilk', 'what temp is medium-rare', 'convert cups to grams', 'is this recipe
> gluten-free', or before writing/revising any recipe. NOT for restaurant recommendations or
> nutrition/calorie tracking (see the nutrition-tracker skill)."

The strong version works because it lists literal cues, including ones that don't obviously
sound like "recipes" (a temperature question, a unit conversion). **A terse cue is the
common case, not the exception** — write for it deliberately, don't assume a polite
fully-specified request.

### 2.2 Negative routing lives in descriptions too

When a project has multiple related skills, each description should name its siblings and
say what it does *not* cover, so the model routes to the right one instead of the nearest
one. "Nutrition tracking is in `nutrition-tracker`, not here" is worth a few characters and
saves a misfire. This is especially important once a family has near-neighbors (a
"statutes" skill vs a "case-law" skill vs a "regulations" skill) where a shallow read of
either description could plausibly match the same query.

### 2.3 A description edit is a routing change

Because the description is the *entire* routing surface, editing it is never "just wording."
Every edit should be checked against the trigger phrases it's supposed to catch, and against
the character cap (see §4). Put relationship/coordination notes that don't need to fire
routing in the `SKILL.md` body instead (e.g. a `## Coordination` section), not in the
description — the description budget is precious.

### 2.4 Frontmatter parse hazards — three silent routing killers

A *parse* failure in the frontmatter is strictly worse than a badly written description: the
file looks fine on disk, no tool reports an error, and the skill simply stops routing. Three
known hazards, each found the hard way in a live library audit:

1. **A UTF-8 BOM (bytes `EF BB BF`) before the opening `---` fence.** The frontmatter fails
   to parse and the skill advertises a literal `---` as its description — completely
   unroutable. One byte-class of damage, catastrophic routing effect, and nothing in a normal
   editor view shows it. (This silently killed a live hub skill for an unknown period.)
2. **An unquoted ` #` (space-hash) inside a plain-scalar `description:`.** YAML reads
   everything from the `#` onward as a comment, so the advertised description truncates
   mid-sentence. Reword ("output #2" → "output no.2") or quote the whole scalar deliberately.
3. **A description over the platform's character cap** (1024 CHARACTERS — not bytes — for
   Claude Code skills). Over-cap descriptions get truncated or rejected.

The defense is mechanical: a mandatory 3-check scan (first 3 bytes; ` #` in the description
scalar; description length) on every touched `SKILL.md` at ship time — the checklist row and
a copy-paste PowerShell scan command live in `references/conventions.md` §3. And after any
frontmatter edit, the ground truth for "does it route" is the platform's *rendered skill
list*, never the file itself — a hazard that slipped through shows up there and nowhere else.

---

## 3. Token economics — why size discipline matters at all

### 3.1 Enabled skills are a standing tax

Every enabled skill's `description:` rides in the prompt prefix of **every single request**
in a session, used or not. A family of even a few dozen skills, each with a description
near the character cap, adds up to real standing cost before any actual work happens — and
that cost is paid every turn, not once.

Two practical consequences:

1. **Duplicate-mirror leaks are a real failure mode.** If the same skill family is
   reachable through two different enabled sources (e.g. a local copy plus a bundled plugin
   mirror), its description is paid *twice* per prompt for zero benefit. Audit for this
   explicitly; keep exactly one copy enabled.
2. **Loadouts are the mitigation.** Define per-session-type enable lists — e.g. "cooking
   session," "legal-research session," "authoring session" — so a session only pays for the
   skills it can plausibly need. Fewer enabled skills means both a smaller prompt prefix
   *and* better routing, because the model chooses among fewer, more relevant descriptions.
   A bloated prefix doesn't just cost money — it degrades the very triggering mechanism in
   §2.

### 3.2 Prompt-cache discipline: fix the loadout before the session, never toggle mid-session

LLM APIs commonly cache the constant prefix of a conversation (system prompt + skill
descriptions + earlier turns) and charge a fraction of normal price to re-read a warm cache.
The cache key is the prefix's exact bytes: changing anything early in the prompt — including
enabling or disabling a skill — invalidates everything after that point and forces a full
re-bill.

**The operating rule this implies:** decide which skills to enable *before* a session
starts, keep that loadout fixed for the session's duration, and reuse one session for
related tasks rather than fragmenting work across many short sessions. Toggle loadouts
*between* sessions, never *mid*-session. This single discipline can be the difference
between mostly-cached-cheap and mostly-full-price for a long working session.

---

## 4. The file-size ceiling: ~50KB, checked in BOTH bytes and characters

### 4.1 The number and its rationale

A workable ceiling for any single reference or changelog file is **51,200 bytes AND 51,200
characters** (checked separately — see 4.2). The number itself is somewhat arbitrary; the
reasoning behind it is not:

- Stage 3 of progressive disclosure (§1) only pays off if the model can afford to read a
  reference file **whole, in a single call, mid-task**. ~50KB is roughly 13,000 tokens — a
  large but still single, affordable `Read`.
- Past that size, a file forces either a truncated read (the model sees only part of the
  file and may not know it) or a multi-call read (defeats the "one affordable Read"
  premise, and risks the model stopping after the first chunk).
- "One affordable Read" is the operating logic, not a magic constant — a different
  environment with a different context budget could justify a different ceiling. What must
  not change is the *principle*: pick a ceiling such that opening the file whole is cheap
  enough to actually happen every time it's needed.

### 4.2 Why check BOTH bytes and characters

Bytes and characters diverge the moment non-ASCII text appears: an em dash, curly quotes,
accented letters, or any non-Latin script are multi-byte in UTF-8 but count as one character
each. A file that passes a characters-only check can still be over the byte ceiling (or vice
versa with certain encodings). Line-ending convention matters too — CRLF vs LF changes the
byte count without changing the character count in most tools' reporting, so pin line
endings for a shipped corpus (this project uses LF) and disable any tool-level line-ending
rewriting (e.g. git's `core.autocrlf`) so byte counts stay exact and reproducible.

Verify both, on every file that matters, before shipping:

```powershell
# PowerShell
(Get-Item "path\to\file.md").Length              # bytes
(Get-Content "path\to\file.md" -Raw).Length       # characters
```

```bash
# POSIX
wc -c file.md      # bytes
wc -m file.md       # characters (locale-dependent; use a tool that counts codepoints)
```

### 4.3 Sharding along natural seams, and index-then-split

When a file approaches the ceiling, split it **along a natural seam** in the content —
alphabetical (A–M / N–Z), chronological, by chapter, by topic cluster — never at an
arbitrary byte offset that would sever a mid-thought. Two disciplines make sharding cheap
instead of chaotic:

1. **Index-then-split** (see §1): keep a small index file that maps a lookup key to the
   shard that holds it, so a caller reads the index, then the one shard it points to.
2. **Register the new file where it can be found.** A new shard is useless unless the
   routing table that points to files (the `SKILL.md` body's "when to read what" section, or
   a hub's registry — see §5) is updated in the same change. An orphaned shard nobody's
   routing table mentions might as well not exist.

---

## 5. Hub / sub-hub / shard architecture

As a skill family grows past a handful of skills, a flat pile of same-level skills degrades
both triggering (too many descriptions to discriminate among) and maintainability (no clear
owner for a new piece of content). The pattern that scales:

- **Hub**: a top-level, domain-agnostic router skill. It knows about its sub-domains and
  routes to them, but holds little or no content itself. Its own description stays small
  because it does NOT enumerate every leaf skill — only its direct sub-hubs.
- **Sub-hub**: a skill that owns one coherent sub-domain (e.g., in a legal corpus, "case
  law" might be a sub-hub while "statutes" is another) and holds a *registry* mapping every
  shard within that sub-domain. New content within that sub-domain registers here, not at
  the hub.
- **Shard**: a skill (or a reference file) that owns one bounded slice of a sub-domain —
  either a content type (creatures vs items vs spells, in a game corpus) or an alphabetical
  / chronological slice created purely because a parent hit the ceiling in §4.

**The registration rule that keeps this scaling:** a new shard registers **one line** in
the registry of its *nearest owning hub* — never at the top hub. If every new shard added a
line to the top hub's description or routing table, the top hub would itself blow its
description cap after a modest amount of growth. Push registration down to the most
specific hub that still covers the new content.

**Worked example (cooking-recipes domain):**
```
recipes (hub — routes to cuisines, techniques, no content of its own)
├── recipes-italian (sub-hub — owns the "Italian cuisine" registry)
│   ├── recipes-italian-pasta (shard)
│   └── recipes-italian-baking (shard)
├── recipes-techniques (sub-hub — owns "technique" registry: braising, sous-vide, etc.)
└── recipes-conversions (shard — unit/temperature tables, small enough to never split)
```
A new pasta-shape file registers in `recipes-italian`'s registry, not in the top `recipes`
hub. `recipes` itself never mentions pasta shapes by name.

---

## 6. Append-only CHANGELOG with archive cascade

### 6.1 The convention

Every shipped skill keeps a `CHANGELOG.md`, newest entry first, **append-only**: existing
entries are never rewritten or deleted, only new ones added above them. When the live
`CHANGELOG.md` approaches the ceiling in §4, relocate the **oldest** entries — byte-for-byte
identical, no rewording — into `CHANGELOG-archive.md`; when that fills, `-archive-2.md`, and
so on.

### 6.2 Why

A changelog is a project's evidence trail: what shipped, when, and (ideally) why. Rewriting
history destroys the ability to audit what was actually true at a past point in time.
Byte-identical relocation during a cascade preserves that property even as files split —
every historical entry stays exactly grep-able in whatever archive shard now holds it,
worded exactly as it was the day it shipped.

### 6.3 Pair it with a version bump

Every shipped change bumps the skill's `metadata: version:` field (semantic versioning is a
reasonable default: minor for a new file/feature, patch for a doc-only correction). The
reason this matters for an AI-consumed knowledge base specifically: a session starting with
zero prior context needs a fast way to tell "is this installed content current or stale"
without reading the whole changelog — the version number is that fast signal, and the
changelog is where you go to find out *why* it changed.

---

## 7. The giant-line hazard

A markdown file can be well under the byte ceiling in total and still contain a single line
that is, by itself, thousands of characters — a densely packed registry line, a one-line
history of every wave a corpus has shipped, a long semicolon- or pipe-delimited list. This
is a real and recurring hazard in any project that appends "one more item" to an existing
line instead of a new row.

**Why it's dangerous:** a naive `Read` of the whole file, or a `grep`/`Select-String` match
that prints the *entire matching line*, dumps that single line's full length into context —
defeating the entire "affordable Read" premise of §4, even though the file's total size
looks fine.

**The mitigations, all cheap to adopt as habits:**
- **Read in slices.** Use offset/limit (or the equivalent in your tool) rather than reading
  a whole file when you only need to confirm one section exists.
- **Grep with an output cap.** Use a `head_limit` / `-m` / equivalent so a match doesn't
  print an unbounded line.
- **Edit via anchor-based guarded replace, not read-modify-write.** To append to a giant
  line, find a short, *verifiably unique* anchor substring near the insertion point, assert
  it occurs exactly once in the file, and replace `anchor` → `anchor + new content` — without
  ever loading the full line into a context window or a human-edited diff view. A minimal
  pattern (Python, but the shape generalizes to any scripting tool):

```python
import io
p = "path/to/SKILL.md"
s = io.open(p, encoding="utf-8", newline="").read()   # newline="" preserves CRLF/LF as-is
old = "<short unique anchor found via a capped grep>"
new = old + "<the addition>"
assert s.count(old) == 1, "anchor not unique — stop, pick a longer/more specific anchor"
io.open(p, "w", encoding="utf-8", newline="").write(s.replace(old, new, 1))
```

When a giant line recurs, treat it as a signal that the content behind it wants to become a
proper table or its own shard (§4.3) rather than being patched again.

---

## 8. The grounding doctrine — "quote the source, never from memory"

### 8.1 The problem it solves

LLMs confabulate specifics — a plausible-sounding but wrong statute number, an invented
ingredient ratio, a rule that was true in an old edition but has since changed. This is not
a hypothetical edge case; it is the default failure mode whenever a model is asked to
produce a specific fact (a number, a name, a date, a precise rule) from training-data recall
rather than from an in-context source. Training data is itself a blend of correct text,
outdated text, and outright folklore — the model cannot reliably tell which blend it's
drawing from at generation time.

### 8.2 The solution: an installed source as runtime ground truth

The doctrine, applicable to any domain with an authoritative source (a statute text, a
verified recipe, a technical spec, an official rulebook):

1. **At build/authoring time**: every factual claim written into a reference file must be
   traceable to an installed, on-disk source — quote it, don't paraphrase from recall.
   Claims that cannot be grounded get explicitly flagged rather than silently asserted (see
   `[UNVERIFIED]` in `references/claim-tags.md`).
2. **At answer/run time**: whenever an authoritative source is installed and covers the
   topic, the model reads it and quotes exact values before stating a specific fact — even
   ones it "already knows," especially mid-conversation when the temptation to answer from
   momentum is highest. "I already said this fact once this session" is not grounding.
3. **If no source is installed for the topic**: say so plainly and either resolve generically
   (clearly labeled as such) or decline to state specifics — never quietly improvise a
   specific-sounding fact to fill the gap.

### 8.3 Flag, don't assert

The corollary discipline: when a claim genuinely can't be grounded — the source is silent,
ambiguous, or contradictory — the correct move is to **flag it as unverified or unsettled**,
not to manufacture a confident-sounding answer. A visibly flagged gap is far less costly
than a wrong fact stated with full confidence; the reader can decide what to do with a flag,
but has no way to detect a false confident claim without independently re-checking it. See
`references/claim-tags.md` for the full generalized tag vocabulary that operationalizes this
(`[SOURCED]`, `[DISPUTED]`, `[UNVERIFIED]`, and friends) and a 7-section guide template that
builds this discipline into the shape of every authored entry.

---

## 9. The methodology-skill pattern — separating discipline from content

### 9.1 The pattern

When a project hand-authors many similar entries — expert guides, case-law briefs, recipe
write-ups, product-support articles — split the work into two separate skills instead of
one:

| Piece | Ships as | Contains |
|---|---|---|
| **Methodology skill** | A small skill (its `SKILL.md` alone is typically enough; no huge corpus attached) | The fixed template every entry follows, the tag vocabulary (§8.3 / `claim-tags.md`), the source-grounding rule, a quality rubric, a build-order roadmap if entries are prioritized, an eval/quality gate, and one or two worked exemplars. |
| **Content corpus skill(s)** | One or more content skills, sharded per §4–5 as they grow | The entries themselves plus an index/registry of what's been authored, and their own CHANGELOG. |

**Worked example (legal-statutes domain):** a `statute-brief-methodology` skill holds the
brief template (facts / holding / reasoning / disputed interpretations / superseded-by
notes / practical application), the citation-grounding rule, and the tag set. The briefs
themselves ship in `statutes-briefs-criminal`, `statutes-briefs-civil`, etc. — content
shards that grow and split independently, all obeying the one methodology.

### 9.2 Why split methodology from content (the reasons are load-bearing, not aesthetic)

1. **One discipline, many corpora.** If several content corpora share the same authoring
   template and tag set, embedding the template redundantly in each one produces drift —
   each copy gets edited slightly differently over time. One methodology skill means one
   place to fix a template bug and one voice across every corpus that uses it.
2. **The two skills have different trigger profiles.** The methodology skill fires when
   someone is *authoring* ("write the next entry," "draft a brief for X"); the content
   skill(s) fire when someone is *consulting* the finished knowledge ("what does statute X
   say"). Merging them means every simple lookup drags the authoring template and tag
   definitions into context for no reason (see §3's token economics), and every authoring
   session drags in the entire content index it doesn't need yet.
3. **Content shards; methodology mostly doesn't.** A content corpus grows by waves/batches
   and hits the size ceiling (§4) regularly. The methodology — a template and a rule set —
   is comparatively stable and small, and rarely needs to split.
4. **A quality/eval gate needs a home outside the thing it gates.** If every entry must
   pass a rubric or eval before shipping, that rubric can't live *inside* the content file
   it's checking — it belongs in the methodology skill, applied externally before an entry
   is added to the corpus.

### 9.3 The authoring loop this pattern enables (generic shape)

A roadmap or priority list decides *which entry is next* → the author reads the
methodology's template (never writes from memory of its shape) → opens the authoritative
source and quotes the load-bearing facts verbatim into the entry (§8) → writes the entry
section by section, tagging every claim (§8.3) → self-checks against the quality rubric →
passes the eval gate → the entry is registered in the content corpus's index and the whole
family's version/changelog conventions (§6) apply as normal.

---

## Related skills (cross-reference, don't duplicate)

- **The research-\* skill family** (research-scout, deep-dive, verify-claims, gap-find,
  research-qa, research-loop) owns *how to research and verify claims from external
  sources* — the process that populates a knowledge base with sourced, checked facts. This
  document assumes that process (or an equivalent) already produced the source material;
  it does not re-specify it.
- **corpus-pipeline** (sibling skill) owns the build pipeline and agent roles that turn
  research output into shipped, sharded reference files under these conventions.
- **doc-playtest** (sibling skill) owns adversarially field-testing a shipped skill or doc
  by having an agent actually try to use it for a realistic task and reporting where it
  fails.
