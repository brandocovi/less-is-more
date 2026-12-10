<p align="center">
  <img src="assets/logo.svg" width="96" height="96" alt="Less Is More logo" />
</p>

<h1 align="center">Less Is More</h1>

<p align="center">
  <strong>Calm Surface, Power On Demand.</strong><br />
  An AI agent plugin that keeps pages, apps, and stacks super clean — never over-built — while every tool you need appears the moment you call on it.
</p>

---

## Why This Exists

Left on autopilot, AI builders love to over-build: permanent sidebars, 5 navigation tabs, 12 KPI cards, filter bars, settings drawers, and heavyweight frameworks before you even ask a question.

**Less Is More** flips the default:

- **Open calm:** A whisper-thin header, generous breathing room, one clear focal prompt or action, and a clean mobile layout.
- **Summon power:** Rich cards, charts, live tables, `<dialog>` utility sheets, exports, and fullscreen focus views materialize *in context* when called on — and dismiss cleanly back to calm.
- **Right-size the stack:** Start at the simplest architecture that genuinely works instead of piling on premature packages and abstractions.

---

## What's Inside

The plugin practices what it preaches — lean, sharp, and low-overhead:

| Component | Type | Purpose |
| :--- | :--- | :--- |
| `rules/AGENTS.md` | Always-on guardrail | Short, low-token rules preventing UI bloat and over-engineering by default. |
| `calm-surface-architecture` | Skill + Patterns | The 3-Zone Chat-Clean Shell, viewport budgets, on-demand richness patterns, and copy-ready HTML/CSS blueprints. |
| `de-bloat-audit` | Skill | 4-move audit and refactor protocol to declutter crowded pages/dashboards without losing real features. |
| `right-size-stack` | Skill | Scope lock, complexity ladder, and native-first dependency rules before writing code. |
| `subtraction-reviewer` | Subagent | Dedicated reviewer that scores visual calm and lists exact cuts and on-demand moves. |

---

## Install Anywhere

One repository, ready for every major AI coding ecosystem:

### Google Antigravity
```bash
# Install from a local clone or GitHub URL
agy plugin install https://github.com/BrandoCovi/less-is-more

# Or validate locally before publishing
agy plugin validate --strict .
```
*(Or copy this folder into `~/.gemini/config/plugins/less-is-more`.)*

### Claude Code (Plugin Marketplace)
```text
/plugin marketplace add BrandoCovi/less-is-more
/plugin install less-is-more@less-is-more-marketplace
```

### Codex, Cursor, Windsurf & Agent Skills (`skills.sh`)
```bash
npx skills add BrandoCovi/less-is-more
```

### Gemini CLI Extension
```bash
gemini extensions install https://github.com/BrandoCovi/less-is-more
```

---

## Try These Prompts

- *"Design a calm, chat-clean app shell where rich tools appear only on demand."*
- *"Audit this page for UI clutter and simplify it without losing any features."*
- *"Right-size the stack and scope for this new web app before we write code."*

---

## Interactive Before / After Demo

Open [`demo/index.html`](./demo/index.html) directly in any browser (zero dependencies, zero build step) to toggle between a **Calm Surface** interface and a **Typical Over-Built AI Dashboard**.

---

## Publishing Guide

See [`PUBLISHING.md`](./PUBLISHING.md) for the quick checklist to publish on GitHub, Antigravity Marketplace, Claude Code Marketplace, `skills.sh`, and Gemini CLI.

## License

[MIT](./LICENSE) © 2026 BrandoCovi
