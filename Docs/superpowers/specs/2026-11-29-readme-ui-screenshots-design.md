# README UI Screenshots — Design

**Date:** 2026-11-29
**Size:** Small change

## Intent & Why
Give first-time GitHub visitors a short, clear, concise, and professional visual explanation of what Citadel is and does by showcasing its embedded Web UI in `README.md`.

## Goals, Non-Goals & Anti-Goals
- **Goals:**
  - Visually explain all four embedded Web UI views (**Sources**, **Knowledge Browser**, **Changes & Health**, **SQL Explorer**) in roughly one screen height.
  - Show realistic, populated data in every view (no empty panes, no toy "hello world" text, no private user data).
  - Match each reader's GitHub theme automatically via light and dark screenshot variants.
  - Keep screenshot capture reproducible via a small script so assets can be refreshed when the UI changes.
- **Non-goals:**
  - Changing the embedded Web UI (`src/ui/**`) or Rust binary (docs-only change; no version bump required).
  - Documenting every modal, edge state, or mobile viewport in `README.md`.
- **Anti-goals:**
  - Bloating the top of `README.md` so `Install` and `Quick Start` get buried.
  - Capturing cold-loaded views where the Knowledge Browser detail pane, Unified Diff Viewer, or SQL Explorer results table look empty.
  - Committing oversized, uncompressed PNGs.

## Constraints
- **Asset path:** `Docs/assets/screenshots/` (consistent with `Docs/assets/logo/`).
- **GitHub rendering:** Standard GitHub-flavored Markdown + `<picture>` with `prefers-color-scheme: dark` (no external image hosts or CDNs).
- **Viewport & crispness:** Capture at `1200×750` at 2× device scale factor so UI labels remain crisp in a 2×2 grid (~430px inline on GitHub) and sharp when clicked to full size.
- **Verification:** Inspect every captured PNG visually before finalizing (per `REVIEW.md`).

## Approaches Considered
1. **2×2 Feature Grid *(Picked)*** — Four views in a compact 2×2 table right after `## Key Features`, each with a bold title and 1-line caption.
   - *Trade-off:* All four capabilities are visible in one scroll and `Install` stays near the top; dense table text needs a click to read at full size (mitigated by capturing at `1200×750` @ 2×).
2. **Full-Width Hero + Collapsible Tour** — One full-width hero screenshot plus a `<details>` block containing the other three views.
   - *Trade-off:* Maximum inline readability on the hero shot and shortest footprint, but hides three of the four features behind a click.
3. **Full-Width Stacked Walkthrough** — All four views stacked full-width with 1-sentence captions.
   - *Trade-off:* Maximum inline readability with zero clicking, but significantly lengthens the README before `Resource Usage` and `Install`.

**Why Approach 1:** Best fits the goal of a *short, clear, and concise* visual explanation of all Citadel UI capabilities without hiding features or pushing installation instructions down the page.

## Decisions
- **User decided:**
  - Layout: **Approach 1 (2×2 Feature Grid)**.
  - Goal: Short, clear, concise, professional visual explanation of what Citadel is and does.
- **Proposed calls (accepted as defaults):**
  - **Placement:** New `## Web UI` section directly after `## Key Features` in `README.md`.
  - **Theme:** Light + Dark variants via GitHub `<picture>` (`8` optimized PNGs: `{sources,browser,changes,sql}-{light,dark}.png`).
  - **Data:** Reproducible seeded temp vault containing realistic web + local Markdown sources, active FTS5 search results with rendered sections, a real content revision with a unified diff plus a stale/error entry, and an executed SQL query with populated rows.

## Left to the Builder
- Exact demo vault seed content (realistic public-looking docs and local notes with clean titles, word counts, and a meaningful diff).
- Exact capture script location and browser automation mechanism (e.g., headless Chrome DevTools Protocol / Playwright) to drive each view into its active, populated state and toggle light/dark themes cleanly.
- PNG optimization step to keep repo size small.
