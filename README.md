# hot-dev-kit

A reusable kit that operationalizes [HOT's Responsible AI guide](https://docs.hotosm.org/ai-guide/) for AI-assisted development on HOT projects - OpenAerialMap first, any HOT project later.

**The golden rule this kit enforces everywhere: you are the author, you are accountable. AI review FEEDS human review; it never replaces it.** Nothing in this kit approves, blocks, merges, or deploys.

## Status

Pilot (v0.1). Built and smoke-tested against a real `hotosm/openaerialmap` PR; not yet adopted by any HOT repo. This is a personal working repo (proposed for `hotosm/` adoption only if the pilot proves useful). Feedback welcome; nothing here is HOT policy - it *implements* the policy HOT already published.

## What's inside

Two layers, deliberately separate:

### 1. Rules templates (tool-neutral - for every contributor, human or AI)
Copied into each repo via a normal PR, then owned by that repo:

| Template | Becomes | Purpose |
|---|---|---|
| `templates/AGENTS.oam.md` | `AGENTS.md` | Repo facts: stack, commands, git flow, forbidden zones, risk tiers |
| `templates/pr-ai-disclosure.md` | PR template section | AI-disclosure block (tools used, what was generated, what was verified, risk tier) |
| `templates/CONTRIBUTING-ai-section.md` | `CONTRIBUTING.md` section | `Assisted-by:` commit trailer + disclosure conventions |
| `templates/REVIEW.md` | `REVIEW.md` | Repo-specific review criteria (read by the reviewer agents) |
| `templates/pull_request_template.md` | `.github/pull_request_template.md` | Full PR template including the disclosure block |
| `templates/pr-review` | `.pr-review` | Policy-pack pointer for multi-model review |

These work with any tooling (Claude Code, Codex, Gemini, Copilot, or no AI at all) and are the primary carrier of the rules.

### 2. The `hot-dev` Claude Code plugin (automation - opt-in accelerator)
This repo is its own plugin marketplace. The plugin adds:

- **`reviewer`** and **`security-reviewer`** subagents: fresh-context, strictly read-only (Read/Grep/Glob), findings by severity (Important / Nit / Pre-existing), never an approve/reject verdict.
- **`/hot-dev:review`**: reviews the current diff before a PR; adds the security lens automatically on auth/upload/deps/infra paths; closes with a risk-tier assessment.
- **`/hot-dev:audit`**: deterministic policy checks (PR size, forbidden-zone paths, dependency/license changes, secrets, disclosure conventions), plus an optional multi-model cross-review layer (via the external `orchestra` harness, if installed; degrades honestly to a PARTIAL report if not).

Install:
```
/plugin marketplace add cgiovando/hot-dev-kit
/plugin install hot-dev@hot-dev-kit
```

The plugin is never required to contribute to any repo. See `docs/how-to-adopt.md` and `docs/distribution.md`.

## Risk tiers (the human gate)

High-risk changes (auth, uploads/ingestion, geo/STAC domain logic, infra, dependencies, migrations, sensitive data, or large PRs) **require a human reviewer** - AI findings are input to that human. Low-risk changes need automated audit plus the author's own disclosed review. Full definition: `docs/risk-tiers.md`. When in doubt: HIGH.

## Roadmap

- [x] Rules templates (Layer A)
- [x] Reviewer + security-reviewer subagents, `/hot-dev:review`
- [x] `/hot-dev:audit` (deterministic layer + multi-model wiring)
- [ ] `/hot-dev:verify` (runs the actual test suite; never self-reports) and `/hot-dev:pr-scribe`
- [ ] Human-gated `deploy-staging` / `release` commands (propose, then STOP)
- [ ] Pilot write-up folded back into HOT's AI guide

## AI-assisted development

> This project was developed with significant assistance from AI coding tools.

- **[Claude Code](https://claude.ai/claude-code)** (Anthropic) - design, code generation, and documentation
- Plugin manifests validated with `claude plugin validate --strict`; the reviewer capability was smoke-tested against a real merged PR with findings spot-checked by the maintainer
- All content reviewed and owned by the maintainer, following the same disclosure conventions this kit ships (`Assisted-by:` trailers, disclosure blocks)

This disclosure follows the practices this kit exists to promote.

## License

[BSD-2-Clause](LICENSE) - matching OpenAerialMap, so templates can be copied into HOT repos without license friction.
