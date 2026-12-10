# Angular skills

Angular building blocks: the official Angular team skills plus components, signals, async state, RxJS and template patterns.

| Skill | Use it for |
|---|---|
| [`angular-developer`](angular-developer/SKILL.md) | Generates Angular code and provides architectural guidance. (from the Angular team, see `vendor.json`) |
| [`angular-new-app`](angular-new-app/SKILL.md) | Creates a new Angular app using the Angular CLI. (from the Angular team, see `vendor.json`) |
| [`angular-component-standards`](angular-component-standards/SKILL.md) | Mandatory component standards: one folder per component with .ts/.html/.scss, templateUrl and styleUrl (no inline template or styles), feature-based layout, Angular 19+ rules, accessibility and the ng build check. Loads on any Angular component work. |
| [`angular-feature-architecture`](angular-feature-architecture/SKILL.md) | Folder architecture for a large feature area: core, features, layouts, shared; pages, components and kind folders; data flow page to store to api; where each new file goes. Worked example: the StudentGator subagents portal. |
| [`angular-patterns`](angular-patterns/SKILL.md) | Angular patterns and gotchas - async state as a discriminated union (AsyncState instead of loading/error boolean flags), @let type narrowing in templates, declarative RxJS streams for search and streaming, signals with ngModel and form inputs, and fixing ng serve port collisions or orphaned Node processes on Windows. |
| [`ui-states`](ui-states/SKILL.md) | How every screen, button and form behaves in each state (loading, empty, sending and disabled, error, refused, waiting) and how to review a design for missing states. |

To add a skill here: create `<name>/SKILL.md` with `name` and `description` frontmatter and add a row above. The installer finds it on its own.
| [`angular-signals`](angular-signals/SKILL.md) | Modern Angular reactivity with signals. Use when writing component state, computed/derived values, effects, linkedSignal, input()/model()/output(), signal queries, resource/rxResource/httpResource, or converting between RxJS and signals (toSignal/toObservable). |
| [`angular-zoneless-control-flow`](angular-zoneless-control-flow/SKILL.md) | Zoneless change detection and built-in template control flow in Angular. Use when migrating off ZoneJS, writing @if/@for/@switch/@defer templates, or debugging views that do not update. |
| [`angular-rxjs`](angular-rxjs/SKILL.md) | RxJS in Angular. Use when composing observables, choosing flattening operators, handling HTTP streams, subscriptions and cleanup, error handling, or interop with signals. |
| [`angular-ssr-hydration`](angular-ssr-hydration/SKILL.md) | Angular SSR, prerendering, hydration, incremental hydration and server routes. Use when enabling SSR, fixing hydration mismatches, using browser-only APIs, or setting SEO metadata. |
| [`angular-testing`](angular-testing/SKILL.md) | Testing Angular apps (TestBed, Vitest/Jasmine, HttpTestingController, router, component harnesses, Playwright E2E). Use when writing or fixing tests. |
| [`angular-animations`](angular-animations/SKILL.md) | Animating Angular apps. Use for enter/leave animations, route transitions, list animations, or migrating from the deprecated @angular/animations package. |
