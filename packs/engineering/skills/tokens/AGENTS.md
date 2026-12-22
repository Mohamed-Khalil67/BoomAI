# Token skills

Fewer tokens per task, in any language. Only the skill files are vendored: no upstream hooks, proxy, CLI or telemetry.

| Skill | Use it for |
|---|---|
| [`caveman`](caveman/SKILL.md) | Terse replies, every technical fact kept. Off until you ask ("caveman mode", `/caveman`). (from JuliusBrussee/caveman, see `vendor.json`) |
| [`ultracave`](ultracave/SKILL.md) | Stronger caveman: fragments only. By name (`/ultracave`, `/caveman ultra`). (from JuliusBrussee/caveman) |
| [`megacave`](megacave/SKILL.md) | Caveman in Classical Chinese. By name (`/megacave`, `/caveman wenyan`). (from JuliusBrussee/caveman) |
| [`ponytail`](ponytail/SKILL.md) | Less code: the smallest change that fully solves the task. Applies to coding tasks. (from DietrichGebert/ponytail, see `vendor.json`) |

To add a skill here: create `<name>/SKILL.md` with `name` and `description` frontmatter and add a row above. The installer finds it on its own.
