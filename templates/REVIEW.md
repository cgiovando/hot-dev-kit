# REVIEW.md - review criteria for OpenAerialMap (<repo-name>)

> Template from `hot-dev-kit`. Copy to a repo's root and tune. The kit's
> reviewer subagents read this file and apply it OVER their built-in defaults.
> Keep it short: only what is specific to this repo.

## What a good change looks like here
- Small and focused; refactors separated from features.
- Tests included for changed logic (Vitest for JS, PyTest for Python,
  Playwright for e2e).
- Passes ruff / prettier / markdownlint (pre-commit.ci runs them anyway).

## Repo-specific correctness traps
<keep only the relevant ones; add new traps as they are discovered>
- Antimeridian polygon wrapping (documented AI failure mode; treat any
  geometry code near lon 180 as suspect).
- BBox order is lon/lat (GeoJSON / STAC), not lat/lon.
- STAC datetimes are RFC 3339 UTC; open-ended ranges use `..`.
- COG / PMTiles: byte-range access patterns; do not buffer whole files.
- Tile coordinates are z/x/y; TMS vs XYZ y-flip.
- Imagery licensing: everything OAM serves is CC-BY 4.0 with OIN attribution;
  code must not strip or downgrade attribution.

## UI (if this repo has UI)
- Use @hotosm/ui components before hand-rolling.
- Every interactive control keyboard-operable with an accessible label.
- MapLibre interactions must not trap keyboard focus.

## Security hot paths (extra scrutiny + human review)
- Upload and imagery ingestion (path traversal, content-type confusion).
- Auth flows (hanko / OSM OAuth / Google).
- Anything constructing SQL or shell commands.

## Out of scope for AI review
Do not review or propose changes to: architecture decisions, dependency
selection, k8s/OpenTofu manifests. Flag them for the architecture reviewer or
the infra owner named in this repo's AGENTS.md instead.
