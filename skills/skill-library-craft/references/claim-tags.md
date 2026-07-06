# Claim Tags — a generalized tagging system for a fact corpus

When an AI-consumed knowledge base makes claims — "this is how X works," "this is the
correct value," "this is what an authority ruled" — each claim needs a visible marker of
*how confident to be and why*, so a reader (human or model) never has to guess whether a
line is solid ground truth or a shakier inference. This file generalizes a tag system proven
across a large hand-authored guide corpus into a vocabulary any domain can adopt.

The discipline behind all six tags is the same: **make the epistemic status of a claim
visible instead of uniform.** An untagged corpus reads as if every sentence carries equal
certainty; a tagged one lets the reader calibrate trust sentence by sentence. See
`references/principles.md` §8 for the full grounding-doctrine rationale this operationalizes.

## The six tags

### `[SOURCED]`
**Asserts:** this claim is directly citable from the authoritative source for this domain —
the installed reference text, the official spec, the primary document.
**Discipline:** must be quotable, not paraphrased-from-memory. If you cannot point to the
exact passage that supports it, it is not `[SOURCED]` — it is at best `[UNVERIFIED]`.
**Example (legal-statutes domain):** `[SOURCED] Under §4.2(b), a claim must be filed within
90 days of discovery.` — because §4.2(b) says exactly that.
**Example (cooking domain):** `[SOURCED] A roux needs equal parts fat and flour by weight.`
— because the base recipe's method section states this explicitly.

### `[DISPUTED]`
**Asserts:** this point is genuinely unsettled — practitioners, sources, or authorities
disagree, or the source itself is ambiguous — and the corpus is not going to manufacture a
false consensus.
**Discipline:** used *instead of* inventing a confident answer. This is the single most
important discipline in the whole system: an LLM's strong prior is to resolve ambiguity with
a plausible-sounding answer. `[DISPUTED]` is the explicit permission (and instruction) to
stop and flag instead.
**Example:** `[DISPUTED] Whether the clause applies retroactively is unresolved — two
appellate circuits have ruled opposite ways and the statute's text does not settle it.`

### `[MYTH]`
**Asserts:** this is a claim people commonly believe or repeat that is actually **false** —
stated in the corpus *only* to debunk it, never to be repeated as if true.
**Discipline:** must always carry the reason it's false, grounded the same way a `[SOURCED]`
claim would be. A `[MYTH]` entry that doesn't explain *why* it's wrong is not doing its job
— the reader needs the debunking, not just the label. Never let a `[MYTH]` claim appear
elsewhere in the corpus stated straight (i.e., without the tag and the correction attached).
**Example:** `[MYTH] "You must sear meat to seal in juices" — searing does not seal
moisture in; it's for browning/flavor via the Maillard reaction. Juice loss is governed by
internal temperature, not the crust.`

### `[OFFICIAL]`
**Asserts:** this is a ruling, clarification, or statement from an actual official body or
designated authority for the domain — not just "a source says," but specifically an
authority whose word is meant to settle the matter.
**Discipline:** must be cited to the specific official statement (document, ruling number,
named spokesperson with their role, date if relevant). An informal remark from someone
merely *affiliated* with the authority (an unofficial social-media comment, a rumor of what
someone said) does not qualify — flag it as unofficial explicitly if you mention it at all,
and do not tag it `[OFFICIAL]`.
**Example:** `[OFFICIAL] The agency's 2023 guidance memo clarifies that "reasonable notice"
means no less than 14 calendar days.`

### `[CHANGED vX→vY]`
**Asserts:** a real, dated, **meaningfully substantive** change between two versions,
editions, or revisions of the source — cited to what changed and where.
**Discipline:** this is the second most commonly misapplied tag (after skipping
`[DISPUTED]` in favor of confident invention) — the specific failure mode is tagging
**cosmetic** rewordings as if they were substantive changes. A rewrite that doesn't change
the actual outcome/effect/value gets a **bare, untagged note** — "reworded for clarity, no
substantive change" — with **no `[CHANGED]` tag at all**. Reserve the tag for changes that
actually alter what a reader should do or expect differently.
**Example (substantive, correctly tagged):** `[CHANGED v2019→v2023] The filing deadline
moved from 60 to 90 days.`
**Example (cosmetic, correctly UNtagged):** `Reworded for plain-language clarity in the
2023 edition; the 90-day deadline itself is unchanged.`

### `[UNVERIFIED]`
**Asserts:** the author could not ground this claim in an authoritative source at
authoring time.
**Discipline:** the fallback tag — better a claim visibly flagged `[UNVERIFIED]` than one
asserted with false confidence. A corpus should expect a nonzero rate of these, especially
in fast-moving or thinly documented topics; a *reviewer or verifier's job* is specifically
to hunt for lines that read like confident claims but should actually carry this tag and
don't. Zero `[UNVERIFIED]` tags across a large corpus is itself a yellow flag worth
double-checking, not a sign of unusual rigor.

## Applying the tags: a quick decision guide

When writing a claim, ask in order:
1. Can I point to the exact passage/document that says this? → `[SOURCED]`
2. Is it a claim people commonly get wrong, and I'm here to correct it? → `[MYTH]`
   (with the correction)
3. Does an official body's own ruling/statement settle this, distinct from the base
   source text? → `[OFFICIAL]`
4. Did something real and substantive change between versions I need to flag? →
   `[CHANGED vX→vY]` (or, if the change is cosmetic only, a bare untagged note)
5. Do my sources actually disagree, or is the source itself ambiguous? → `[DISPUTED]`
   — do not resolve it yourself
6. None of the above, and I still can't ground it? → `[UNVERIFIED]`

## The 7-section "expert guide" template

For corpora of hand-authored entries (an "expert guide" per unit — a statute, a recipe
technique, a product feature, a historical event), this template has proven adaptable
across very different domains. Each section has a job; skipping one tends to produce a
shallower entry than the format is capable of.

1. **Snapshot** — the load-bearing facts, quoted **verbatim** from the authoritative
   source (not paraphrased). This is the section every `[SOURCED]` tag concentrates in.
   For a statute: the operative text. For a recipe technique: the exact ratios/times/temps.
   For a product feature: the exact spec values.
2. **What it actually does** — the plain-language reading, plus the one detail people
   consistently miss or misread from the Snapshot alone (a scope limitation, a precondition,
   a "this only applies if X").
3. **Disputes** — points that are genuinely `[DISPUTED]` or `[DM-CALL]`-equivalent
   (unsettled, varies by context/jurisdiction/practitioner). Never invented answers.
4. **Myths** — false claims commonly repeated about this unit, each tagged `[MYTH]` and
   debunked with the reason.
5. **Version delta** — what changed between the versions/editions this corpus tracks,
   tagged `[CHANGED vX→vY]` if substantive, or a bare untagged note if cosmetic.
6. **Non-obvious uses** — angles an expert would reach for that a newcomer wouldn't think
   to look for; the section that turns a reference entry into an *expert* guide rather than
   a restatement of the source.
7. **Practical application** — how to actually use this in the moment it matters (at the
   table, in the kitchen, in a filing, in a support call) — the operational payoff of the
   first six sections.

**Adapting the template to your domain:** keep the *shape* (ground truth → plain meaning →
disputes → myths → change history → expert angles → practical use) even when renaming
sections to fit domain vocabulary. What must never be dropped is section 1's verbatim-quote
discipline and section 4's must-debunk-not-repeat discipline — those two are where most of
the trust in a corpus is either earned or lost.
