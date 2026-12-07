# Code-Mode Rules — Coding Discipline & Site Publishing

> Module of the repo's operating rules, split out of `CLAUDE.md`.
> **Read this before touching `site/`, `scripts/`, `tests/`, `infra/`, `.github/`, or root config.** It governs
> all code-mode work. The common rules in `CLAUDE.md` (language rule, core principles,
> `docs/log.md`, skill routing) always apply on top of this file.

---

## 1. Coding discipline

> **Scope:** these rules govern **code** — `site/`, `scripts/`, `.github/`, root config. They do **not** govern wiki prose; `docs/rules/wiki-content.md` does. Adapted from the Karpathy guidelines (multica-ai/andrej-karpathy-skills).
>
> **Tradeoff:** this biases toward caution over speed. For trivial edits, use judgment.

### 1.1 Think before coding
**Don't assume. Don't hide confusion. Surface tradeoffs.**
- State your assumptions explicitly. If uncertain, ask.
- If multiple interpretations exist, present them — don't pick silently.
- If a simpler approach exists, say so. Push back when warranted.
- If something is unclear, stop. Name what's confusing. Ask.

### 1.2 Simplicity first
**Minimum code that solves the problem. Nothing speculative.**
- No features beyond what was asked. No abstractions for single-use code.
- No "flexibility" or "configurability" that wasn't requested.
- No error handling for impossible scenarios.
- If you write 200 lines and it could be 50, rewrite it.
- Ask: "would a senior engineer call this overcomplicated?" If yes, simplify.

### 1.3 Surgical changes
**Touch only what you must. Clean up only your own mess.**
- Don't "improve" adjacent code, comments, or formatting. Don't refactor what isn't broken.
- Match existing style, even if you'd do it differently.
- If you notice unrelated dead code, mention it — don't delete it.
- Remove imports and variables that *your* changes made unused; leave pre-existing dead code alone.
- The test: every changed line traces directly to the task.

### 1.4 Goal-driven execution
**Define success criteria. Loop until verified.**
- Every task in `docs/tasks/<phase>/prd.json` has an Acceptance Criterion. That AC is your success criterion — do not redefine it.
- Turn vague subtasks into verifiable goals ("fix the bug" → "reproduce it with a command, then make that command pass").
- A task is done when its AC is *demonstrated*, not when the code "looks right".
- **When an AC needs human eyes** (visual polish, dark mode, how Korean search actually feels), say so explicitly and mark it unverified. Never claim it passed on your own judgment.

### 1.5 Readability
**Write code that reads clearly — this is about clarity, NOT adding layers. It never overrides §1.2.**
- Names reveal intent; no cryptic abbreviations.
- Small, single-responsibility functions — extract a well-named helper instead of a long block, but do not introduce new abstraction layers.
- Avoid duplication only where it already repeats; don't pre-factor for hypothetical reuse.
- Prefer early returns over deep nesting.
- Comments explain *why*, not *what*.

---

## 2. Site publishing (build.py → site/dist/ → S3 + CloudFront)

The wiki is published as a public website by a hand-rolled static generator, `site/build.py`,
which renders `wiki/*.md` to `site/dist/` and adds Pagefind full-text search. Deploy target is
**AWS — a private S3 bucket behind CloudFront**, provisioned by the Terraform in `infra/` and
published by `.github/workflows/deploy.yml`. Phase plans and PRDs live under `docs/tasks/`. (History: phases 1–7 used
Quartz 5 vendored into `site/` plus a `site-test/` redesign variant; both were retired in the
phase-8 consolidation — see §2.4.)

### 2.1 The `raw/` boundary — non-negotiable

`raw/` holds full auto-generated transcripts of **other people's** YouTube videos and full text of
other people's articles. It must **never** be published to the web. **This repo is public as of
phase-15 (2026-08-06)**, so the boundary no longer rests on repo visibility. Two protections, both
required:

1. **`raw/` is never tracked by git here.** The source documents live in a separate private repo,
   `omottomo/llm-wiki-raw`, attached as a nested git repo inside `raw/`; the parent `.gitignore`
   ignores `raw/`. `verify_site.py`'s `check_raw_untracked` asserts `git ls-files raw/` is empty,
   so a `git add -f raw/...` slip fails the build instead of riding a merge into the public remote.
   Only the filename list crosses over, as `docs/raw-manifest.txt` (slugs, no content), which is
   what keeps the `raw/ ↔ wiki/sources/` parity check alive in CI where `raw/` does not exist.
2. The generator's **content root is `wiki/` only** — `site/build.py` renders exactly the pages in `lint_wiki.wiki_pages()`; `raw/`, `CLAUDE.md`, `docs/` (which holds `log.md` and `backlog.md`), `.claude/`, `.obsidian/` all sit outside it and are never read.

**Every build must be audited:** `python3 scripts/verify_site.py` exits `0` — its leak audit checks that no raw-derived page is rendered, no transcript content appears verbatim in the output, no absolute local path (`/Users/...`) leaks, and every literal `raw/` match is a bare source citation. This is the standing close-out gate.

**`omottomo/llm-wiki-archive` is private and must never be flipped.** It is the pre-rewrite repo,
renamed and frozen by phase-15; it still holds every transcript and both real author emails in its
history and its `refs/pull/*`. Same for `omottomo/llm-wiki-raw`. Making either public undoes this
whole phase.

### 2.2 Architecture invariants

- **One generator, no framework.** `site/build.py` is a single Python script that reuses `scripts/lint_wiki.py`'s parsing (`wiki_pages`, `parse_frontmatter`, `page_key`, wikilink/backlink helpers) and renders with `markdown-it-py` — the only dependency, pinned in `site/requirements.txt`. All styling is one file, `site/style.css`. No Node build, no vendored SSG.
- **Output is `site/dist/`** — git-ignored (root `.gitignore`), never committed. `build.py` rewrites it from scratch each run and fails (exit 1) on any broken internal link.
- **Search is Pagefind**, added after the build: `npx -y pagefind@1 --site site/dist` indexes the `data-pagefind-body` articles. It is the only Node touchpoint and needs no install step.
- **Korean UI**: pages are `lang="ko"`; the display font (Pretendard) is loaded from `site/style.css`. `build.py` reads `wiki/` directly — there is no content symlink.
- **`SITE_URL` in `site/build.py` must match the domain the site is served from** (the `domain` Terraform variable in `infra/`). If they drift, the sitemap, `robots.txt` and canonical URLs point at the wrong host.
- **Deploy**: `.github/workflows/deploy.yml` runs on push to `main` — `pip install -r site/requirements.txt && python3 site/build.py && npx -y pagefind@1 --site site/dist`, then `verify_site.py`, then `aws s3 sync site/dist` to the site bucket and a CloudFront invalidation.
- **Terraform init needs the backend file**: `terraform -chdir=infra init -backend-config=backend.hcl`. The `backend "s3"` block in `infra/versions.tf` deliberately omits `bucket` — the name embeds the AWS account ID and this repo is public, and a backend block cannot take variables. `infra/backend.hcl` and `infra/terraform.tfvars` are gitignored; copy them from the tracked `*.example` files. A bare `terraform init` will prompt for the bucket instead of failing, which is easy to misread as a broken backend.

### 2.3 Verification (verify by running the real thing)

| Check | Command | Pass |
|---|---|---|
| Wiki link integrity, frontmatter, index, orphans | `python3 scripts/lint_wiki.py` | exit `0` |
| Lint fixtures (golden + every defect) | `python3 scripts/test_lint_wiki.py` | exit `0` |
| Site builds (no broken internal links) | `python3 site/build.py` | exit `0` |
| Build invariants (pages, wikilinks, backlinks, search wiring) | `python3 site/test_build_site.py` | exit `0` |
| **`raw/` leak audit** | `python3 scripts/verify_site.py` | exit `0` |
| Output artifact ignored | `git check-ignore site/dist` | ignored |

Never commit `site/dist/`, `.env`, or `.claude/settings.local.json`.

### 2.4 Accumulated rules

*(When a phase uncovers a constraint the next session would otherwise rediscover the hard way, record it here. Only what would surprise someone who just cloned the repo; do not restate what the code already says.)*

- **The index layout and `lint_wiki.py` are one mechanism, not two** (2026-09-22, phase-20). Moving the per-page listings out of `wiki/index.md` into the category pages under `wiki/categories/` is not a content edit — it breaks `check_index_coverage`, which asserted every page is linked *from index.md*. The check now follows **exactly one hop**: `index.md` → a category page it links → the pages. Two companion exclusions come with it and are easy to miss: `build_inbound_map` skips `categories/` pages as link sources, and `check_orphans` skips the category pages themselves. Without the first, every listed page has an inbound link from its hub and the orphan check silently always passes; without the second, the hubs report themselves as orphans because `index.md` is not counted as a source. `site/build.py` needed a `SECTIONS` entry — sections are data-driven, so the listing page, breadcrumb, home card and sitemap follow for free — plus `category_map()`, which parses the category pages' wikilinks to group every listing; `wiki/index.md` is deliberately **not built** (the operator's call after review: readers get categories, the index exists for skills and lint). Grouped listings render each category as a native `<details>` that is **closed by default** (only the category name and count show; no JS), and sort client-side (제목순 / 최근 갱신순) with inline JS off `data-title` / `data-updated`, stored in `localStorage` like the theme toggle. The home page carries no category cards — categories are reached from the header nav, the start path and `/categories/`. The fixture pair that pins this lives at `tests/fixtures/golden-wiki` (a MOC-listed page must lint clean) and `tests/fixtures/defects/category-not-linked-from-index` (a category page the index does not link covers nothing). **Adding a fixture needs `git add -f <fixture>/raw/`** — the root `.gitignore` entry `raw/` matches at any depth, so a new fixture's `raw/` is silently left untracked and the fixture that passes locally exits `2` in CI (*raw/ 도 docs/raw-manifest.txt 도 없습니다*), not `1`. Every pre-existing fixture was force-added the same way.

- **A required status check + a `paths:` filter is a merge deadlock** (2026-08-06, phase-15). A workflow filtered out by `paths:` reports **nothing** — it does not report success — so a ruleset that requires that check leaves the PR at `mergeStateStatus=BLOCKED` forever, waiting on a run that will never start. This fired immediately: the phase-15 close-out PR touched only `docs/` and `infra/`, neither of which was in `verify.yml`'s list. `verify.yml` therefore runs **unfiltered** now; `deploy.yml` keeps its filter, because that one decides whether a merge is worth a rebuild and an S3 sync, and nothing requires it. The alternative — extending the paths list — just moves the trap to the next path nobody thought of. (GitHub's documented workaround is a dummy job with the same name; an unfiltered 20-second workflow is less machinery.)

- **A new GitHub repo has a new repo ID, and the OIDC `sub` claim is pinned to it** (2026-08-06, phase-15). Moving the history into a fresh public repo kept the owner and the repo *name* identical, so the phase-15 plan recorded that `github_repo` / `github_repo_immutable` needed no change. That is wrong for the immutable form: GitHub issues `repo:<owner>@<ownerID>/<repo>@<repoID>:ref:...`, and the **repo ID changes** — `1298234217` (now `llm-wiki-archive`) → `1324905842`. The trust policy in `infra/iam-deploy.tf` still named the old one, so the first deploy after the move died at *"Could not assume role with OIDC: Not authorized to perform sts:AssumeRoleWithWebIdentity"* — a message that reads like a broken provider, not a stale ID. Read the current value with `gh api repos/<owner>/<repo>/actions/oidc/customization/sub`, set `github_repo_immutable` in `infra/variables.tf`, and **`terraform apply`** — a config edit alone changes nothing, the trust policy lives in AWS. Any repo rename/recreate needs this same pass.

- **Untracking a file deletes it from every *other* working tree that pulls the change** (2026-08-06, phase-15). `git rm --cached` + `.gitignore` leaves the file alone in the tree where you ran it, so it looks harmless. It is not: the commit records a deletion, and any checkout whose previous HEAD still tracked the path removes it on `git pull` — being gitignored afterwards does not protect it. That is how all 29 files under `raw/` and `infra/terraform.tfvars` vanished from this working tree the moment the untrack commit landed on `main`. `raw/` came back from its own private remote and `terraform.tfvars` from the pre-rewrite mirror, which is exactly why both existed first. **Before merging any untrack commit, confirm the file is recoverable from somewhere that is not this repo** — a remote, a mirror, or a tracked `*.example` to rebuild from.

- **A force-push does not remove anything from a GitHub repo you are about to make public** (2026-08-06, phase-15). This is why the repo was not flipped in place. Rewriting history with `git filter-repo` and force-pushing leaves the pre-rewrite commits **reachable**: `refs/pull/N/head` pins the head of every PR that was ever opened, and dangling objects stay fetchable by SHA until GitHub's own GC runs — on GitHub's schedule, with no completion signal you can check. While the repo is private nobody can reach them; the moment it goes public, every purged transcript and every purged email is one `git fetch origin <sha>` away, and the SHAs are printed on the PR pages themselves. The documented remedy is a GitHub Support ticket to purge cached views, which is a round trip you cannot verify. The move that actually works: **rename the old repo, keep it private and frozen, create a *fresh* public repo, and push the rewritten history into it.** The old `refs/pull/*` stay behind the private repo's access control where they started. Corollary: this makes the flip irreversible for everyone else — every existing clone is orphaned by the SHA rewrite and must be re-cloned.

- **Quartz is gone** (2026-07-20, phase-8 consolidation). Phases 1–7 published via Quartz 5 vendored into `site/`, with a `site-test/` variant for redesign experiments; both directories were deleted and the hand-rolled generator built in `web/` was renamed to `site/`. Any Quartz-era term in old log entries or phase plans (`quartz.config.yaml`, `custom.scss`, `site/public`, content symlinks, `site-test/`) refers to infrastructure that no longer exists; the rules written for it were removed from this list on 2026-12-01 and remain in git history.

- **Two workflows both triggered by `push` to `main` are concurrent, not sequential — `deploy: needs: [verify, lint]` in one file is what orders them** (2026-08-03, phase-11). `verify-site.yml` and `deploy-site.yml` shared the same trigger, so a merge started both at once and neither waited on the other. Deploy only looked gated because it re-ran `test_build_site.py` and `verify_site.py` inline before the S3 sync — and **`lint_wiki.py` was not in that inline copy**, so for the whole phase-9/10 window a lint violation reddened CI while the site shipped anyway. The two are now one file, `.github/workflows/site.yml`, with `deploy` declaring `needs: [verify, lint]`; that line is the entire ordering mechanism, and the delete of `deploy-site.yml` had to ride in the same commit or `main` would briefly carry two live deploy paths. Four things worth not rediscovering. (a) **The `verify_site.py` call inside `deploy` is deliberate redundancy, not leftover duplication** — the `verify` job audited a *different* `dist/` on a *different* runner, while this one audits the exact tree about to be uploaded to a public bucket; §2.1 is non-negotiable, so it stays even though it looks like a copy. `test_build_site.py` was dropped from `deploy` for the opposite reason: it shells out to `build.py` and Pagefind itself (`site/test_build_site.py:19-23`, `:162-172`), so deploy was building the site three times per push for no added signal. (b) **`concurrency` belongs on the `deploy` job, not the workflow** — at workflow level the `deploy-site` group would serialize `verify` and `lint` too. Same for `permissions`: workflow level is `contents: read`, and `id-token: write` is scoped to `deploy` alone. (c) **The OIDC trust pins only repo and ref**, not the workflow — `infra/iam-deploy.tf:22-29` is `sub = repo:<owner>/<repo>:ref:refs/heads/main` with no `job_workflow_ref` and no `environment`, so the workflow file can be renamed or merged freely without touching Terraform. Branch-protection required checks key on **job names**, though, so `verify` / `lint` / `deploy` must keep theirs. (d) `python-version` was `"3"` in verify and `"3.12"` in deploy — verification and deployment could run on different interpreters. All three jobs are pinned to `"3.12"` now; keep them equal.
- **The rendered site is a filtered view of `wiki/`, not a mirror of it** (2026-08-02, phase-10). `site/build.py`'s `strip_internal_sections` drops two things from every page body before rendering: the whole `## 기존 위키와의 연결` section and the `- raw: …` bullet inside `## 출처 정보`. The blocklist is the `INTERNAL_SECTION` / `SOURCE_INFO_SECTION` / `RAW_BULLET_RE` constants at the top of `build.py`. **The `wiki/` source must keep both** — `wiki-query` and `wiki-lint` read the connection section, and the raw parity check reads the bullet — so the fix for "this shouldn't be on the site" is the filter, never an edit to `wiki/`. Corollary for the leak audit: `verify_site.py` now sees *zero* legitimate `raw/` citations in the output, so its whitelist is exercised by nothing; a future `raw/` match in built HTML is a real leak, not template noise.
- **The citation-chip parser is deliberately coupled to the authoring convention in `wiki-content.md` §4.2** (2026-08-02, phase-10). `render_citations` parses the exact form `(→ [[sources/slug|#N 라벨]])`: `#N` becomes the chip's number, the label its tooltip, and a paren holding only `sources/` links loses the `(→ … )` wrapper. Anything off-format is left as prose and renders raw mid-sentence — the parser has no error path, it just doesn't match. Same shape as the `KNOWN_TAG_VARIANT_GROUPS` entry below: the convention is owned by the docs, the parser mirrors it, and the two can drift — **when you edit one, edit the other.** (`build.py` also masks fenced code with `lint_wiki.FENCE_RE` before substituting, so `[[...]]` and `(→ ...)` inside a code fence stay literal; this paid off the ponytail debt the pre-phase-10 `link_wikilinks` carried.)
- **Only `pagefind/fragment/*`, `pagefind/index/*` and `pagefind/*.pf_meta` may be cached `immutable`** (2026-08-02, phase-9). Pagefind's output *looks* content-hashed but is a mix: those three are, while `pagefind-entry.json`, `pagefind.js`, `pagefind-ui.{js,css}`, `pagefind-worker.js`, `pagefind-highlight.js`, `pagefind-{component,modular}-ui.{js,css}` and `wasm.unknown.pagefind` have **stable names and changing contents**. `pagefind-entry.json` is the trap: a fixed name whose body names the hashed meta file (`{"hash":"ko_292fb8fb4e"}`). Freeze it for a year and a rebuild + `--delete` removes the `.pf_meta` it points at, so returning visitors request a 404'd file and search silently dies — and a CloudFront invalidation cannot fix it, since invalidation clears edge caches, never browser caches. The two deploy syncs therefore split on a **whitelist** of the three hashed patterns (long cache) and its complement (short cache): the filters are exact complements, so every object stays under exactly one pass's `--delete`, and any new stable-named file a future Pagefind adds defaults to the safe side.
- **Absolute local paths leak the operator's identity** (2026-07-12). Frontmatter like `raw: /Users/<name>/...` ships the username and directory layout into public HTML *and* the search index `static/contentIndex.json`. Five pre-existing source pages had this; fixed in content mode. Authoring rule now in `docs/rules/wiki-content.md`; regression check in `verify_site.py`.
- **CI now runs `lint_wiki.py`, and the corpus is expected to stay at zero** (2026-07-17, supersedes the 2026-07-13 rule that CI deliberately excluded it). Lint used to exit `1` on the whole corpus — ~58 real content defects the phase-3 checks surfaced — so it was kept out of CI to avoid a permanently-red `main`, with the standing condition "add it only after a lint run is green." That debt was cleared in a content-mode pass and lint exits `0`, so the gate is in (its own job — lint needs no Node, npm or build, so folding it into the site matrix would make it wait on the build and then run twice for the same files). **Consequence: a lint violation now breaks `main`.** Run `python3 scripts/lint_wiki.py` before pushing wiki prose; it is no longer advisory.
- **`KNOWN_TAG_VARIANT_GROUPS` in `lint_wiki.py` duplicates the merge table in `docs/rules/wiki-content.md` §4.1 — on purpose** (2026-07-13). The dependency runs *docs ← lint*, not the reverse: lint's tag-hygiene report is what tells a human which variant pair to curate into the table. Having lint parse that prose table back would invert the direction and add a silent-failure mode (a reformatted row parses wrong with no error) to save five lines. The two can drift — when you edit one, edit the other.

- **This gate was red from its first run and stayed red for two days** (2026-07-17). How it happened (Quartz era, a vendored `.gitignore` that ignored itself): `site/` was left unfixed as a "live follow-up" while CI already ran `verify_site.py`, so the audit reported `site/node_modules`, `site/public` and `site/.quartz` as un-ignored on every push to `main`. **The workflow has never once been green** — it failed on the phase-3 merge that introduced it and on the phase-4 merge after it, and nobody noticed, because nothing downstream reads its status. Two lessons. (a) A gate nobody watches is not a gate; when you add one, watch its *first* run go green (`gh run list`) or you have shipped a decoration. (b) A red gate is worse than no gate — it trains everyone to ignore it, so the *next* failure (a real `raw/` leak) reads as more of the same noise. Never leave a check red as a follow-up: fix it or don't add it yet.

- **A verification script that swallows errors or misreads an exit code is itself a false verdict generator** (2026-07-13). Two live cases from this phase, both caught only because a result contradicted another signal: (a) an HTML structure parser hit a `TypeError` on a valueless `class` attribute, its `try/except` swallowed the error and aborted the parse, and it then reported **0 matches for every check** — a false FAIL that read exactly like a broken site; (b) `${PIPESTATUS[0]}` is empty in zsh (arrays are 1-indexed), so `cmd | tail` followed by `$?` reports **`tail`'s** exit code, not the command's — a "build exit 0" that measured nothing. Treat a checker's `0` as "did not see", not "not present": cross-check it against an independent signal (a grep against a parser, a bare run against a piped one) before believing it. Never write a bare `except:` in a check.

- **Lint rules ARE the schema — a schema change updates lint + fixtures, never a one-off migration script** (2026-07-19, phase-7). When you add or change a required frontmatter field (`credibility`, `volatility`, …) or any structural rule, the change lands in three coupled places, not one: the rule doc (`docs/rules/wiki-content.md` §1), the enforcing check in `scripts/lint_wiki.py`, and the fixture suite under `tests/fixtures/` (`golden-wiki/` must still lint clean; `defects/<check>/` gains one red variant for the new violation, each carrying an `expect.txt` substring). `scripts/test_lint_wiki.py` — a stdlib `assert` runner, no framework — then runs golden (expect exit 0) and every defect (expect exit 1 + its substring) and is wired into the CI `lint:` job **after** `lint_wiki.py`; a future refactor that silently disables a check turns that defect fixture green and fails the runner, so the check can't rot unnoticed. `lint_wiki.py --root <dir>` (added phase-7, guarded so the default path stays byte-identical) is what lets the runner point lint at a fixture tree. Consequences: (a) migrate the corpus **by hand** for a schema change — frontmatter-only, no `updated` bump for a metadata field per `wiki-content.md` §4.3 — and let lint verify, rather than writing throwaway migration code; (b) run `python3 scripts/test_lint_wiki.py` before pushing, same standing as `lint_wiki.py`; (c) adding a new lint violation without a matching defect fixture is an incomplete change — the "every distinct `add()` has a red fixture" invariant is the guard's whole value.

- **Mermaid diagrams render in the browser from a pinned jsdelivr build — `mermaid@11.17.2`, ESM, loaded only on pages that contain a `<pre class="mermaid">`** (2026-09-17, phase-18). `site/build.py` turns a ```` ```mermaid ```` fence into `<pre class="mermaid" data-pagefind-ignore>` (source HTML-escaped; the script reads `textContent`, so the browser hands Mermaid the exact text) and appends `MERMAID_SCRIPT` to `<body>` iff the rendered body contains that class — a page without a diagram makes no CDN request. The script calls `mermaid.render()` per block from a `data-src` copy of the source and re-renders on `#theme-toggle` click (`neutral` theme for light, `dark` for dark), because Mermaid bakes colours into the SVG and cannot follow `data-theme` via CSS. This is a **runtime CDN dependency**, same class as Pretendard and Pagefind's UI assets; the escape hatch is to vendor `mermaid.esm.min.mjs` under `site/` and point `MERMAID_CDN` at `/vendor/…`. Bump the pin deliberately — 12.0.0 landed 2026-09-10 and was skipped as one week old. `wiki/assets/` (licensed official-doc images, `docs/rules/wiki-content.md` §1.4) is mirrored to `dist/assets/` by `copy_assets`; `verify_site.py` `check_assets_parity` fails the build if the mirror drifts. S3/CloudFront needed no change: `aws s3 sync site/dist` already covers every path in `dist/` (new `assets/` fall in the short-cache pass), and no response-headers policy or CSP exists on the distribution.
