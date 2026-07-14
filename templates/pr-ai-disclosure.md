# AI-disclosure PR block

Drop this block into a repo's `.github/pull_request_template.md` (or paste it into a
PR description) for repos whose template does not yet carry it. Tool-neutral: it
applies whether the author used Claude Code, Codex, Gemini, Copilot, or no AI at all.

```markdown
### AI assistance disclosure
- Tools used: <Claude Code / Codex / Gemini / Copilot / none>
- What was AI-generated: <files, functions, or "none">
- What I reviewed and verified: <what you personally checked and how>
- Risk tier: <low / high>
  - If HIGH (forbidden-zone): request a human reviewer - <@architecture-reviewer>
    or <@infra-reviewer> per this repo's AGENTS.md. See hot-dev-kit/docs/risk-tiers.md.
```

## Why this exists
HOT's Golden Rule: "you are the author, you are accountable." Disclosure makes AI
assistance visible so review and accountability stay with a human. It is a
burden-reduction and transparency tool, not a gate that replaces human judgment.
