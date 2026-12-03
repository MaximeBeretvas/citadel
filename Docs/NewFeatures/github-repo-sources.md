# Feature brief: GitHub repository Sources

> **Status:** Idea (input for PRD/SPEC)
> **Date:** 2026-11-30
> **Stage:** `[Idea] -> PRD -> TechSpec -> AtomicTasks -> ...`

## 1. Goal
Add a GitHub repository to the vault as a Source. Its Markdown files become searchable Pages, and Citadel keeps them in line with the repository without manual work.

## 2. Why
- Much documentation lives only in a repository (`README.md`, `docs/`, ADRs, changelogs) and is not published as a website.
- Today the only route is a manual `git clone` added as a local Markdown folder Source. That clone has to be pulled by hand, so the Source silently goes out of date.

## 3. User stories
- As an engineer, I run `citadel add https://github.com/owner/repo` and get the repository's Markdown as Pages.
- As an engineer, I limit a Source to part of the repository (`--include 'docs/**'`) and choose a branch or tag (`--ref v2`).
- As an agent, I add a repository through MCP `manage add` with the same Origin.
- As a user, I never sync by hand: when the repository changes, the Pages follow within the refresh interval.
- As a user, I can see which commit the Source was last synced at.

## 4. Scope

> [!IMPORTANT]
> **v1 makes only documentation files searchable** (`*.md` / `*.markdown`). Source code stays out of the vault in v1. Whether and how to add code is a later phase; see [section 7](#7-later-phase-source-code-as-pages).

**In (v1)**
- Public repositories on `github.com`.
- `*.md` / `*.markdown` files, filtered with the existing include/exclude patterns.
- One branch or tag per Source (default: the repository's default branch).
- Automatic updates through the daemon/`serve` scheduler.
- CLI, MCP `manage` and Web UI: everything goes through `SourceLifecycle`.

**Out (v1)** - see the open questions
- Source code files (later phase, see section 7).
- Issues, PRs, wiki, releases.
- GitLab, Bitbucket, GitHub Enterprise Server.
- Webhooks (push events).

## 5. Options for storage and updates

| # | Approach | Storage | Update detection | Pro | Con |
|---|---|---|---|---|---|
| A | `git clone` + local folder ingest (initial idea) | Working copy in `CITADEL_HOME/repos/<source>/` **plus** Pages in SQLite | `git fetch`, compare `HEAD` | Works for every git host; cheap incremental fetch | Needs the `git` binary (or `gix`/`git2`) in the binary and the container; the content is on disk twice; risks from hooks, submodules, symlinks and LFS; disk use grows with history |
| B | **GitHub API: commit check + tarball** | Only Pages in SQLite | `GET /repos/{o}/{r}/commits/{ref}` with `ETag` -> SHA comparison | No new dependencies (`reqwest`, `flate2`, `tar` already present); no working copy; SQLite stays the only copy; reuses the existing ingest | GitHub-only; every change downloads the whole tarball (heavy for large monorepos) |
| C | GitHub API: tree + changed blobs | Only Pages in SQLite | Commit SHA, then the tree listing; fetch only `.md` files whose blob SHA changed | Fetches only what changed; the blob SHA fits in `pages.etag` | More API calls (rate limit of 60/hour without a token); more code |
| D | Add `github.com/...` as a web Source | Pages in SQLite | Crawl | Already works | GitHub's HTML chrome, rate limits, poor Markdown; not a real solution |

### Recommendation: B, with C as a later optimization
1. **No clone on disk.** SQLite already stores the clean Markdown. A working copy would be a second copy plus a dependency on `git` (against the zero-runtime-footprint rule).
2. **Sync flow:**
   1. Take the Sync claim (as for every Sync).
   2. Ask for the commit SHA of `ref`, with `If-None-Match: <etag>`. On `304` or the same SHA, record an "unchanged" Sync run and stop. A `304` does not count against the rate limit.
   3. If the SHA differs, stream the tarball (`/repos/{o}/{r}/tarball/{sha}`) and keep only entries that match the extension and the include/exclude patterns. Read them in memory; never write to disk.
   4. Hand the files to the same pipeline as local folders: title, normalization, `content_hash`, diff, sections, FTS triggers.
   5. Files that are gone become Stale pages (deleted with `--prune`).
   6. Store the new SHA and ETag on the Source.
3. **Automatic updates:** extend the scheduler from `web` to `web` + `github`. The SHA check is cheap, so the default `refresh_interval_secs` can be shorter (for example 1 hour instead of 24 hours).
4. **Option C** (tree + blobs) replaces step 2.3 once large repositories make the tarball too heavy. The blob SHA in `pages.etag` makes unchanged files free to skip.

### Data model sketch (to be settled in SPEC)
- `sources.kind`: add `'github'` (table-rebuild migration, because SQLite cannot change a `CHECK` constraint in place).
- New Source columns: `git_ref` (branch or tag, `NULL` = default branch), `last_commit_sha`, `commit_etag`.
- `pages.uri`: path relative to the repository (`docs/install.md`), as for local Sources. The GitHub URL can be built from the Origin, ref and URI.
- `pages.etag`: git blob SHA (needed for option C).
- Keep `src/db/schema.sql` and `Docs/SPEC.md` in sync, and update the glossary in `CONTEXT.md` (Source = web URL, local folder **or GitHub repository**).

## 6. Guardrails (from the engineering invariants)
- **Origin validation** lives in `src/sources/origin.rs`: only `https://github.com/<owner>/<repo>` (normalized: no `.git`, no trailing slash, lowercase host). The repository must exist (checked on `add`).
- **Token:** never in `vault.db` (MCP `query` can read the whole DB), never in logs or Sync summaries. Read it at run time from `CITADEL_GITHUB_TOKEN` (or `GITHUB_TOKEN`).
- **Limits:** `max_pages` = maximum number of Markdown files; a cap on tarball size and on file size; a timeout per request; a clear error when the rate limit runs out (`403` with `x-ratelimit-remaining: 0`), with the reset time in it.
- **Tarball safety:** never extract to disk; ignore symlinks, path traversal (`..`) and non-regular files.
- **Lite build** (`--no-default-features`) must keep compiling with this feature.

## 7. Later phase: source code as Pages

**Decision for v1:** not included. Only documentation files are made searchable. Look at source code again in a later phase, once v1 is in use and we know whether agents need it.

Fetching code is not the problem: the tarball already contains it. Making it searchable well is the problem:
- **Section splitting** works on Markdown headings. A code file has none, so it becomes one large section. Splitting per function needs a parser (tree-sitter), which means heavy dependencies per language and clashes with the zero-runtime-footprint rule.
- **Search quality:** the FTS5 tokenizer (`porter unicode61`) is built for prose. It does not split `camelCase` identifiers, and English stemming does not help for code. Code would need its own index (for example a trigram tokenizer), which makes the database much larger.
- **Noise and volume:** a repository often has 50 Markdown files next to 2,000 code files. Generated code, vendor directories and lockfiles would push documentation out of search results and use up `max_pages`.
- **Churn:** code changes much more often than documentation, so each Sync writes more revisions.
- **Secrets:** committed `.env` files or keys would become readable for every agent through MCP `query`.
- **Value:** for your own repositories an agent already has the code locally. The vault mainly adds value for repositories you have not checked out (third-party libraries).

**Possible approach for the later phase:**
1. Documentation-like files through include patterns (`examples/**`, OpenAPI/JSON schemas, `*.proto`).
2. Opt-in per Source (for example `--include-code`): split code into fixed-size line chunks with path and line numbers as headings; add a column for the page type (documentation or code) so `query` can filter on it; exclude binaries, `vendor/`, `node_modules/`, generated files, lockfiles and files above a size cap by default.
3. Optionally a separate trigram FTS index for code.

## 8. Open questions
1. **Private repositories in v1?** If yes: token through an environment variable only, or also `gh auth token`? How does the token reach the container (`docker run -e`)?
2. **Documentation file types:** only `.md`/`.markdown`, or also `.mdx`, `.rst`, `.adoc`, notebooks? (Source code is a later phase; see section 7.)
3. **Default selection:** the whole repository, or only `README.md` + `docs/**` by default? Many repositories have hundreds of irrelevant `CHANGELOG`/vendor `.md` files.
4. **Ref strategy:** follow a branch (moves along) or pin a tag/commit? Several refs of the same repository as separate Sources (Origin uniqueness: is `origin` + `ref` the key)?
5. **Default refresh interval** for GitHub Sources: 1 hour, 24 hours, or the same as web Sources?
6. **Tarball vs. tree + blobs (B vs. C):** from what repository size does C become necessary? Do we start with C right away?
7. **Other hosts:** GitLab, Bitbucket and GitHub Enterprise Server later? GHE on an internal host would fall under the Private-origin rule. That argues for a generic git approach (A with `gix`) instead of the GitHub API.
8. **Links and images:** rewrite relative links (`../guide.md`) and images to absolute GitHub URLs, or leave them as they are?
9. **Page URL:** should `query` return a clickable GitHub URL (new column or view), or is the relative path enough?
10. **Monorepos and submodules:** ignore submodules, or follow them as separate Sources?
11. **Webhooks:** not possible for a local daemon without a public endpoint. Is polling enough, or do we want an optional GitHub Actions trigger later?
12. **Commit history:** is `page_revisions` (the latest diff) enough, or do we want the commit message or author per change?
13. **Existing local clones:** offer a migration from a local Source (a `git` folder) to a GitHub Source?

## 9. Next step
Answer the open questions (grill session), then move the decisions into `Docs/PRD.md` and `Docs/SPEC.md`, record an ADR for the storage choice (B vs. A), and split the work into atomic tasks under `Docs/AtomicTasks/`.
