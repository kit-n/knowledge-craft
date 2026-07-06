# doc-playtest — full protocol

This file expands SKILL.md's method with scenario-design guidance, the severity scale, and
how a gap report feeds a build pipeline. Read it when running a playtest for real, not just
skimming what the skill does.

## Scenario design: exercise the riskiest promises

A document makes implicit promises: "follow these steps and the service comes up," "read
this and you'll know how to file a PR," "call this endpoint with these params and get that
response." Every promise has a place it's most likely to be thin. Design scenarios to hit
those places on purpose, rather than sampling uniformly across the whole document.

Heuristics for finding the riskiest promise to test:

- **The step with the most branches.** Anywhere the document says "if X, do A; otherwise do
  B" (or worse, implies a branch without naming it), that's a spot the author had to think
  hardest about and is most likely to have under-specified one side.
- **The first five minutes.** Cold-start friction (missing prerequisite, unstated
  assumption about environment/access/tooling) kills more real attempts than anything
  later, because a stuck reader gives up before reaching the rest of the document. Always
  make at least one scenario a cold start.
- **The step that assumes prior knowledge.** Any place the document says "obviously" or
  skips explaining a term, tool, or convention — assume that's exactly where the stated
  audience will stall. Pick a scenario that walks straight into it.
- **The failure/recovery path**, if the document has one (error handling, rollback,
  escalation). These are written last, tested least, and rot fastest as the rest of the
  document changes around them.
- **The most-cited or highest-traffic use case**, if you know usage data — the scenario
  most people actually run is worth testing even if it isn't the riskiest on paper, because
  a gap there has the widest blast radius.

Pick 1 scenario for a short, single-path document. Use 2–3 only when the document genuinely
forks into distinct entry paths (new user vs. returning user; happy path vs. failure
recovery; two different supported platforms) — more than 3 usually means the document
itself is trying to be two documents and that's a finding on its own.

## Severity scale

Applied consistently by both agents:

- **blocking** — the operator could not proceed at all without inventing load-bearing
  information. A real first-time reader stops here; the scenario cannot complete without a
  fix. Always fails the pass bar.
- **major** — the operator proceeded, but the improvised choice materially changes the
  outcome: a config value that affects behavior, a decision branch that leads somewhere
  different depending on the guess, an ambiguous instruction resolved one way when the
  document could support another. Always fails the pass bar.
- **minor** — a low-stakes guess (naming, formatting, phrasing, cosmetic ordering) that
  doesn't change the result regardless of which way it's resolved. Does not fail the pass
  bar, but still worth fixing — minor gaps compound into a document that reads as
  untrustworthy even when it's technically correct.

A challenger-only finding (`CONFUSING/UNFAIR`, no operator gap attached) gets the same
three-way severity judgment: would it have actually stopped a stated-audience reader
(blocking), changed what they did (major), or just felt rough (minor)?

## Reading contradictions and forward-references

- A **contradiction** (two parts of the document disagree) is at minimum `major` — the
  reader has no principled way to pick the right one without outside help.
- A **forward-reference gap** (the answer exists later in the document but isn't linked or
  ordered where it's needed) is a structural finding even if the operator eventually found
  the answer by reading ahead. Log it as `minor`–`major` depending on how far ahead the
  answer was and how likely a real reader is to stop before reaching it — don't let the
  operator's own thoroughness hide a real ordering problem.

## Feeding the gap report into a build pipeline

The gap report's `Suggested fix` column is written to be handed directly to whoever (or
whatever) edits the document next:

1. Sort by severity (`blocking` first) — that's the fix order.
2. Each row becomes one edit task: the `Location` says where, the `Gap` says what's wrong,
   the `Suggested fix` says the concrete change.
3. If the document is produced by a build pipeline (e.g. `corpus-pipeline`'s builder loop),
   feed rows in as build/revision tasks for the next pass rather than hand-editing — keeps
   the fix inside the same pipeline that produced the original content and its own
   provenance/versioning conventions.
4. After fixes land, rerun the SAME scenarios (SKILL.md step 6) before declaring victory.
   Do not accept a self-report from the editor ("I fixed it") in place of a rerun — the
   entire point of this method is that the document's author is the worst-positioned person
   to judge whether a stranger can follow it.

## Common failure modes of the playtest itself

- **Operator quietly uses outside knowledge.** The most common way a playtest under-reports
  gaps: the operator agent knows the domain well enough to fill a hole without noticing it
  did so. Counter this by keeping scenario briefs explicit about the allow-list (default:
  document alone) and by having the challenger specifically re-check each operator gap for
  whether the improvisation was actually forced by the document or just convenient.
- **Scenario too easy.** If the operator logs zero gaps on the first pass, treat that as a
  signal to check the scenario's difficulty before celebrating — re-read SKILL.md step 1
  and confirm the scenario actually hits a risky promise, not just the parts of the document
  that were obviously going to be fine.
- **Grading your own fix.** Don't let the same pass that found a gap also decide it's fixed;
  that's what step 6's rerun is for.
