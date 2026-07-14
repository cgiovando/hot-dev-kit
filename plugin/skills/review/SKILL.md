---
description: Run the HOT advisory review on the current change - launches the fresh-context reviewer subagent (and the security-reviewer when the diff touches security-relevant paths) and reports findings by severity for a human. Use before opening or updating a PR, or when asked to review current changes the HOT way.
---

# /hot-dev:review - advisory review of the current change

Run a fresh-context, read-only review of the working change. Findings FEED the
human review step; this skill never approves, blocks, or merges anything.

## Procedure

1. **Determine the base and compute the diff.**
   - If the user named a base (branch/ref), use it: `git diff <base>...HEAD`.
   - Else if a `dev` branch exists (HOT flow: feature -> dev), use
     `git diff dev...HEAD`.
   - Else use uncommitted work: `git diff HEAD` plus untracked files
     (`git status --porcelain`), appending untracked file contents.
   - If the diff is empty, say so and stop.

2. **Gather criteria context.** Note whether the repo has `REVIEW.md` and
   `AGENTS.md` at its root (the agents read them themselves; just confirm they
   exist so you can tell the user which criteria applied).

3. **Launch the `reviewer` agent** (from this plugin) with a prompt containing:
   - the full diff (verbatim, in a fenced block),
   - the list of changed files,
   - one line of intent context if the user provided any (what the change is
     supposed to do).
   Do not summarize the diff for the agent; pass it whole. If the diff is too
   large to pass whole, that is itself a finding: flag that the change exceeds
   small-PR discipline and suggest splitting; then review the largest coherent
   subset.

4. **Decide whether to also launch `security-reviewer`.** Launch it (in
   parallel, same diff) if ANY of:
   - changed paths match auth/oauth/login/session, upload/ingest/imagery
     pipeline, k8s/infra/terraform/opentofu/.github/workflows, db/migration
   - the diff adds or changes a dependency manifest or lockfile
   - the diff touches SQL, subprocess/exec, file path handling, or CORS/CSP
   - the user asked for a security review.

5. **Report to the user**, merged and grouped by severity exactly as the
   agents return them: **Important**, then **Nit**, then **Pre-existing**.
   Deduplicate overlapping findings. Attribute security findings to the
   security lens.

6. **Close with the risk-tier line.** State which tier the change looks like
   (HIGH: any forbidden-zone touch or > ~400 net lines; else LOW; when in
   doubt HIGH) and what that means: HIGH requires the human reviewer named in
   the repo's AGENTS.md for that zone before merge; LOW requires the audit
   plus the author's own disclosed review. Remind the author to fill the
   AI-disclosure block in the PR and to use the `Assisted-by:` trailer if AI
   helped author the change.

## Hard rules
- Never state or imply an approve/reject verdict. The output is advisory input
  to humans.
- Never edit files, fix findings, commit, or push as part of this skill. If
  the user wants fixes applied, that is a separate, explicit follow-up.
- Do not review secrets or .env files' contents; if the diff contains what
  looks like a secret, flag it as an Important finding immediately.
