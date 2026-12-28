# Angular skills

Angular building blocks: the official Angular team skill plus components, signals, async state, RxJS and template patterns.

| Skill | Use it for |
|---|---|
| [`angular-developer`](angular-developer/SKILL.md) | Generates Angular code and provides architectural guidance. (from the Angular team, see `vendor.json`) |
| [`angular-component-standards`](angular-component-standards/SKILL.md) | Mandatory component standards: one folder per component with .ts/.html/.scss, templateUrl and styleUrl (no inline template or styles), feature-based layout, Angular 19+ rules, accessibility and the ng build check. Loads on any Angular component work. |
| [`angular-feature-architecture`](angular-feature-architecture/SKILL.md) | Folder architecture for a large feature area: core, features, layouts, shared; pages, components and kind folders; data flow page to store to api; where each new file goes. Worked example: the StudentGator subagents portal. |
| [`angular-patterns`](angular-patterns/SKILL.md) | Angular patterns and gotchas - async state as a discriminated union (AsyncState instead of loading/error boolean flags), @let type narrowing in templates, declarative RxJS streams for search and streaming, signals with ngModel and form inputs, and fixing ng serve port collisions or orphaned Node processes on Windows. Also RxJS, zoneless, SSR and testing rules. |
| [`ui-states`](ui-states/SKILL.md) | How every screen, button and form behaves in each state (loading, empty, sending and disabled, error, refused, waiting) and how to review a design for missing states. |

To add a skill here: create `<name>/SKILL.md` with `name` and `description` frontmatter and add a row above. The installer finds it on its own.
