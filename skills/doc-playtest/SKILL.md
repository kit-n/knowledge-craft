---
name: doc-playtest
description: Adversarially field-test a document meant to drive action — runbook, onboarding guide, skill, API doc, SOP — using an operator/challenger agent pair. Use for "playtest this doc/skill/runbook", "field-test my documentation", "can someone follow this guide", "test whether this SOP actually works", "dry-run my onboarding doc", "will a new hire survive this", "stress-test this API reference", "does this checklist actually work end to end". Every improvisation the operator makes is logged as a gap; output is a gap report with a pass/fail bar.
metadata:
  version: 1.0.0
---

# doc-playtest

Generalizes a TTRPG project's adversarial GM/player playtest pair into a domain-agnostic
method for field-testing any document meant to drive action. The question this skill
answers is not "is this well written" — it's "can a competent stranger actually DO the
thing using only what's on the page."

Provenance: distilled from a TTRPG project's GM/player playtest agents (one agent runs a
session from the module's written rules alone, flagging every improvisation; the other
plays an adversarial consumer surfacing confusion and dead ends).

## When to use / when NOT to use

Use whenever a document's whole point is to let someone *do* something without you in the
room: a runbook an on-call engineer follows at 3am, an onboarding guide a new hire reads
alone, a skill or agent prompt another Claude session will run cold, an API doc a client
integrator has never seen you explain, an SOP a teammate executes unsupervised.

Do NOT use this for prose quality review (grammar, tone, style — that's a normal edit
pass), for verifying factual claims in a document (see `research-qa`'s Mode B for research
artifacts specifically — kindred method, different object: Mode B answers questions from a
finished research report; this skill executes a task from any action-oriented document),
or for auditing a skill LIBRARY's structural conventions (sizing, triggering, sharding —
that's `skill-library-craft`).

## Method

### 1. Pick 1–3 realistic scenarios

A scenario is a concrete task a real user of this document would actually attempt — not
"read the doc," but the thing the doc exists to enable ("stand up the service from a cold
clone," "onboard as a new contributor and submit a first PR," "recover from the
most common failure mode," "call this API to do X with only the reference doc open").

Choose scenarios that exercise the document's **riskiest promises** — the steps most
likely to be under-specified, the branches most likely to be assumed rather than written,
the prior knowledge most likely to be assumed rather than stated. See
`references/method.md` for scenario-design guidance. 1 scenario is enough for a short doc;
use up to 3 for a document with genuinely distinct entry paths (e.g. "new user" vs.
"experienced user hitting an edge case").

### 2. Operator executes each scenario from the doc alone

Dispatch the `doc-operator` agent (Task/Agent tool, `subagent_type: doc-operator`) with:
the scenario, the exact file(s) that constitute "the document under test," and an explicit
allow-list of any other context it may consult (default: none — doc alone). The operator
performs the task strictly from that material and logs a `⚠️ GAP` every time it must guess,
improvise, or reach outside the allowed material, with a severity (blocking / major /
minor — see `references/method.md`).

### 3. Challenger stresses it

Dispatch the `doc-challenger` agent with the same document(s) plus the operator's
transcript/output. It does not redo the task — it interrogates the document and the
operator's improvisations from the consumer's seat: edge cases, ambiguous instructions,
dead ends, unearned assumptions about prior knowledge for the document's stated audience.
It logs `⚠️ CONFUSING/UNFAIR` flags.

Run steps 2–3 for each scenario chosen in step 1. Independent scenarios can run as
concurrent agent dispatches.

### 4. Compile the gap report

Merge every operator GAP/CONTRADICTION and challenger CONFUSING/UNFAIR flag into one
table, one row per finding:

| Location | Gap | Improvised answer | Severity | Suggested fix |
|---|---|---|---|---|

`Location` is a file+section/step precise enough that the next editor doesn't have to
re-run the playtest to find the spot. `Improvised answer` is what the operator did instead
(or, for challenger-only findings, "n/a — not attempted"). `Severity` uses the blocking /
major / minor scale (`references/method.md`). `Suggested fix` is one line, concrete enough
to act on without re-reading the whole transcript.

### 5. Apply the pass bar

A document **works** when a competent stranger — someone with only the prior knowledge the
document's stated (or reasonably inferable) audience should have — completes every
scenario **without improvising on anything load-bearing**. Concretely:

- **PASS** — zero `blocking` or `major` gaps across all scenarios. `minor` gaps are fine to
  ship with (note them, don't block on them).
- **FAIL** — any `blocking` or `major` gap. Name the exact fix needed (usually: write down
  the thing the operator had to guess) and which scenario/step it blocks.

### 6. When to rerun

After the document owner applies fixes from the gap report, rerun the SAME scenarios (not
new ones — you're checking the fix, not re-surveying). Keep rerunning until a clean PASS.
If a rerun surfaces a genuinely new gap the first pass didn't hit, that's fine — log it and
continue; it does not mean the earlier pass was wrong, only that the fix moved the goalposts
into ground not covered before.

## Cross-references (do not duplicate here)

- **`research-qa` (Mode B)** — the same functional field-test idea applied specifically to
  finished research reports (10 fixed questions, answered from the artifact alone). Use
  that skill's Mode B when the artifact under test IS a research report; use this skill for
  any other action-oriented document.
- **`skill-library-craft`** — structural/engineering conventions for a skill library
  (sizing, triggering, sharding). Use it to design or audit the library itself; use this
  skill to check whether a given skill actually works when a fresh agent tries to follow
  it.
- **`corpus-pipeline`** — a gap report from this skill is a natural input to that skill's
  builder loop: feed the table's `Suggested fix` column in as the next build task, then
  rerun this skill per step 6.

## Changelog

See `CHANGELOG.md`.
