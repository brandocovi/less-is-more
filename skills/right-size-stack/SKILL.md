---
name: right-size-stack
description: Prevent over-building and over-engineering before writing code — lock scope to the real job, pick the lightest stack on the complexity ladder, prefer native browser/platform APIs, and keep diffs surgical. Use when starting a new project, choosing frameworks/dependencies, planning an MVP, or pushing back on feature creep.
---

# Right-Size Stack

Stop apps from getting over-built before the first line of code is written. Match architectural weight strictly to real user requirements.

## 1. Lock Scope First (The 1-Page Rule)

Before scaffolding files or installing packages, write down three brief lines:
1. **The One Job:** What single outcome must feel effortless when the user opens this app?
2. **Core On-Demand Flows (max 3–5):** What rich actions does the user call on *after* opening?
3. **Explicitly Not Building in v1:** Name the tempting bloat you are skipping (e.g., user roles/RBAC, multi-tab admin portal, custom design system package, analytics dashboard, microservices).

## 2. Climb the Complexity Ladder Only When Forced

Start at the lowest rung that delivers the full user experience cleanly:

| Rung | Architecture | Use When |
| :--- | :--- | :--- |
| **0 — Zero-Build Web** | Plain `index.html` + `styles.css` + `app.js` | Landing pages, interactive demos, lightweight tools, chat-clean single-page apps. Instant load, zero build step, deploys anywhere. |
| **1 — Single Edge App** | One serverless/edge worker (e.g., Cloudflare Worker + D1/KV) serving API + clean UI | Live personal/team tools, authenticated dashboards, lightweight CRUD, scheduled monitors. |
| **2 — Lightweight SPA** | Vite + React/Svelte/Vue (minimal packages) | Rich client state, multi-screen audio/canvas/media apps, PWA + native mobile pairing. |
| **3 — Multi-Service System** | Separate API, workers, queues, auth, native clients | Only when concrete scale, offline native hardware, or binary runtime requirements demand it. |

Never start at Rung 2 or 3 for a Rung 0 or 1 problem.

## 3. Native-First Dependency Rule

Before running `npm install <package>`, check if the platform already ships it:

- Modals & sheets -> native `<dialog>` + `::backdrop`
- Expandable sections -> native `<details>` / `<summary>`
- Layout & responsiveness -> CSS Grid, Flexbox, `clamp()`, Container Queries
- Dates, currencies & numbers -> `Intl.DateTimeFormat`, `Intl.NumberFormat`
- Networking -> native `fetch` + `AbortController`
- IDs & hashing -> `crypto.randomUUID()`, `crypto.subtle`
- Simple forms -> native HTML validation + `FormData`

Add a dependency only when it saves substantial complexity or solves a genuinely hard domain problem (e.g., DSP, rich charts, cryptographic auth, spreadsheet export).

## 4. Keep Structure Flat and Deletable

- Prefer 3 clear files over 25 tiny wrapper files.
- Do not create `utils/`, `helpers/`, `hooks/`, `services/`, and `types/` directories until there are actual modules that earn them.
- Avoid premature plugin architectures, abstract factories, and configuration layers for a single implementation.
- Keep edits surgical: solve the user's request cleanly without refactoring unrelated code.
