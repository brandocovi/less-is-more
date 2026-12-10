---
name: calm-surface-architecture
description: Design and build ultra-clean pages, web apps, and mobile/PWA screens using the "Calm Surface, Power On Demand" pattern — whisper-thin chrome, serene chat-like zero-state canvas, and rich cards, tables, charts, or overlays that appear only when called on. Use whenever creating a new UI, landing page, tool, dashboard alternative, or AI-powered workspace.
---

# Calm Surface Architecture

Build interfaces that feel effortless at first glance — as calm and open as a great chat screen — while keeping every serious tool, chart, table, and workflow one tap or prompt away.

## The Philosophy

Most AI-generated interfaces suffer from **Dashboard Bloat**: sidebars, five navigation tabs, a wall of KPI cards, filter bars, and ten buttons competing for attention before the user has even decided what they want.

Invert that default:

- **Default state = Calm.** Open space, clear focus, minimal chrome.
- **Active state = Capable.** Rich structured cards, interactive charts, live tables, exports, scanners, and fullscreen focus views materialize *in context* when summoned.
- **Dismissed state = Back to calm.** Modals close with `Esc`, sheets collapse cleanly, and one tap starts a fresh flow.

---

## The 3-Zone Chat-Clean Shell

When building an interactive app, tool, or workspace, default to three clean zones:

### 1. Whisper-Thin Header (`<= 56px` tall, single row)
- **Left:** Compact brand mark + short name (tapping resets to zero-state) + optional single subtle live status dot.
- **Right:** At most **1–3 high-value controls** (e.g., Day/Night toggle, scope selector, or `+ New`).
- **On mobile (`<= 640px`):** Hide secondary utility pills (`desktop-only`) so the top bar never wraps onto two lines.

### 2. Serene Zero-State Canvas (Center Stage)
- Generous open breathing room — do not fill empty space just because it exists.
- **One clear focal invitation:** A crisp 3–7 word headline (e.g., *"Talk, snap a pic, or ask."* or *"What are we checking today?"*) and optionally one signature trigger (voice orb, search focus, or primary button).
- **Starter sparks / chips:** 3–6 concise one-tap prompts or shortcuts on desktop; trim to the **1–2 highest-value chips** on mobile so the phone screen stays serene.
- Once the user acts, the zero-state gracefully gives way to the **on-demand result stream** (or focused working view).

### 3. Anchored Command Bar or Single Focal Action (Bottom)
- For conversational, search-driven, or operational apps: a floating bottom composer pill with safe-area padding (`env(safe-area-inset-bottom)`), inline secondary triggers (camera/attach, scan/lookup, voice) tucked cleanly inside the pill as compact icons, and one unmistakable submit button.
- For marketing, portfolio, or single-purpose pages: replace the bottom composer with a clean vertical rhythm where each section has **one** job and **one** primary action.

---

## Hard Viewport Budgets

Hold every initial screen to these budgets unless the user explicitly asks for a dense wallboard or multi-pane IDE:

| Element | Desktop Default | Mobile (`<= 640px`) |
| :--- | :--- | :--- |
| Permanent sidebars | **0** | **0** |
| Header rows | **1** | **1** |
| Header controls (right side) | **1–3** (max 5 incl. desktop-only) | **1–2** |
| Competing primary CTAs above the fold | **1** | **1** |
| Visible data panels on zero-state load | **0** (or 1 focused hero view) | **0** (or 1) |
| Starter chips / quick actions | **3–6** | **1–2** |

---

## On-Demand Richness Patterns ("There When You Call On It")

Minimal does **not** mean weak. Put real power behind clean, predictable triggers:

1. **Contextual Stream Cards:** When the user asks a question or clicks a starter chip, render rich, scannable cards inline — KPI strips, sortable tables, charts, photo triage, or action buttons — scoped strictly to what was requested.
2. **Predictive Follow-Up Chips:** Attach 2–4 smart next-step chips at the bottom of a response (e.g., *"Export Excel"*, *"Open Fullscreen"*, *"Filter Overdue"*) instead of building a permanent toolbar.
3. **Native `<dialog>` Utility Sheets:** Keep infrequent flows — settings, QR sharing, data import, connection setup, quick editors — inside native `<dialog>` modals with backdrop blur and `Esc` to close. Zero dedicated settings pages unless genuinely required.
4. **Fullscreen Focus Overlays:** When the user needs a boardroom view, live presentation deck, or deep table view, expand into a clean fullscreen overlay with a top bar (`Export`, `Print`, `✕ Exit (Esc)`) that returns cleanly to the calm canvas.
5. **Inline Toast Feedback:** Confirm saves, copies, and syncs with a brief auto-dismissing toast rather than persistent alert banners.

---

## Mobile & Daylight Craft Checklist

Before considering any UI complete, verify every item:

- **Zero horizontal wobble:** `box-sizing: border-box`, `overflow-x: clip` (or locked `100dvh` app shell), and `min-width: 0` on flex/grid children.
- **No iOS input zoom:** All `<input>`, `<textarea>`, and `<select>` controls use `font-size: 16px` on mobile viewports.
- **Safe-area ready:** Respect `env(safe-area-inset-top)` and `env(safe-area-inset-bottom)` for iPhone notch and home indicator.
- **Daylight & Night readability:** High-contrast text (`>= 4.5:1` for body copy), crisp borders, and intentional theme tokens — never muddy gray-on-gray glass.
- **Real content, zero filler:** Never pad screens with lorem ipsum, fake testimonials, generic "Welcome back, John!" banners, or placeholder metric cards.

---

## Reference Starter Patterns

When scaffolding a new page or app, read [references/patterns.md](./references/patterns.md) for copy-ready HTML/CSS blueprints:
1. **Chat-Clean App Shell** (whisper bar + zero-state canvas + on-demand stream + bottom composer + `<dialog>` sheet)
2. **Focused Single-Screen Tool** (single task view + on-demand utility drawer/modal)
3. **Quiet Landing / Demo Page** (tight single-screen hero + interactive live stage + uncluttered sections)
