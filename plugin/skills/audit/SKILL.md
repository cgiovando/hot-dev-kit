---
description: Run the HOT policy audit on the current change - deterministic checks (secrets, dependency/license changes, AI-disclosure trailer, PR size, forbidden-zone paths) plus the orchestra multi-model cross-review (pr-review with the hot-ai policy pack). Use before opening a PR, especially on AI-assisted changes. Advisory; findings go to a human.
---

# /hot-dev:audit - policy + security audit of the current change

Two layers, run in this order: deterministic checks first (cheap, exact), then
the multi-model judgment layer. All output is advisory input for a human;
this skill never blocks, approves, or mutates the change.

## Layer 1 - deterministic checks

Determine the base as in /hot-dev:review (named base > `dev` > uncommitted work
vs HEAD). Then run and report each check:

1. **Size / small-PR discipline.**
   `git diff --shortstat <base>...HEAD` - if net changed lines exceed ~400,
   flag: size alone makes this HIGH tier (human reviewer required) and it
   should probably be split.

2. **Forbidden-zone paths.**
   `git diff --name-only <base>...HEAD` matched against: auth|oauth|login|
   session, upload|ingest, k8s|infra|tofu|terraform, migration, .github/
   workflows, and dependency manifests (package.json, pnpm-lock.yaml,
   pyproject.toml, uv.lock, requirements*). Any match => HIGH tier; name the
   zone and the required human reviewer (as named in the repo's AGENTS.md).

3. **Dependency and license check.** If dependency manifests changed, list
   every added/changed dependency. Each new dependency requires human
   sign-off. Check declared licenses of new deps against HOT's incompatible
   list (MPL 1.1, Apache 1.0/1.1, APSL 2, Ms-PL, NASA OSA, original BSD,
   CDDL 1.0, CPAL, CPL 1.0, EUPL 1.1/1.2, IBM PL 1.0, OSL <= 3.0); flag
   unknown licenses for manual verification.

4. **Secrets scan.** If `gitleaks` is installed:
   `gitleaks detect --no-banner --log-opts="<base>..HEAD"` (or `--no-git` on
   the working tree for uncommitted work). Otherwise grep the diff for
   credential patterns (AKIA[0-9A-Z]{16}, ghp_[A-Za-z0-9]{36}, sk-, xox[bap]-,
   PEM private-key BEGIN header lines, password/token/secret = "..."), and say
   the scan was heuristic-only. Any hit is a stop-and-tell-the-human finding.

5. **AI-disclosure conventions.**
   - `git log <base>..HEAD --format='%h %(trailers:key=Assisted-by,valueonly)'`
     - commits with AI-assisted content missing the `Assisted-by:` trailer are
     findings (ask the author rather than assuming; report which commits have
     it and which do not).
   - If a PR body/draft is available, check it contains the AI-disclosure
     block (tools used, what was generated, what was verified, risk tier).
   - Check the repo has the governance artifacts: `AGENTS.md` at root and a
     disclosure block in `.github/pull_request_template.md`. Missing ones are
     findings against the repo, reported as Pre-existing.

## Layer 2 - multi-model cross-review (orchestra)

Delegate the judgment layer to orchestra's read-only advisory gate, which fans
the change out to independent models (Codex + Antigravity/Gemini) under the
`hot-ai` policy pack (HOT's Responsible AI guide + dev practices):

1. Resolve the command: `orchestra` must be on PATH (it is a separate
   multi-model review harness; not bundled with this kit).
2. Run: `orchestra pr-review --base <base>` (add a short note argument with
   the change's intent if the user provided one). For a repo not under the
   `hotosm` GitHub org and without a `.pr-review` file, add
   `--pack hot-ai --pack default` explicitly.
3. This can take several minutes; run it in the background and continue
   assembling Layer 1 results while it works.
4. If orchestra is unavailable or fails, say so plainly and report the audit
   as PARTIAL (deterministic layer only). Do not simulate or paraphrase a
   multi-model review that did not run.

## Report

Present one combined report:
- **Risk tier verdict-for-a-human:** HIGH or LOW, with the specific triggers.
- **Deterministic findings** (checks 1-5), each with evidence.
- **Multi-model review:** orchestra's verdict line (PASS / NEEDS WORK /
  INCOMPLETE) and its findings, attributed per model where available.
- **What a human must do next:** for HIGH, which named human reviews it; for
  LOW, that the author's own disclosed review plus this audit satisfies the
  sanctioned exception.

Frame everything as burden reduction that feeds human review. Never present
the audit as a merge decision; the human decides.
