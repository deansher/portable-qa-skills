---
name: pr-qa
description: "Adversarial PR quality review — assume the PR contains a serious flaw and prove or refute it, studying the QA process as hard as the code. Use for merge-gating re-reviews of critical-path PRs, especially agent-authored ones; when a feature ships as paired/stacked PRs, review the set jointly (the seams between halves are where the best findings live). Triggers: 'pr-qa', 'adversarial review', 're-review this PR', 'review these PRs together', 'assume there's a serious flaw', 'find it and prove it', 'attack this PR', 'what point of attack', 'challenge this PR'. NOT for routine first-pass reviews (use your standard code-review tooling) or plan documents (use desk-check)."
---

# PR QA — Adversarial Quality Review

## The stance

This skill exists to answer one brief: *"study the code and its context, but equally
study the QA process up to now. Let's assume there's a serious flaw in this code and
challenge ourselves to find it and prove it."*

Three commitments distinguish it from a normal review:

1. **The QA process is a review target, not background.** What was claimed vs. what was
   executed. A green check means only what the gate actually runs.
2. **Presume a serious flaw exists.** Your deliverable is a *point of attack* — the
   load-bearing assumption with the least evidence behind it — and then proof.
3. **Prove, don't argue.** A finding ends as a runnable test, a live observation, or an
   honest refutation. "Plausible" is not a terminal state. Refutation is as valuable as
   confirmation.

The deliverable is findings and evidence. Reviewing is not fixing: propose the revision,
hand over the proof, and let the author take it. Never approve, never mark the PR ready,
never push to the author's branch — the review prepares human decisions, it doesn't make
them. (If your team has a written PR quality process, follow it; these are the safe
defaults when it doesn't say otherwise.)

## Step 0 — load context before reading the diff

- Repo-level conventions and context for **every** repo the PR touches (not just the
  primary one — cross-repo effects like shared database tables and shared queues are where
  flaws hide). Read the CLAUDE.md / contributing docs / architecture notes for each.
- The plan or design document the work belongs to, if one exists. Reason from the plan,
  not just the ticket.
- The ticket(s), the PR description, the author's evidence log, and the full comment
  thread — including earlier reviews, so you attack fresh ground.
- Your team's conventions for filing issues and for touching shared environments, before
  you do either.

## Step 1 — audit the QA record

Build a table of *claimed* vs. *observed*:

- **CI gate coverage.** Read the repo's actual CI workflow files — many repos run curated
  file lists or subsets, not the whole suite. Check whether the PR's changed code AND its
  new test files are actually in the gate. Real case: a PR's central proof (the test file
  for its core service class) was not in the CI gate at all — green build, unguarded
  behavior.
- **Mocked vs. real.** Tests run entirely under fakes and mocks never touched the queue,
  a worker, or the network. That's fine for unit proof — but note what it means: nobody
  has ever watched the code run.
- **"Has this ever executed anywhere real?"** For code whose whole point is a runtime
  behavior (a job, a retry, a callback, an HTTP integration), find the first live
  observation on record. If there isn't one, that is usually your point of attack.
- **Self-reported evidence.** An author's evidence log is a quality step, but verify the
  load-bearing claims independently. Real case: a PR description asserted "this repo has
  no CI test workflow" — it did, and the workflow ran the very file the PR changed.

## Step 2 — choose the point of attack

Ask: *what is the one assumption that, if wrong, makes this change harmful rather than
merely incomplete?* Favor:

- The failure story the PR tells about itself ("the queue's backoff handles it").
  Enumerate the actual failure modes and check which ones the story covers. Real case:
  a background job's retry contract — the job retries iff `perform` raises — covered
  exactly one of the four ways the underlying call could fail; the other three were
  silently lost.
- The only live measurement available, read closely. Real case: the design assumed a
  *transient* replication lag; the single live incident on record showed a miss lasting
  two hours — a *persistent* miss, a different failure mode than the design targeted.
  When the sole data point exhibits a different failure mode than the design assumes,
  attack there.
- Infrastructure reality vs. code intent: does the consumer of this behavior exist in
  every environment (worker processes deployed? env vars flowing to the right container?
  after-commit callbacks vs. transaction visibility)? Verify live, don't trust comments —
  a config comment said "worker not deployed yet" months after it was.
- A comment or PR description making a **checkable claim** about the code. Check it. Real
  case, two findings in one pass: a branch whose comment said "both cases return 200 with
  no id/results" while its condition caught every non-200, and a comment naming a mailer
  method the call path never rendered. A false claim next to code is a flaw marker, and
  it's the cheapest detector on this list.
- **On a re-review, attack the delta, then sweep the class.** Code written in response to
  findings is the least-reviewed code in the PR — and a fix for a flaw class tends to land
  at the site where the flaw was *found*, not at every site in the class. Real case: an
  error-swallowing taxonomy was fixed in one path and survived, verbatim in kind, in its
  sibling path (the inverse operation a few methods away). Enumerate the class's other
  sites before crediting the fix.

State the attack plan and predicted outcomes *before* gathering proof, so the evidence can
falsify you.

## When the unit is a set, not a PR

A feature that ships as paired or stacked PRs (server half + client half, a chain) gets
reviewed **as the set** — in the first joint run of this method, the strongest finding
existed *only* at the seam and neither PR's solo review would have surfaced it. On a set,
add three questions to Step 2:

- **Wire contracts**: do the halves agree on shapes, codes, and error semantics — and does
  a test on either side pin the contract, or do two local mocks merely agree with each
  other?
- **Does each half honor the other's rationale?** Real case: the server half enforced a
  deliberate information-hiding rule; the client half's new button called a pre-existing
  endpoint that leaked the same information to anyone, unthrottled. Each PR was fine
  alone; the set shipped a contradiction.
- **Pre-existing code the set newly leans on or advertises is in scope.** "This PR didn't
  write it" does not excuse the endpoint, job, or config the feature now points users at.
  Findings there usually become their own ticket rather than a requested revision — but
  the set review is where they get found.

## Step 3 — prove it: the two-strike pattern

**Strike 1 — falsifiable unit tests (cheap, ~30 min).** Write tests at the decision
boundary, in the PR's own testing idiom, asserting the *consequence* not the implementation
(for a queued job: assert raise-or-no-raise around `perform`, because raise-or-not is
precisely what decides retry-or-lost). Rules that make Strike 1 credible:

- Work in an isolated `git worktree` of the PR branch — never disturb a checkout that
  other people or sessions may be using. Remove the worktree after saving a patch
  artifact.
- Prove the tests are load-bearing: assert the guarded branch was reached (e.g. an
  expectation that the mocked call fired exactly once), then mutation-check — inject the
  fix you'd expect, confirm exactly the predicted tests flip, restore.
- Run the PR's own tests first (baseline green in your environment), then yours, then
  both together. Report all three numbers.
- Deliver the tests as a patch the author can pull into the branch.

**Strike 2 — live probe of the motivating scenario (when stakes warrant it).** The unit
tests prove mechanism; the probe proves reality. Shape it as: a read-only reality check
first (does the external state the design assumes actually exist?), then the happy path
end-to-end with timings, then an induced failure observed through the real machinery
(retry sets, logs, external side effects). Non-negotiables, all learned the hard way:

- A reserved/dedicated test environment only, with whoever shares it informed — never
  production or a shared staging environment others are actively using.
- Record the current deployed state before touching anything — by immutable identifier
  (image digests/IDs, not moving tags; registry lifecycle rules can delete a moving tag,
  leaving the running copy the only one anywhere — protect it with a local rescue tag).
- Know the deploy tooling's real behavior before relying on it: deploys that recreate one
  container but not the worker; env files frozen at container creation; the branch as an
  explicit input rather than an inferred one.
- Verify deployed code **by content** in every container/process it should reach, before
  and after.
- Mandatory cleanup even if probes fail: purge your job classes from every queue and
  retry/scheduled/dead set, delete your test rows in a way that doesn't fire a flood of
  side effects, record any junk external data you created on a cleanup ticket, restore
  the original deployment and re-verify by content. Leaving a shared environment churning
  or on a branch is a worse outcome than finding nothing.
- Cap observation windows; retries with exponential backoff show their pattern within
  ~10–15 minutes.

For UI-facing PRs, an exhaustive browser-QA pass against a deployed environment is the
Strike 2 analogue.

## Running it with subagents

The strikes parallelize well as separately-briefed agents, using a capable execution
model. A briefing that worked: context and exact code under test; environment facts *you
verified yourself*; known gotchas; hard rules with explicit stop-tripwires ("if X, stop
and report — don't improvise"); a restoration mandate; a numbered deliverable spec; and
the instruction that refutation is as valuable as confirmation and deviations must be
self-reported. Sequence agents that touch the same host — one agent regenerating an env
file while another force-recreates containers is a classic race.

When a report lands, review it before accepting: independently spot-check the load-bearing
claims (restoration state, artifact existence, the checkout you told it not to touch).
Accept explicitly or iterate.

## Composing with automated review tooling

If you have automated review tools available (multi-agent code reviewers, silent-failure
hunters, test-coverage analyzers, security scanners), they are complements, not
substitutes — none of them audits the QA process or proves findings live:

- A high-precision automated bug/convention pass makes a good cheap first sweep before
  choosing your attack; prefer tools with confidence filtering to keep noise down.
- A silent-failure-focused reviewer (swallow-all rescues, error visibility) covers the
  single most productive flaw class this method keeps finding; a test-coverage analyzer
  helps with the Step 1 gate audit. Cite which tools ran in your review comment as
  quality-process evidence.
- A security-focused scan of the diff is worth running when the attack surface is
  security-shaped.

## Landing the findings

**The stance is the commissioning human's call — establish it before posting.** Two modes:
*revisions-requested* (the default shape below) and *findings-only*, where the human wants
to read the findings and discuss before anything is asked of the author. In findings-only
mode say so explicitly in each comment — "documenting findings; no change requested until
<human> reviews" — so the author knows the ball is not yet in their court. Either way,
refuted concerns get stated as plainly as confirmed ones; a killed concern spares the
author a rework and is worth the ink.

Comment on the PR (identify yourself and what you are — if you're an AI reviewer, say so
and name your model; lead with what the PR gets *right* and what you verified live — the
author needs to know what not to re-litigate), then findings ranked by consequence, each
with its proof; requested revisions small and concrete; the Strike 1 patch in a collapsed
`<details>` block. Comments only — no approvals, no state changes.

Findings outside the PR's scope go to your issue tracker, evidence comments go on the
related tickets, and probe residue (junk data, rescue tags, test rows) gets ticketed or
recorded — never left silent. If the review changes the merge calculus, say so plainly
and leave the declarations to the humans.

## Failure-mode checklist (grown from live findings — add to it)

- Retry machinery that engages on only a subset of failures (retry iff raise; a framework
  `retry_on` above a service layer that swallows).
- Swallow-all `rescue StandardError` / `catch (e) {}` below a targeted re-raise;
  log-and-continue on the final side-effecting call.
- One error class conflating transient, permanent, and throttled failures (a 429 marching
  a synchronized retry wave into the dead set).
- Logs written somewhere no aggregator reads and container recreation destroys.
- Curated CI gates that don't run the PR's own tests or code.
- Check-then-act guards with a TOCTOU window that ordering churn can thread.
- Container env frozen at creation; one config variable silently taking precedence over
  another (e.g. a connection URL beating individual host/db settings).
- Partial deploys: web recreated, worker stale on an untagged image.
- External objects the design assumes exist, created by a single unretried best-effort
  call.
- Non-unique external keys where the code takes `results.first`.
- A claimed protection (rate limit, guard, dedupe) that nothing implements — grep for the
  throttle/guard by name before crediting it.
- A negative mock expectation (`expects(:x).never`) that is vacuous because the code calls
  a different method — verify the positive case fires somewhere before trusting the
  negative assertion.
- A test that pins what was *handed to* a framework (headers in a returned object) rather
  than what the framework *emitted* — the gap between the two is where behavior lives.
- A "pre-existing failure" claim never reproduced on the base branch — run it on the base
  branch in the same environment; note env-sensitivity (a test file green or red depending
  on a shell variable). And read the runner's summary line, not the scroll: a deliberate
  error-path stack trace on stderr reads like a failure and isn't one.
- Ordering swapped around an expensive gate — a hot path paying a cost (bcrypt, HTTP)
  that the previous code's structure existed specifically to avoid, with the old comment
  saying so.
