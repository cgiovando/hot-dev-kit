# Distribution & team sharing

*How the kit reaches the rest of the HOT team. Companion to `how-to-adopt.md`.*

## Two things get shared - don't conflate them

1. **Rules / process / goals — tool-neutral, for EVERYONE (and every tool, and humans).**
   These live as `AGENTS.md`, `CONTRIBUTING.md` (AI section), the AI-disclosure PR template, and HOT's AI guide - inside each repo and in `hotosm/docs`. They are read by Claude Code, Codex, Antigravity/Gemini, Copilot, *and* human contributors. The HOT team is multi-tool, so the rules must NOT depend on anyone running the plugin.

2. **Automation / capabilities — Claude Code-specific, for Claude Code users.**
   Skills, subagents, commands, and enforcement hooks. Delivered as the **plugin**. Only benefits teammates who use Claude Code.

**The plugin operationalizes and enforces the rules for Claude Code users; it is not where the rules primarily live.** Someone on Codex or reviewing by hand still gets the rules via `AGENTS.md`/PR template/HOT guide.

## How Claude Code plugins are actually shared (mechanics)

- A plugin is distributed through a **marketplace** = a git repo containing `.claude-plugin/marketplace.json` that lists one or more plugins. A single repo can be **both** the plugin source and its own marketplace.
- A teammate adds it once: `/plugin marketplace add hotosm/hot-dev-kit`, then `/plugin install <name>@hot-dev-kit`, then enable.
- **Team auto-adoption (the good part):** a consuming repo commits a `.claude/settings.json` declaring the marketplace (`extraKnownMarketplaces`) and enabling the plugin (`enabledPlugins`). Anyone who opens that repo in Claude Code is pointed at the marketplace and gets the plugin enabled - no manual setup. *(Confirm exact setting keys against live docs at build time.)*
- **Org-wide enforcement (optional, later):** HOT could deploy managed settings to pin/allow the marketplace and force-enable the plugin across the org (`strictKnownMarketplaces`, `pluginTrustMessage`, allowlists). Heavier; needs IT/admin buy-in. Not needed for the pilot.

## Where the plugin repo lives

**A dedicated `hotosm/hot-dev-kit` repo - NOT inside the OAM repo.** Reasons:
- It's **cross-project** (OAM first, any HOT project later) - it must not be OAM-specific.
- OAM is **multi-repo** (`oam-frontend`, `cn-oam`, `oam-api`, `oam-uploader`); a plugin living inside one of them can't cleanly serve the others. A standalone marketplace repo serves all of them.
- It's **versioned and released independently** and reviewed like code (the "must not drift" Layer-1 requirement).

Each OAM repo (Layer 2) then **consumes** it: commit a `.claude/settings.json` pointing at the `hotosm/hot-dev-kit` marketplace + enabling the plugin, alongside that repo's own `AGENTS.md` and PR template.

## Trust matters (because plugins ship hooks that run code)

A plugin can carry hooks = shell commands that execute automatically. So sharing it across a team is a **supply-chain trust** decision: teammates must trust the source. Path:
1. Build + prove in the maintainer's fork.
2. Propose `hotosm/hot-dev-kit`; the maintainers review it like any code.
3. Repos opt in via committed settings.
4. Optionally, managed-settings enforcement once trusted.
Keep AI review non-blocking and humans owning merge/deploy throughout - adoption is a trust build-up, not a switch.

## Reality check
- The plugin only helps **Claude Code** users. Given HOT's mixed tooling, treat it as an accelerator for those who opt in - never the sole carrier of the rules, and never mandatory to contribute.
