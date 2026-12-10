# Calm Surface Starter Patterns

Copy-ready structural skeletons in plain semantic HTML + CSS. Translate the exact same layout zones and class responsibilities to React, Tailwind, Vue, Svelte, or SwiftUI when a project uses a framework.

---

## Pattern 1: Chat-Clean App Shell (Whisper Bar + Canvas + Composer + On-Demand Modal)

Best for: AI workspaces, operational assistants, lookup tools, dispatch/fleet/CRM companions, and personal command centers.

```html
<!doctype html>
<html lang="en" data-theme="light">
<head>
  <meta charset="utf-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover" />
  <title>Calm App</title>
  <style>
    :root {
      --bg: #f6f8fb;
      --surface: rgba(255, 255, 255, 0.88);
      --card: #ffffff;
      --border: rgba(15, 23, 42, 0.10);
      --text: #0f172a;
      --muted: #64748b;
      --accent: #0284c7;
      --ok: #16a34a;
    }
    [data-theme="dark"] {
      --bg: #090c12;
      --surface: rgba(15, 20, 30, 0.86);
      --card: #111827;
      --border: rgba(255, 255, 255, 0.10);
      --text: #f8fafc;
      --muted: #94a3b8;
      --accent: #38bdf8;
      --ok: #34d399;
    }

    *, *::before, *::after { box-sizing: border-box; min-width: 0; }
    html, body {
      margin: 0; height: 100%; height: 100dvh; overflow: hidden;
      background: var(--bg); color: var(--text);
      font: 15px/1.5 system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
    }
    body { display: flex; flex-direction: column; }

    /* Zone 1: Whisper-Thin Header */
    .whisper-bar {
      flex-shrink: 0; display: flex; align-items: center; justify-content: space-between; gap: 10px;
      padding: calc(10px + env(safe-area-inset-top)) 16px 10px;
      background: var(--surface); backdrop-filter: blur(18px);
      border-bottom: 1px solid var(--border);
    }
    .brand { display: flex; align-items: center; gap: 8px; font-weight: 700; cursor: pointer; }
    .dot { width: 8px; height: 8px; border-radius: 50%; background: var(--ok); }
    .bar-actions { display: flex; align-items: center; gap: 8px; }
    .pill-btn {
      font: inherit; font-size: 13px; font-weight: 600; cursor: pointer;
      padding: 6px 12px; border-radius: 999px; border: 1px solid var(--border);
      background: var(--card); color: var(--text);
    }

    /* Zone 2: Open Canvas + On-Demand Stream */
    .stage {
      flex: 1; overflow-y: auto; padding: 24px 16px 120px;
      display: flex; flex-direction: column; align-items: center;
    }
    .zero-state {
      margin: auto; max-width: 560px; width: 100%; text-align: center;
      display: flex; flex-direction: column; align-items: center; gap: 18px;
    }
    .zero-state h1 { margin: 0; font-size: clamp(1.5rem, 4vw, 2.1rem); letter-spacing: -0.02em; }
    .chips { display: flex; flex-wrap: wrap; justify-content: center; gap: 8px; }
    .chip {
      font: inherit; font-size: 13.5px; cursor: pointer;
      padding: 8px 14px; border-radius: 999px;
      background: var(--card); color: var(--text); border: 1px solid var(--border);
    }
    .stream { width: 100%; max-width: 760px; display: flex; flex-direction: column; gap: 14px; }
    .stream:empty { display: none; }

    /* Zone 3: Anchored Bottom Composer */
    .composer-shell {
      position: fixed; left: 0; right: 0; bottom: 0; z-index: 20;
      padding: 10px 14px calc(14px + env(safe-area-inset-bottom));
      background: linear-gradient(to top, var(--bg) 72%, transparent);
    }
    .composer {
      max-width: 720px; margin: 0 auto; display: flex; align-items: center; gap: 8px;
      padding: 6px 8px 6px 14px; border-radius: 999px;
      background: var(--card); border: 1px solid var(--border);
      box-shadow: 0 10px 30px rgba(15, 23, 42, 0.08);
    }
    .composer input {
      flex: 1; border: 0; outline: 0; background: transparent; color: var(--text);
      font-size: 16px; /* Prevents iOS Safari auto-zoom */
    }
    .send-btn {
      width: 36px; height: 36px; border-radius: 50%; border: 0; cursor: pointer;
      background: var(--accent); color: #ffffff; font-weight: 700;
    }

    /* On-Demand Utility Sheet */
    dialog {
      width: min(440px, calc(100% - 24px)); padding: 20px; border-radius: 16px;
      border: 1px solid var(--border); background: var(--card); color: var(--text);
    }
    dialog::backdrop { background: rgba(15, 23, 42, 0.55); backdrop-filter: blur(4px); }

    @media (max-width: 640px) {
      .desktop-only { display: none !important; }
    }
  </style>
</head>
<body>
  <header class="whisper-bar">
    <div class="brand" id="resetBtn">
      <span class="dot" aria-hidden="true"></span>
      <span>App Name</span>
    </div>
    <div class="bar-actions">
      <button type="button" class="pill-btn desktop-only" id="openToolsBtn">Tools</button>
      <button type="button" class="pill-btn" id="themeBtn">Theme</button>
    </div>
  </header>

  <main class="stage">
    <section class="zero-state" id="zeroState">
      <h1>What do you need right now?</h1>
      <div class="chips">
        <button type="button" class="chip" data-prompt="Today's summary">Today's summary</button>
        <button type="button" class="chip desktop-only" data-prompt="Flag issues">Flag issues</button>
        <button type="button" class="chip desktop-only" data-prompt="Export report">Export report</button>
      </div>
    </section>
    <section class="stream" id="stream" aria-live="polite"></section>
  </main>

  <footer class="composer-shell">
    <form class="composer" id="composerForm">
      <input id="promptInput" type="text" placeholder="Ask or summon a view..." autocomplete="off" />
      <button type="submit" class="send-btn" aria-label="Send">↑</button>
    </form>
  </footer>

  <!-- On-Demand Tools Modal: zero screen clutter until opened -->
  <dialog id="toolsDialog">
    <h2 style="margin:0 0 8px">Tools &amp; Preferences</h2>
    <p style="margin:0 0 16px;color:var(--muted)">Only here when you ask for it.</p>
    <form method="dialog" style="display:flex;justify-content:flex-end">
      <button class="pill-btn">Close</button>
    </form>
  </dialog>
</body>
</html>
```

---

## Pattern 2: On-Demand Contextual Card (Inside the Stream)

Instead of rendering 12 KPI cards on page load, emit a single structured response card when summoned — with inline follow-up actions:

- **Header:** Clear title + single status pill (e.g., `LIVE`, `3 DUE`, `OK`).
- **Body:** The exact 2–4 numbers, concise table, or compact chart the user asked for.
- **Footer Actions:** 1–3 contextual next-step buttons (e.g., `Expand Fullscreen`, `Download CSV`, `Drill Down`) that summon deeper layers only if clicked.

---

## Pattern 3: Quiet Single-Page Landing or Demo

When building a portfolio, product page, or interactive showcase rather than a chat app:

- **Header:** Logo + 3–4 links max (collapse non-CTA links on mobile, keep 1 primary button).
- **Hero:** Fits cleanly in one viewport — eyebrow, crisp headline, 1–2 line lead, 1 primary CTA + 1 quiet secondary action.
- **Interactive Stage:** Let users test the real product right in place using a single clean tabbed stage instead of scattering five separate widgets down the page.
- **Zero fluff:** Cut fake logo strips, bloated feature matrices, redundant FAQ accordions, and multi-column footer link farms.
