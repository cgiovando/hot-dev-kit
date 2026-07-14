# How a repo adopts the kit

Two layers of adoption. The **rules layer** is tool-neutral and binds everyone; do
this first and it stands on its own. The **automation layer** (the Claude Code
plugin) is an optional accelerator for Claude Code users, added later once proven.

## Layer A - rules (tool-neutral, do this first)
Fully useful even with no plugin and no AI. This is the Step 1 foundation.

1. **`AGENTS.md`** - copy `templates/AGENTS.oam.md` to the repo root, fill the
   `<...>` slots with that repo's real stack, commands, and forbidden zones. Keep it
   under ~200 lines.
2. **PR template** - copy `templates/pull_request_template.md` to
   `.github/pull_request_template.md`, or if the repo already has one, splice in the
   AI-disclosure block from `templates/pr-ai-disclosure.md`.
3. **CONTRIBUTING** - add the section from `templates/CONTRIBUTING-ai-section.md` to
   the repo's `CONTRIBUTING.md` (the `Assisted-by:` trailer + disclosure convention).
4. **Risk tiers** - point contributors at `docs/risk-tiers.md` (link it from AGENTS.md).

Optionally set up a local git commit-message template so the trailer is easy to add:

```
# .gitmessage  (git config commit.template .gitmessage)

# Subject: imperative, <=50 chars

# Body: what and why

# Assisted-by: <tool>   # keep if AI helped; delete otherwise
```

## Layer B - plugin (Claude Code users, later)
Once the reviewer/audit capabilities are proven, a repo can opt in to the
automation. The kit repo is its own marketplace (`.claude-plugin/marketplace.json`
at the kit root lists the `hot-dev` plugin at `./plugin`).

1. The consuming repo commits a `.claude/settings.json` declaring the marketplace
   and enabling the plugin, so anyone opening the repo in Claude Code is set up
   automatically (keys verified against Claude Code docs, July 2026):

   ```json
   {
     "extraKnownMarketplaces": {
       "hot-dev-kit": {
         "source": { "source": "github", "repo": "cgiovando/hot-dev-kit" }
       }
     },
     "enabledPlugins": {
       "hot-dev@hot-dev-kit": true
     }
   }
   ```

   (Swap the repo for `hotosm/hot-dev-kit` if/when it moves upstream.)
2. The plugin adds `/hot-dev:review` and `/hot-dev:audit` (verify and pr-scribe
   to follow), plus the `reviewer` and `security-reviewer` subagents.
3. Copy `templates/REVIEW.md` to the repo root and tune it: the reviewer agents
   read it as this repo's criteria.
4. Copy `templates/pr-review` to the repo root as `.pr-review` if the repo is
   not under the `hotosm` GitHub org, so `orchestra pr-review` resolves the
   `hot-ai` policy pack.

### Local testing before the kit is on GitHub
From any repo (or this one, to dogfood):
```
/plugin marketplace add /path/to/hot-dev-kit
/plugin install hot-dev@hot-dev-kit
```
Use `/reload-plugins` after editing plugin files, and
`claude plugin validate ./plugin --strict` to check the manifest.

The plugin only benefits Claude Code users. Contributors on other tools or reviewing
by hand still get the full rules from Layer A. Never make the plugin required to
contribute.

## Order of rollout (pilot)
1. Layer A into one active OAM repo (`oam-frontend` or `cn-oam`), via a normal PR,
   with the maintainer's go-ahead. Nothing goes to `hotosm/*` upstream without it.
2. Prove the reviewer on one real PR (Step 2).
3. Add the audit layer (Step 3), then verify / pr-scribe (Step 4).
4. Layer B (plugin opt-in) once the capabilities are trusted.
