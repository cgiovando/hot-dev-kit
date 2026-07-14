# Risk tiers

Concrete definition of the risk-tiered human gate. Referenced by each repo's
`AGENTS.md`, the PR disclosure block, and the CONTRIBUTING AI section. Tool-neutral.

The gate exists to put human review where the risk is, and to reduce burden where
it is not. It never removes a human from a merge; it decides *which* human and *how
much* scrutiny.

## HIGH - human review REQUIRED
A qualified human reviewer must review and approve before merge. AI audit findings
are inputs to that human, never a substitute.

- auth / login (hanko, OSM OAuth, Google OAuth)
- upload and imagery ingestion pipelines
- STAC / geo domain logic (e.g. antimeridian polygon wrapping, projections, tiling)
- infrastructure: k8s, OpenTofu, AWS, CI/CD that can deploy
- dependency changes (new deps, version bumps with behavior change)
- database schema and migrations
- anything touching sensitive or personal data
- any PR above ~400 lines net (size itself is a risk signal)
- anything tagged `good first issue` is off-limits to AI entirely (reserved for humans)

Route HIGH reviews to the humans named in the repo's own AGENTS.md: the
architecture/backend (and geo) maintainer, and the infra/k8s owner. The kit
deliberately does not hardcode people; roles live here, names live with each repo.

## LOW - automated audit + author's own disclosed review
No second human reviewer strictly required (though always welcome). The author runs
the audit, reviews their own change, and discloses AI assistance openly.

- UI copy and microcopy
- styling within the established house style
- documentation
- tests-only changes
- small, localized bug fixes
- configuration that is not security-relevant

## When in doubt
Treat it as HIGH. Escalate to a human reviewer. The cost of an unnecessary human
look is small; the cost of an unreviewed forbidden-zone change is not.

## How this maps to process
- The PR disclosure block records the author's declared risk tier.
- For HIGH, the author must request the named human reviewer.
- The audit skill (kit Layer 1) surfaces signals that may bump a PR from LOW to HIGH
  (e.g. it touched an auth path, added a dependency, or exceeded the size threshold).
  Those are advisory prompts to a human, not automated blocks.
