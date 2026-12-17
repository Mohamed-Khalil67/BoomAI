# Process skills

How to work and finish a task honestly, in any language.

| Skill | Use it for |
|---|---|
| [`verification-before-completion`](verification-before-completion/SKILL.md) | Requires running the proving command and reading its output before any claim that work is done, fixed or passing. (from obra/superpowers, see `vendor.json`) |
| [`api-first-workflow`](api-first-workflow/SKILL.md) | Building a screen that depends on a backend: call the real API from every actor first (two sessions when one side requests and another answers), log backend bugs as `B-nn`, build the UI from real responses, verify in a browser, then write the workflow tree. |

To add a skill here: create `<name>/SKILL.md` with `name` and `description` frontmatter and add a row above. The installer finds it on its own.
