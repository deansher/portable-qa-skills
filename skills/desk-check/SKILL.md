---
name: desk-check
description: "Rigorous plan review methodology. Use for: validating release plans, deployment runbooks, migration plans, or any multi-step technical procedure before execution. Triggers: 'desk check', 'review the plan', 'check the plan', 'validate the plan', 'proof-read the runbook'."
---

# Desk Check

A desk check walks through a plan step by step, trying to *prove* each step does what's
needed and will succeed. The key principle: **if you cannot prove a step works, that's a
bug**. Treat every gap in the proof as a finding to fix before execution.

This is not a passive read-through. It requires actively gathering facts — reading scripts,
querying live system state, checking workflow names, verifying file paths — because plans
are written against an assumed state of the world that may have drifted.

---

## How to run a desk check

### Step 1 — Gather live facts first

Before touching the plan, query the current state of anything the plan assumes:

- **Running containers/services**: what versions/images are actually deployed? (`docker ps`,
  your orchestrator's describe/status commands)
- **Branch state**: what's actually on the integration and production branches in each repo?
  Are there diverged branches?
- **Script content**: read the actual deploy scripts, don't trust documentation about them
- **Workflow names**: list them live (e.g. `gh workflow list`) — names change
- **File paths and manifest names**: verify they exist and are where claimed
- **Environment config**: read the actual config files (environment manifests, task
  definitions, compose files, etc.), not descriptions of them

The plan was written at a point in time. Gaps between the plan's assumptions and current
reality are the most common source of bugs.

### Step 2 — Walk each stage

For each stage, write down:

1. **What it claims to do**
2. **The proof**: why each command achieves the claimed goal, given the facts you gathered
3. **Verdict**: PASS, PASS with note, or BUG

A stage PASSES only when you can trace a complete path from its inputs to its outputs
without any gaps, assumptions, or "this should work" hand-waves.

### Step 3 — Report findings

Report each stage with its verdict and the reasoning. Follow with a summary of all required
fixes. Distinguish:

- **Must fix before running** — correctness bugs that will cause failure or wrong behavior
- **Worth fixing** — gaps, missing validations, minor inconsistencies
- **PASS with note** — correct but incomplete; note what to watch for

---

## What to look for

These are the bug patterns most commonly found in desk checks:

### Variable scoping
Shell variables are not automatically visible to subprocesses. A pattern like:

```bash
MY_VAR="value"
python3 -c "import os; print(os.environ['MY_VAR'])"  # KeyError — not exported
```

requires `export MY_VAR` first. Check every place a variable set in one shell context
is consumed by a subprocess (python3, ruby, node, etc.).

### Filename collisions across stages
If two stages write to the same file path, the second silently overwrites the first.
Common in release plans where a "deployment manifest" and a "post-deploy capture manifest"
accidentally share a name. Trace every filename from where it's written to where it's read.

### Wrong tool or workflow names
Plans often reference workflow names or script flags that have since been renamed. Always
verify live: `gh workflow list`, `./script.sh --help`, `cat the-script.sh`. A command
that references a nonexistent workflow will fail silently or with a confusing error.

### Incomplete "same pattern" steps
A step that says "same as above, for service X" without spelling out the commands is a
reliability hazard under time pressure. Every step in a runbook that will be executed
during a deployment should be fully spelled out.

### Naming assumptions vs live state
Plans often contain commands pinned to names or revisions — a workflow file, a task or
service definition revision, a config version — that were correct when written but have
changed. Verify revision/version numbers, resource identifiers, workflow file names, and
registry/repository names against live state.

### Side effects beyond stated scope
Understand the full behavior of each command — not just what the plan says it does, but
what else it touches. For example: a deploy script that targets one named component may
also restart containers belonging to other services grouped under that component. Read
the script and its templates/config to know what a "component" actually includes.

### Sequencing and dependencies
Verify that every stage's inputs are guaranteed to be available from prior stages. Flag
any implicit ordering assumption that the plan doesn't enforce explicitly.

### Rollback manifest correctness
Rollback sections are often written against old state. Verify that the named rollback
manifests/artifacts exist, are committed, and correctly describe the intended prior state.

---

## Output format

### Per-stage entries
```
### Stage N — <name> — PASS | PASS with note | BUG

<reasoning: why this stage does/doesn't work, referencing facts gathered>
```

### Summary
```
## Summary of required fixes

**Must fix before running:**
1. Bug description, stage reference, fix

**Worth fixing:**
1. Gap description, stage reference, suggestion
```

---

## Example findings from a real desk check (a production release plan)

These illustrate what the methodology surfaces:

- **`os.environ['NEW_IMAGE']` KeyError** — shell variable not exported before a python3
  call. Discovered by tracing the variable from assignment to consumption across a
  subprocess boundary.

- **Filename collision** — the deployment manifest and the post-deploy capture manifest
  were both named `<date>-<env>.yml`. Discovered by tracing filenames written in one stage
  against filenames written in a later stage.

- **Wrong workflow name** — the plan said to use a `"Build Image"` workflow for two repos
  that actually had a differently-named workflow targeting the production registry
  directly, making an entire image-promotion stage unnecessary. Discovered by running
  `gh workflow list` live.

- **Incomplete step** — one service's deploy step said "same pattern as above" with only
  the variable setup spelled out, missing the full describe/modify/register/update/wait
  sequence that the pattern actually required.

- **Unexpected side effect** — a deploy script invoked with `--component <name>` restarted
  two additional services' containers beyond the two the plan named. Discovered by reading
  the script and the compose template it rendered.
