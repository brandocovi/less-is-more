---
name: de-bloat-audit
description: Audit, simplify, and rescue an existing page, dashboard, or app that feels crowded, noisy, over-built, or messy on mobile — turning it into a calm surface with power on demand without losing real features. Use when the user says an app feels too busy, cluttered, bloated, or needs a "less is more" cleanup pass.
---

# De-Bloat Audit

Strip visual noise and structural clutter out of an existing UI while preserving 100% of its useful capabilities behind clean, on-demand triggers.

## Step 1: Run the Clutter Inventory

Inspect the active page or component tree and count what hits the user on initial load:

1. **Chrome load:** How many nav bars, sidebars, toolbars, breadcrumbs, and banners are permanently visible?
2. **Competing actions:** How many buttons, filters, dropdowns, and CTAs fight for attention above the fold?
3. **Unrequested panels:** How many KPI tiles, charts, feeds, or settings panels render before the user asks for them?
4. **Mobile stress:** Does the header wrap onto two rows at `390px`? Is there horizontal overflow? Are inputs `< 16px`?
5. **Dead weight:** Are there unused components, speculative tabs, placeholder cards, or heavy libraries doing simple native jobs?

## Step 2: Execute the 4-Move Simplification Pass

Apply these four moves in order — **subtract before redesigning**:

### Move 1 — Move Power On Demand
Keep the capability, hide the permanent chrome:
- Move filters, advanced options, settings, QR codes, and editors into a native `<dialog>` sheet or contextual drawer triggered by a single clean button or command.
- Convert permanent multi-panel dashboards into a clean focal view (or chat/command canvas) where tables, charts, and drill-downs appear when summoned.
- Move big presentations or wide data tables into a dismissible fullscreen overlay (`Esc` to exit).

### Move 2 — Collapse and Unify
- Merge stacked headers, sub-headers, and status banners into one whisper-thin top bar (`<= 56px`).
- Combine redundant cards showing overlapping metrics into one scannable summary.
- Keep **one** primary visual CTA per view; demote secondary actions to quiet ghost/pill buttons or contextual chips.

### Move 3 — Calm the Mobile Viewport
- Add a clean `desktop-only` hide rule for secondary utility pills and extra starter chips below `640px`.
- Keep the phone screen focused on the core action (prompt, tap, scan, or primary status) with generous spacing and thumb-friendly targets (`>= 40px`).
- Enforce `box-sizing: border-box`, `min-width: 0`, `overflow-x: clip`, `16px` inputs, and safe-area insets.

### Move 4 — Cut Dead Weight
- Delete unused components, unreachable routes, decorative filler sections, and commented-out blocks.
- Replace bloated UI dependencies with native HTML/CSS where straightforward (e.g., native `<dialog>`, `<details>`, CSS Grid).
- Tighten copy: cut marketing fluff, redundant subtitles, and multi-sentence helper blurbs down to clear 3–8 word labels.

## Step 3: Capability Preservation Check

Before finishing, verify:
- Every real user workflow that worked before still works cleanly — now reachable via a clear chip, command, trigger button, or modal.
- The initial load is dramatically calmer, faster to scan, and clean on both desktop and mobile (`390px`).
- Day and Night contrast remains crisp.

## Step 4: Report Clearly

Present a brief, scannable summary:
- **Cut:** What clutter, dead code, or redundant chrome was removed.
- **Moved On-Demand:** Which rich tools/panels now appear only when called on (and how to trigger each).
- **Verified:** Confirmation that desktop + mobile layouts and all core workflows remain intact.
