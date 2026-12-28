<!-- ai-skills: managed file. Re-running the installer updates it; put project-specific rules in your own docs. -->
# Delivery conventions

Before editing, define success and estimate impact. Revisit both when reviewing the diff.

1. **Read for context.** Inspect the affected code, callers, tests and relevant project rules. Preserve existing edits. Write self-explanatory code with descriptive names, clear types and simple control flow. **Keep comments to a minimum.** Add a comment only when necessary to explain a decision or constraint the code cannot express clearly. Never restate obvious behavior or add boilerplate comments to every function, class or variable. Keep each rule in one place, preferably an automated check.
2. **Test the acceptance criteria.** Derive expected results independently of the implementation. Exercise user journeys end to end, integrations at real boundaries and isolated logic with focused unit tests. Check that assertions catch incorrect behavior. Reproduce defects before fixing them when practical.
3. **Estimate impact.** Identify affected users and consumers. Check isolated changes locally, test interactions across components and seek human review for critical changes to shared state, data or configuration. Increase coverage if the diff reaches further than expected.
4. **Hand off complex work in small steps.** Separate planning, test design, implementation and verification. Pass along the goal, scope, criteria, relevant files, results and open questions. Return concrete failures for correction and rerun affected checks.
5. **Check the design.** Trace the root cause and compare nearby solutions. Reuse established patterns. Review the diff for duplicate paths, unnecessary endpoints and abstractions without a current use.
6. **Verify beyond tests.** Match each criterion to observed evidence. Include relevant static checks, exploratory use, accessibility or performance measurements. Record the revision, commands, outcomes and gaps. A complete report alone proves neither correctness nor permission to release.
7. **Prevent repeats.** Turn missed defects into a regression test, lint rule or CI check within scope. Demonstrate that the safeguard catches the failure and passes after the fix. Update guidance where automation cannot capture the lesson.

## Before delivery

- Run the project's real typecheck, lint and test commands (from `package.json`) for what you changed. Do not claim a check passed unless you ran it.
- Try every UI change on screen against the real backend. A mocked or faked response, a type check or a build is not that proof. List what you did not try.
- Show only what the data source returns. Never derive a date, status or message it did not send and present it as fact; rename or remove the field and record what the backend must add.
- Before a commit or push, have the diff reviewed independently, fix what is confirmed and rebuild the exact files being committed. Leave untried work out of the commit and say so.
- Never commit or push unless explicitly asked.
- Ask before adding a dependency, connecting an MCP server, installing third-party skills, or doing a large refactor.
- Summarise what changed, what you ran, and any follow-up work.
