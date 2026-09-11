# Portable QA Skills

Three project- and organization-agnostic QA methodology skills for Claude Code, distilled
from an engineering team's working practice. Every incident and example referenced in the
skills is real; identifying details have been removed, the lessons kept.

## The skills

| Skill | What it does | When |
| --- | --- | --- |
| **desk-check** | Walk a plan/runbook step by step and *prove* each step will work, gathering live facts first. If you can't prove a step, that's a finding. | Before executing any multi-step technical procedure: release plans, migrations, runbooks. |
| **pr-qa** | Adversarial PR quality review: assume a serious flaw exists, audit the QA record as hard as the code, choose a point of attack, and prove or refute it (falsifiable tests, then a live probe when stakes warrant). | Merge-gating re-reviews of critical-path PRs, especially agent-authored ones; paired/stacked PRs reviewed as a set. |
| **pr-walkthrough** | Produce a reviewer-facing "quasi-proof" of a PR, iterated desk-check → fix → regenerate to a fixed point, with every claim one click to falsify. | Large or agent-authored merge-gating PRs whose reviewers shouldn't have to read every line. |

They compose: **pr-walkthrough** runs **desk-check** as its inner loop; **pr-qa** names
desk-check as the right tool for plan documents and pairs naturally with browser QA and
automated review tooling as its "Strike 2" and first-sweep complements.

## Install

**As personal skills, shared by Claude Code and Codex (recommended):** the skills use
only Agent Skills spec frontmatter and no host-specific constructs, so one checkout can
serve both hosts through per-skill symlinks. Codex reads `~/.agents/skills/`; Claude Code
reads `~/.claude/skills/`.

```bash
mkdir -p ~/.agents/skills ~/.claude/skills
for s in desk-check pr-qa pr-walkthrough; do
  ln -sfn "$PWD/skills/$s" ~/.agents/skills/$s
  ln -sfn ../../.agents/skills/$s ~/.claude/skills/$s
done
```

Edits to the checkout take effect live in both hosts. To validate the frontmatter, point
Claude Code at the real directory (it does not follow symlinks when validating):
`claude plugin validate skills --strict`.

**As a Claude Code plugin** (Claude Code only; installs a copy pinned to a commit, so
re-run the install to pick up changes):

```text
/plugin marketplace add /path/to/portable-qa-skills
/plugin install qa-skills@portable-qa-skills
```

(For a marketplace added from a git URL, the same two commands work with the URL in place
of the path.)

Or copy any `skills/<name>/` directory into a project's `.claude/skills/` (shared with the
team via the repo) or your `~/.claude/skills/` (personal, all projects).

## Recommended companions: Anthropic's review plugins

The skills work standalone, but **pr-qa** composes with automated review tooling as its
cheap first sweep and complements ("Composing with automated review tooling"). The tools
it was written alongside are in Anthropic's official plugin marketplace
(`claude-plugins-official`, pre-configured in recent Claude Code versions; add manually
with `/plugin marketplace add anthropics/claude-plugins-official` if missing):

```text
/plugin install pr-review-toolkit@claude-plugins-official
/plugin install claude-security@claude-plugins-official
```

- **pr-review-toolkit** — the specialized review agents pr-qa leans on most:
  `silent-failure-hunter` (the swallowed-error flaw class that dominates pr-qa's
  failure-mode checklist) and `pr-test-analyzer` (helps the Step 1 CI-gate audit), plus
  `code-reviewer`, `comment-analyzer`, and `type-design-analyzer`.
- **claude-security** — adversarially-verified security scanning, for when the point of
  attack is security-shaped.
- **/code-review** — built into Claude Code (no install needed); a high-precision
  multi-agent bug pass that makes a good first sweep before choosing your attack. (An
  optional `code-review@claude-plugins-official` plugin also exists.)

## Shared assumptions

The skills assume a fairly standard setup — GitHub-style PRs and CI, an issue tracker, git
worktrees available — and a team norm that **agents review and gather evidence but humans
make the declarations** (ready-for-review, approval, merge). Where your team's written
process differs, it wins.
