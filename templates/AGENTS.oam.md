# AGENTS.md - OpenAerialMap (<repo-name>)

> Template from `hot-dev-kit`. Copy into a repo's root, fill the `<...>` slots,
> keep it under ~200 lines. Repo-specific facts live here (with the code);
> reusable process comes from the kit. Read by every AI tool and by humans.

## Mission
Cloud-native OpenAerialMap: get crisis imagery to responders.
<current phase / funding acknowledgment if public / delivery target>.
This repo is the <frontend | v2 monorepo | api | uploader> slice.

## Golden rule (non-negotiable)
You are the author. You are accountable. AI is a junior teammate: every line is
reviewed, disclosed, and owned by a human. **AI review FEEDS human review; it never
replaces it.** Never frame or build anything as "AI replaces human review."

## Stack (this repo)
- <frontend: React + TS + Vite + pnpm, @hotosm/ui, MapLibre, PMTiles, @developmentseed/stac-map>
- <backend: Python / uv, eoAPI (stac-fastapi-pgstac, titiler-pgstac), pgSTAC; ruff>
- <fill in only what this repo actually contains>

## Commands
- build: `<just build | pnpm build | ...>`
- test:  `<just test | pytest | pnpm test | ...>`
- lint:  `<just lint | ruff check | prettier ...>`
- CI: pre-commit.ci runs ruff, prettier, markdownlint, sqlfluff.

## Git flow
Fork and pull. Branches: `feature/` | `fix/` | `hotfix/` -> `dev` -> `stage` -> `main`.
One required reviewer. Small, focused PRs. Separate refactors from features.
Draft-first for work in progress.

## Forbidden / high-risk zones (REQUIRE a human reviewer)
Route these to <@architecture-reviewer> or <@infra-reviewer> (fill in below):
- architecture and new dependencies
- auth (hanko / OSM / Google OAuth)
- upload and imagery ingestion pipelines
- STAC / geo domain logic (e.g. antimeridian polygon wrapping)
- infra / k8s / OpenTofu
- DB / migrations
- anything touching sensitive data
- any PR above ~400 lines net

Never use AI on issues tagged `good first issue` (those are reserved for human newcomers).

## Risk tiers
See `hot-dev-kit/docs/risk-tiers.md`. HIGH = human review required (list above).
LOW = automated audit + the author's own review, disclosed openly (UI copy, styling
within house style, docs, tests-only, small localized fixes, non-security config).

## Rejected paths (don't retry)
<list dead-ends here as they are discovered, so AI does not repeat them>

## Conventions
- `Assisted-by: <tool>` trailer on every AI-assisted commit.
- AI-disclosure block in every PR (see `.github/pull_request_template.md`).
- See `CONTRIBUTING.md` (AI section) for the full convention.

## Adopt the kit (Claude Code users)
This repo can enable the `hot-dev` plugin from the `hotosm/hot-dev-kit` marketplace
for review / audit / verify skills. The plugin is an accelerator for Claude Code
users; it is NOT required to contribute. The rules above bind everyone regardless
of tooling. See `hot-dev-kit/docs/how-to-adopt.md`.

## Human coordination
Use GitHub handles (the public routing interface), not full names:
- <@architecture-reviewer> - architecture / backend authority; forbidden-zone reviews.
- <@infra-reviewer> - infra / k8s / AWS; all deploy and infra changes.
- <@product-owner> - verifies definition-of-done on staging.
