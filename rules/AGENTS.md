# Less Is More — Calm Surface, Power On Demand

Keep every page, app, and codebase calm on first glance, fast to load, and rich only when called on.

## Core Design Rules

1. **Calm surface first.** Default every screen to a quiet, spacious layout — like a clean chat or command canvas:
   - A whisper-thin single-row header (brand, subtle live status, and at most 1–3 essential controls).
   - An open zero-state canvas with one clear focal prompt or primary action and a short set of starter chips.
   - An anchored bottom composer or single focused CTA when the app is interactive.
2. **Power on demand, never dumped upfront.** Do not clutter the initial viewport with permanent sidebars, mega-navs, multi-tab dashboards, walls of KPI cards, filter bars, notification bells, or always-open settings panels. Surface tables, charts, detail cards, forms, exports, and overlays *only when the user calls on them* — in the conversation/result stream, inside a clean modal or sheet (`<dialog>`), or in a dismissible fullscreen focus view.
3. **Subtract before you add.** Before adding a button, panel, route, or dependency, ask whether it can live inside an existing trigger, appear contextually on demand, or be cut entirely.
4. **Never over-build.** Build only what the user asked for and what makes the core flow genuinely great. Skip speculative admin panels, fake analytics widgets, decorative filler cards, and premature abstractions.
5. **Right-size the stack.** Stay on the simplest stack that cleanly satisfies the requirements. Prefer native platform primitives (`<dialog>`, CSS Grid, `fetch`, `Intl`, semantic HTML) over adding heavyweight frameworks or extra npm packages.
6. **Mobile-first calm.** On small viewports (`<= 640px`), hide non-essential desktop chrome, keep headers single-row and safe-area aware, enforce `16px` input font sizes (preventing iOS zoom), and eliminate all horizontal overflow.
7. **Crisp copy and contrast.** Use short, human labels, generous whitespace, and legible high-contrast Day/Night themes.

## When to Load Bundled Skills

- Designing or building a new page, web app, or mobile/PWA screen -> load `calm-surface-architecture`.
- Simplifying, redesigning, or decluttering an existing crowded UI -> load `de-bloat-audit`.
- Scoping a new build, choosing dependencies, or stopping feature creep -> load `right-size-stack`.
