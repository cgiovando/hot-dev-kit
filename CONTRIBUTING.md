# Contributing to hot-dev-kit

This kit ships conventions for AI-assisted development on HOT projects, so it
holds itself to them.

## How to contribute

- Open changes as small, focused PRs from a feature branch (`feature/` or
  `fix/`) against `main`. Separate refactors from features.
- Commit messages follow [Conventional Commits](https://www.conventionalcommits.org/)
  (`feat:`, `fix:`, `docs:`, ...).
- Fill in the PR template, including the AI-disclosure section.
- Plugin changes (`plugin/`) must pass `claude plugin validate ./plugin --strict`
  and get a version bump in `plugin/.claude-plugin/plugin.json` so installed
  copies update.
- Template changes (`templates/`) do not propagate to repos that already copied
  them; note in the PR whether downstream repos should be told.

## Using AI assistance

AI tools (Claude Code, Codex, Gemini, Copilot, and others) are welcome as
assistants. Two rules make their use safe and transparent.

### 1. You are the author
You are accountable for every line you submit, whether or not an AI wrote it.
AI review is advisory: it feeds your review and a human reviewer's review. It
never approves or blocks a merge, and it never replaces human review.

### 2. Disclose the assistance
- Add an `Assisted-by: <tool>` trailer to any commit an AI helped produce
  (one trailer per tool).
- Fill in the AI-disclosure block in the PR template (tools used, what was
  AI-generated, what you reviewed and verified, risk tier).

### Risk tiers
See `docs/risk-tiers.md`. For this repo specifically, treat as HIGH (get a
second human) anything touching the plugin's agent prompts or audit logic in a
way that weakens the advisory-only guarantees, and anything adding hooks
(hooks execute code on users' machines - that is a supply-chain surface).
Docs and template wording fixes are LOW.

## Repo agent rules

This repo's own agent guidance lives in this file and the README rather than a
committed root `AGENTS.md` (the maintainer's tooling keeps that filename
local-only on public repos). If you contribute with an AI agent: honor the
Golden Rule above, keep PRs small, and never weaken the "advisory only, humans
own every merge and deploy" framing anywhere in the kit.
