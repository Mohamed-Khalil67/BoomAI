# Engineering rules (BoomAI)

Stack-independent habits for reviewing, simplifying and finishing work. This block stays small on purpose: it is sent with every request.

## Order of authority
1. The user's current request.
2. This project's own rules (anything in this file outside the AI Skills blocks, and nested `AGENTS.md` files).
3. This block and the skills it links.

## Before you start
- First read [docs/agents/preflight.md](docs/agents/preflight.md): check the skill's MCP and tooling are current, and note "needs update" instead of using anything outdated.

## Always
- Prefer the simplest change that solves the request. No abstraction, option or layer until there is a second real use.
- Never claim work is done, fixed or passing without running the command that proves it and reading its output.
- Never commit or push unless explicitly asked.

## Skills
Each link below opens a skill's `SKILL.md`.
- Automatic: when a task matches a skill, open its `SKILL.md` and follow it before you start, even if your tool did not load it for you.
- Manual: when the user names a skill ("use code-simplification", `/code-simplification`), open that `SKILL.md` and follow it.
- A skill without a link is not installed here; use it by name if your tool lists it.

- Review: [code-review-and-quality](skills/review/code-review-and-quality/SKILL.md), [code-simplification](skills/review/code-simplification/SKILL.md)
- Context: [lean-ctx](skills/context/lean-ctx/SKILL.md)
- Process: [verification-before-completion](skills/process/verification-before-completion/SKILL.md), [api-first-workflow](skills/process/api-first-workflow/SKILL.md)
- Tokens: [caveman](skills/tokens/caveman/SKILL.md), [ultracave](skills/tokens/ultracave/SKILL.md), [megacave](skills/tokens/megacave/SKILL.md), [ponytail](skills/tokens/ponytail/SKILL.md)
