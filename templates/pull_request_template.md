<!-- Full PR template example. Copy to a repo's .github/pull_request_template.md and
     adapt the non-AI sections to that repo's existing conventions. The AI-disclosure
     block is the part hot-dev-kit adds; keep it intact. -->

## What and why
<short description of the change and the motivation / linked issue>

## How to test
<steps a reviewer runs to verify this>

## Checklist
- [ ] PR is small and focused (refactors separated from features)
- [ ] Tests added or updated
- [ ] Docs / CHANGELOG updated if needed

### AI assistance disclosure
- Tools used: <Claude Code / Codex / Gemini / Copilot / none>
- What was AI-generated: <files, functions, or "none">
- What I reviewed and verified: <what you personally checked and how>
- Risk tier: <low / high>
  - If HIGH (forbidden-zone: auth, upload/ingestion, geo domain logic, infra,
    deps, DB/migrations, sensitive data, or >~400 lines net): request a human
    reviewer - <@architecture-reviewer> or <@infra-reviewer> per this repo's AGENTS.md.
