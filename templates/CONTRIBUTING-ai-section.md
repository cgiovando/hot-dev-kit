# Contributing: AI assistance (section to add to CONTRIBUTING.md)

Paste this into a repo's `CONTRIBUTING.md`. Tool-neutral and binding on all
contributors regardless of which AI tool (if any) they use.

---

## Using AI assistance

AI tools (Claude Code, Codex, Gemini, Copilot, and others) are welcome as
assistants. Two rules make their use safe and transparent.

### 1. You are the author
You are accountable for every line you submit, whether or not an AI wrote it.
AI review is advisory: it feeds your review and a human reviewer's review. It
never approves or blocks a merge, and it never replaces human review.

### 2. Disclose the assistance
- **Commit trailer.** Add an `Assisted-by:` trailer to any commit an AI helped
  produce, naming the tool. One trailer per tool.

  ```
  Fix antimeridian wrap in tile bounds

  Assisted-by: Claude Code
  ```

  Multiple tools:

  ```
  Assisted-by: Claude Code
  Assisted-by: Codex
  ```

- **PR disclosure block.** Fill in the AI-disclosure block in the PR template
  (tools used, what was AI-generated, what you verified, risk tier).

### Risk tiers
High-risk / forbidden-zone changes (auth, upload and imagery ingestion, STAC/geo
domain logic, infra/k8s, dependencies, DB/migrations, sensitive data, or large
PRs) REQUIRE a human reviewer. Low-risk changes need automated audit plus your
own disclosed review. See `hot-dev-kit/docs/risk-tiers.md` for the full list.

Never use AI on issues tagged `good first issue`; those are reserved for human
newcomers learning the codebase.
