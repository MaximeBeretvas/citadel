# README UI Screenshots Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Capture 8 crisp light/dark screenshots of Citadel's 4 embedded Web UI views from a reproducible seeded demo vault and showcase them in a compact 2×2 Feature Grid in `README.md`.

**Architecture:** A zero-dependency Python 3 script (`Docs/assets/screenshots/capture.py`) initializes a temporary vault via `citadel`, seeds realistic web and local Markdown data (including FTS5 sections, unified diffs, and stale/error health rows) via stdlib `sqlite3`, launches `citadel ui` on an ephemeral loopback port, and captures all 8 `1200×750` @ 2× DPR PNGs via headless Chrome (`?theme=light` / `?theme=dark`). `README.md` embeds them in a `## Web UI` 2×2 table using GitHub `<picture>` tags right after `## Key Features`.

**Tech Stack:** Python 3 (stdlib: `sqlite3`, `subprocess`, `socket`, `struct`, `tempfile`, `urllib.request`), `citadel` binary (`cargo build` / `target/debug/citadel`), headless Google Chrome / Chromium, GitHub-flavored Markdown `<picture>`.

**Spec:** [Docs/superpowers/specs/2026-11-29-readme-ui-screenshots-design.md](../../superpowers/specs/2026-11-29-readme-ui-screenshots-design.md)

## Global Constraints
- Asset path: `Docs/assets/screenshots/` with exact filenames `{sources,browser,changes,sql}-{light,dark}.png`.
- Viewport: `1200×750` at 2× device scale factor (`2400×1500` px output PNGs).
- Docs/assets-only change: zero modifications to `src/**`, `Cargo.toml`, or binary version.
- Every view must show realistic, populated active states (no empty panes, no error banners, no private user data).
- Every captured PNG must be visually inspected with `read_file` before committing (per `REVIEW.md`).

## Review Focus
1. **Missing Chrome binary:** `capture.py` must fail fast with a clear message naming `CHROME_BIN` if no Chrome/Chromium executable is found.
2. **Port 4317 already in use:** `capture.py` must bind `citadel ui` to a free ephemeral port (`127.0.0.1:<free>`) so a running local daemon/UI never causes a conflict.
3. **Orphaned child process or temp vault on error:** `capture.py` must terminate `citadel ui` and remove the temp directory inside `try/finally`.
4. **Incomplete JS hydration or empty panes:** Each screenshot must show hydrated data (KPIs, selected page sections, selected unified diff + health rows, executed SQL results), verified both by PNG dimension/size assertions and visual inspection.
5. **Broken image links in `README.md`:** Every `src` and `srcset` path in the new `## Web UI` section must resolve to an existing file in `Docs/assets/screenshots/`.

---

### Task 1: Build Reproducible Screenshot Capture Script

**Files:**
- Create: `Docs/assets/screenshots/capture.py`

**Interfaces:**
- Consumes: `citadel` binary (built via `cargo build` or passed via `CITADEL_BIN`), `src/db/schema.sql` (initialized automatically by `citadel --data-dir <tmp> list`), and headless Chrome (`CHROME_BIN` or standard macOS/Linux paths).
- Produces: Executable script `Docs/assets/screenshots/capture.py` that generates all 8 `2400×1500` PNGs in `Docs/assets/screenshots/` and exits `0` only if all 8 pass PNG header/dimension validation.

- [ ] **Step 1: Verify `citadel` binary builds cleanly**

Run: `cargo build`
Expected: `Finished` with exit code `0`, producing `target/debug/citadel`.

- [ ] **Step 2: Create `Docs/assets/screenshots/capture.py`**

Implement the following functions in `Docs/assets/screenshots/capture.py`:
- `find_chrome() -> str`: Resolves `CHROME_BIN`, `google-chrome`, `chromium`, `chromium-browser`, or `/Applications/Google Chrome.app/Contents/MacOS/Google Chrome`; raises `SystemExit` with a clear message if none is executable.
- `find_citadel_bin(repo_root: Path) -> str`: Resolves `CITADEL_BIN`, `repo_root / "target/debug/citadel"`, `repo_root / "target/release/citadel"`, or `shutil.which("citadel")`.
- `pick_free_port() -> int`: Binds a temporary `AF_INET` socket to `("127.0.0.1", 0)` and returns its assigned port.
- `seed_demo_vault(db_path: Path) -> None`: Populates `vault.db` (already schema-initialized by `citadel --data-dir <tmp> list`) with deterministic, realistic data:
  - **3 Sources** (`rust-book` [web, `ok`], `sqlite-docs` [web, `ok`], `team-runbooks` [local, `ok`]) with realistic origins, tags, and UTC timestamps.
  - **10+ Pages** with realistic titles, URIs, clean multi-heading Markdown bodies, and matching `sections` rows (H1–H3 breadcrumbs, word counts) so `pages_fts` and `sections_fts` triggers populate automatically.
  - **2 `page_revisions` rows** with realistic multi-line unified diffs (`---`/`+++`/`@@`/`-`/`+` lines) so **Changes & Health** opens directly to a crisp colored diff.
  - **2 health rows** in `pages`: 1 `stale` page (`status='stale'`) and 1 `error` page (`status='error'`, `http_status=404`, `error_message='404 Not Found'`).
  - **3 `sync_runs` rows** so sync history is populated.
- `verify_png(path: Path, expected_w: int = 2400, expected_h: int = 1500) -> None`: Reads the PNG magic bytes (`\x89PNG\r\n\x1a\n`) and `IHDR` width/height via `struct.unpack(">II", ...)` and raises `AssertionError` if invalid or mismatched.
- `capture_all(output_dir: Path) -> list[Path]`: Creates a `tempfile.TemporaryDirectory`, runs `citadel --data-dir <tmp> list` to initialize `vault.db`, calls `seed_demo_vault`, starts `citadel --data-dir <tmp> ui --port <port> --no-open`, polls `http://127.0.0.1:<port>/api/health` (timeout 10s), captures `{sources,browser,changes,sql}` × `{light,dark}` with Chrome (`--headless=new --disable-gpu --hide-scrollbars --force-device-scale-factor=2 --window-size=1200,750 --virtual-time-budget=3000 --screenshot=<out> "http://127.0.0.1:<port>/?theme=<theme>#<view>"`), validates each PNG via `verify_png`, optionally optimizes with `oxipng`/`pngquant` if present, and terminates the UI server + deletes the temp dir in `finally`.

- [ ] **Step 3: Test failure-mode guards (missing Chrome)**

Run: `CHROME_BIN=/nonexistent/chrome python3 Docs/assets/screenshots/capture.py`
Expected: Non-zero exit code with a clear error message mentioning `CHROME_BIN` and no lingering processes.

- [ ] **Step 4: Run `capture.py` to generate all 8 screenshots**

Run: `python3 Docs/assets/screenshots/capture.py`
Expected: Exit code `0`, printing all 8 generated `2400×1500` PNG paths and file sizes in `Docs/assets/screenshots/`.

- [ ] **Step 5: Verify no leftover temp processes and check file sizes**

Run: `ls -lh Docs/assets/screenshots/*.png`
Expected: Exactly 8 PNG files (`sources-light.png`, `sources-dark.png`, `browser-light.png`, `browser-dark.png`, `changes-light.png`, `changes-dark.png`, `sql-light.png`, `sql-dark.png`), each non-empty and reasonably sized.

---

### Task 2: Visually Inspect & Polish All 8 Screenshots

**Files:**
- Verify: `Docs/assets/screenshots/{sources,browser,changes,sql}-{light,dark}.png`
- Modify (if polish needed): `Docs/assets/screenshots/capture.py`

**Interfaces:**
- Consumes: All 8 PNGs produced by Task 1.
- Produces: Visually verified, publication-ready PNGs committed alongside `Docs/assets/screenshots/capture.py`.

- [ ] **Step 1: Visually inspect all 4 light-mode PNGs**

Read `Docs/assets/screenshots/sources-light.png`, `browser-light.png`, `changes-light.png`, and `sql-light.png` with `read_file`.
Check each for:
- Clean layout with zero clipping, overlap, or raw template strings.
- Populated KPIs & table (`sources`), populated page list + multi-section detail (`browser`), colored unified diff + stale/error rows (`changes`), executed SQL query + results table (`sql`).
- No visible error banners or distracting "Update available" badge.

- [ ] **Step 2: Visually inspect all 4 dark-mode PNGs**

Read `Docs/assets/screenshots/sources-dark.png`, `browser-dark.png`, `changes-dark.png`, and `sql-dark.png` with `read_file`.
Check each for crisp contrast, readable diff colors, and identical populated state to the light variants.

- [ ] **Step 3: Iterate if any visual defect is found**

If any screenshot shows an empty pane, truncated label, or awkward data, adjust the seed data or wait budget in `Docs/assets/screenshots/capture.py`, re-run `python3 Docs/assets/screenshots/capture.py`, and re-inspect the updated PNG(s) until clean.

- [ ] **Step 4: Commit capture script and verified screenshots**

```bash
git add Docs/assets/screenshots/capture.py Docs/assets/screenshots/*.png
git commit -m "docs: add reproducible Web UI screenshots for README"
```

---

### Task 3: Add `## Web UI` 2×2 Feature Grid to `README.md`

**Files:**
- Modify: `README.md:14-24` (insert `## Web UI` section directly after `## Key Features`, before `## Resource Usage`)

**Interfaces:**
- Consumes: `Docs/assets/screenshots/{sources,browser,changes,sql}-{light,dark}.png` from Task 2.
- Produces: Updated `README.md` with a 2×2 GitHub `<picture>` grid explaining all 4 UI views.

- [ ] **Step 1: Insert `## Web UI` section into `README.md`**

Directly after `## Key Features` and before `## Resource Usage`, add:

```markdown
## Web UI

Launch the embedded offline Web UI with `citadel ui` (or open `http://127.0.0.1:4317` with `citadel serve` / Docker):

<table>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="Docs/assets/screenshots/sources-dark.png">
        <img src="Docs/assets/screenshots/sources-light.png" alt="Citadel Sources view showing KPI cards and indexed web and local sources">
      </picture>
      <br />
      <strong>Sources</strong> — Track web docs and local Markdown folders, page counts, word totals, and one-click Syncs.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="Docs/assets/screenshots/browser-dark.png">
        <img src="Docs/assets/screenshots/browser-light.png" alt="Citadel Knowledge Browser view with FTS5 search and structured Markdown sections">
      </picture>
      <br />
      <strong>Knowledge Browser</strong> — Filter by source or status, search with FTS5, and inspect heading-level sections or raw Markdown.
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="Docs/assets/screenshots/changes-dark.png">
        <img src="Docs/assets/screenshots/changes-light.png" alt="Citadel Changes and Health view with unified diff viewer and stale or error pages">
      </picture>
      <br />
      <strong>Changes &amp; Health</strong> — Review unified diffs from recent Syncs alongside stale or failing pages.
    </td>
    <td width="50%" valign="top">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="Docs/assets/screenshots/sql-dark.png">
        <img src="Docs/assets/screenshots/sql-light.png" alt="Citadel SQL Explorer view running a read-only SQLite query with preset pills">
      </picture>
      <br />
      <strong>SQL Explorer</strong> — Run read-only SQLite + FTS5 queries through the same guarded engine used by MCP.
    </td>
  </tr>
</table>
```

- [ ] **Step 2: Verify every image path referenced in `README.md` exists**

Run:
```bash
python3 -c '
import re, pathlib
text = pathlib.Path("README.md").read_text()
paths = re.findall(r"Docs/assets/screenshots/[a-z0-9_-]+\.png", text)
assert len(paths) == 8, f"expected 8 screenshot refs, got {len(paths)}"
for p in paths:
    assert pathlib.Path(p).is_file(), f"missing: {p}"
print("All 8 README screenshot paths verified:", paths)
'
```
Expected: `All 8 README screenshot paths verified: [...]` with exit code `0`.

- [ ] **Step 3: Confirm docs-only scope (no Rust/binary files changed)**

Run: `git status --short` and `git diff --stat main...HEAD` (or `git diff --stat`)
Expected: Only `Docs/superpowers/**`, `Docs/assets/screenshots/**`, and `README.md` are added/modified (no `src/**` or `Cargo.toml` changes).

- [ ] **Step 4: Commit `README.md` (and design/plan docs if uncommitted)**

```bash
git add README.md Docs/superpowers/specs/2026-11-29-readme-ui-screenshots-design.md Docs/superpowers/plans/2026-11-29-readme-ui-screenshots.md
git commit -m "docs: showcase embedded Web UI screenshots in README"
```
