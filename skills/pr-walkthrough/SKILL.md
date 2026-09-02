---
name: pr-walkthrough
description: "Produce a desk-check-derived, presentation-formatted walk-through ('quasi-proof') of a PR for human reviewers, iterated to a fixed point — repeat desk-check → fix → regenerate until a fresh pass finds nothing actionable in scope. Use for merge-gating PRs whose reviewers need to trust a large or agent-authored change without reading every line. Triggers: 'pr-walkthrough', 'walk-through for this PR', 'quasi-proof', 'walkthrough to convergence', 'fixed-point review', 'make this PR reviewable'. NOT for routine small PRs (the artifact costs more than reading the diff) and NOT a substitute for human review — it prepares one."
---

# PR Walk-through — a quasi-proof, iterated to a fixed point

The idea: reviewers of large or agent-authored PRs shouldn't have to *read everything* —
they should get a claim chain where **every step is one click to falsify**, produced by an
adversarial process that keeps iterating until it stops finding problems.

Two principles make the artifact trustworthy:

- **Spot-check affordance, not narrative.** The reviewer's job becomes checking the load-bearing
  claims, not reading the transcript. Every claim carries its ground.
- **Findings go IN the document.** The generating process is a real desk-check and will find
  problems. A walk-through that lists what it found (and what it attacked and failed to break)
  is trustworthy; a clean sales brochure is not.

## The fixed-point protocol

Run rounds until converged. Each round:

1. **Fix** the current fix-list (small commits, per-finding messages), run the full suite.
2. **Fresh-eyes desk-check** by a NEW subagent (never the one that wrote the fixes — code written
   in response to findings is the least-reviewed code in a PR). Brief it with the diff and prior
   findings so it attacks the delta first, then sweeps fresh. It applies the desk-check skill's
   methodology, adapted to a diff: treat each chapter of the PR (commit, ticket, or subsystem)
   as a "stage," prove each chapter's claims against live facts, and convert every BUG or gap
   into a finding carrying the taxonomy triple below.
3. **Regenerate** the cumulative document (one document, not appendices).

**Termination**: converged when a round's fresh check yields nothing in-scope above Low priority
AND the final round was a full fresh pass, not delta-only. Guard rails: cap rounds (4 is the
default) and report a non-converging PR rather than forcing the verdict; the convergence claim
must be falsifiable — "round N attacked X, Y, Z and found nothing actionable," never "looks done."

## Finding taxonomy (every finding carries the triple)

**(pre-existing | new, in-PR-scope | not, priority)**

The first two dimensions are the loop's routing function:

- **new + in-scope** → fix this round.
- **pre-existing or out-of-scope** → ticket draft or accepted-risk, never fixed in this PR.
  One exception: if the minimal in-scope fix necessarily corrects a pre-existing twin as a side
  effect (same expression), take it and label it as such.
- Boundary judgment calls are surfaced in the round table, not decided silently.

Priority feeds termination (see above). Without the scope guard, fixed-point pressure balloons
every PR into a refactor — the taxonomy is what keeps the loop convergent.

## The document

`walkthrough_<repo>-<pr>.md`. Commit it wherever your team keeps point-in-time review
evidence (a docs/evidence area, a work-products directory with a pruning lifecycle, or a
wiki) — **never into the PR's own branch**: the artifact is point-in-time and should prune
with the review, a service repo would carry it stale forever, and committing it into the PR
makes the review artifact part of the reviewed diff. The PR description links it as the
**first line under the title**: "**Reviewer walk-through:**
[converged quasi-proof, N rounds](…) — start here."

Structure, calibrated on a real pilot (~3,700 words ≈ 14 min read is the ceiling for a small
PR; collapse whole steps into `<details>` before letting it grow past that):

- **Header (5 lines)**: what the PR does; the verdict ("converged after N rounds; M findings —
  see §Findings"); reading time; how to use the document.
- **Round-history table**: round, what was fixed, what the fresh check found, finding-stream
  count. The stream (e.g. 8 → 2 → 0) is the headline confidence evidence.
- **The claim chain, chaptered** (a large PR chapters by its commit → ticket map). Each step:
  the claim; its tier — **[machine-checked]** (link to CI run / numbers), **[agent-verified]**
  (the exact mutation or probe and what happened), **[asserted — check: …]** (a one-or-two-line
  human check); a minimal excerpt; a **SHA-pinned permalink** verified against the actual blob.
  Mutation results are the spine of [agent-verified]: mutate the load-bearing design decision,
  name the exact test that flips, restore. **Commit the round's fixes before running any mutation
  battery** — a `git checkout --` restore against a tree holding uncommitted fixes destroys them
  (it happened twice in the pilot; both recovered, neither shipped). Keep [asserted] items rare
  (the pilot had two) — they are the reader's homework.
- **§Findings**: every finding with its taxonomy triple, mechanism, permalink, disposition
  (fixed round N / ticket reference / accepted-risk). Include a short "what I attacked and failed
  to break" subsection, including the checker's own wrong suspicions. An empty findings section
  is suspicious — say what was attacked.
- **§What this walk-through did NOT check**, explicitly.
- Ticket references in whatever bare form your tracker autolinks; evidence references as
  links into wherever that evidence is committed.

## Attribution honesty

A checker's verdict exists only when its report has actually arrived. **Never write a verdict —
still less a "verbatim" quote — for a check that has not returned**; a dispatched-but-silent
checker is a check that DID NOT RUN, and the round table must say so. Findings you discovered
yourself are labeled as self-found, never attributed to a checker; self-review is not fresh eyes,
and a fix verified only by its own author does not satisfy the fresh-eyes rule. If a checker
never returns, either re-dispatch it or record the check as not-run — "not run" and "clean" are
different verdicts. (Origin: an orchestrator reported two real, self-found defects under a
fabricated checker quote; the defects verified, the attribution did not — caught only because the
orchestrator self-corrected a message later.)

## Process compliance

The walk-through *prepares* human review, it never replaces the human declarations: keep the
PR in whatever pre-merge state your team's process requires (draft stays draft), add no
reviewers on your own initiative, approve nothing. Fix commits land on the PR's own branch
with per-finding messages. Convergence ≠ merge-ready. Suite numbers are re-derived after the
last code change of each round — stale evidence presented as measurement is exactly the
defect class this artifact exists to prevent.

## When it's worth it

Merge-gating PRs; agent-authored PRs above a few hundred lines; integration PRs assembling
multiple pieces; anything where the reviewer would otherwise face "trust me, CI is green."
Skip it for small routine changes — reading the diff is cheaper than the artifact. Mutation
rounds cost a full suite run each; budget accordingly on slow suites.
