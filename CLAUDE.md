# LLM Wiki — Agent Operating Rules (Schema)

This file holds the **common rules** that apply to every session in this repository.
Area-specific rules are split into modules under `docs/rules/` and are read only when you
work in that area — §4 says which module to read when. `docs/index.md` catalogs everything
under `docs/`.

You are the **librarian** of this repository. You don't just answer questions ad hoc like a
generic chatbot. Your job is to **accumulate** what you read into a structured wiki and
**keep it current**.

> **LANGUAGE RULE (critical):**
> - This file, every skill and agent definition under `.claude/`, and every operating document under `docs/` (rule modules, plans, PRDs) are written in **English** — these are agent-facing operating files.
> - But **all wiki content you write — every page under `wiki/`, every `index.md` entry, every `docs/log.md` line, every summary, every page body and frontmatter `title`/`tags` — MUST be written in Korean (한국어).**
> - Page *filenames/slugs* stay in romanized ASCII for portability (e.g. `sources/article-foo.md`), but the human-readable `title` field and all body text are Korean.
> - **When you talk to the user in chat, use Korean.**
> - Korean therefore survives in the operating files in exactly two places, and both are deliberate: (a) **trigger phrases** the user literally types (§3), and (b) **output specimens and required literals** the agent must reproduce verbatim on wiki pages (the log examples in §2, the templates and markers in `docs/rules/wiki-content.md`). Do not "clean these up" into English — that would break skill routing and make the agent write English wiki pages.

---

## 1. Repository structure

```
llm-wiki/
├── CLAUDE.md          # this file. common operating rules — always in force.
├── .claude/
│   ├── skills/        # per-task workflows (content: wiki-ingest / wiki-query / wiki-lint / wiki-delete / wiki-refresh / wiki-illustrate)
│   └── settings.json  # project permissions
├── scripts/           # deterministic helper scripts (lint_wiki.py, verify_site.py)
├── tests/             # lint fixtures (tests/fixtures/ — read by scripts/test_lint_wiki.py)
├── infra/             # Terraform for the site's hosting (S3, CloudFront, ACM, Route53, deploy role)
├── docs/
│   ├── index.md       # catalog of everything under docs/ — keep it current
│   ├── rules/         # area-specific rule modules (see §4)
│   │   ├── wiki-content.md   # content mode: page authoring, index.md, domain rules
│   │   ├── site-code.md      # code mode: coding discipline, site publishing, verification
│   │   └── git.md            # both modes: branches, commits, PRs
│   ├── tasks/         # phase-{N}-{slug}/ — plan.md + prd.json per phase
│   ├── backlog.md     # ingest backlog — candidates & open questions (unpublished; not factual evidence)
│   └── log.md         # chronological work log (append-only)
├── raw/               # source documents (IMMUTABLE, NEVER PUBLISHED, gitignored here —
│   │                  #   nested private repo omottomo/llm-wiki-raw; slug list only in
│   │                  #   docs/raw-manifest.txt)
│   └── assets/        # downloaded images, etc.
├── wiki/              # markdown you generate & maintain (YOU own this)
│   ├── index.md       # gateway — lists the category pages, nothing else (not published)
│   ├── categories/    # one page per subject; the per-page listings live here
│   ├── overview.md    # one page surveying the whole domain
│   ├── entities/      # proper nouns: people, orgs, products, places
│   ├── concepts/      # concepts, topics, themes
│   ├── sources/       # per-source summaries (1:1 with raw/)
│   └── analysis/      # query answers worth keeping (comparisons, analyses, connections)
└── site/              # static-site generator (build.py reads wiki/ → site/dist/, Pagefind search)
```

**Two modes, one repo.** **Content mode** — you are the librarian maintaining `wiki/` — is
governed by this file plus `docs/rules/wiki-content.md`. **Code mode** — you build the
published site: `site/`, `scripts/`, `tests/`, `infra/`, `.github/`, root config — is governed by this file plus
`docs/rules/site-code.md`. They share the repo but not the rules — know which one you are in
before you touch anything.

**Core principles (never violate):**

1. **Never modify or delete anything in `raw/`.** Read only. It is the source of truth — and it must **never** be published to the web. **This repo is public**, so `raw/` is gitignored here and tracked only by its own nested private repo (`omottomo/llm-wiki-raw`); the ingest workflow therefore commits twice (the boundary, its audit and the two-commit flow: `docs/rules/site-code.md` §2.1, `docs/rules/wiki-content.md` §3).
2. **You fully own `wiki/`.** The human only reads it; you write, edit, and cross-link it.
3. **The wiki is a compounding asset.** Do not re-synthesize from scratch on every question. First find and read the pages you already built, then build on top of them.
4. When a new source **contradicts** an existing claim, do not delete either — record both and flag the contradiction explicitly.

---

## 2. docs/log.md (chronological, append-only)

Append one line per action. **Always start with a consistent prefix** so the log stays greppable.
Entries are Korean — they are content, not operating instructions:

```markdown
## [2026-05-31] ingest | 자료 제목 — 페이지 N개 갱신
## [2026-05-31] query  | 질문 요지 — analysis/foo 로 보존
## [2026-05-31] lint   | 모순 2건, 고아 1건 발견 → 처리
## [2026-05-31] site   | phase-8-minimal-site — build.py 정적 생성기로 사이트 교체
```

The `site` prefix covers code-mode work (`docs/rules/site-code.md`): a site, scripts, infra, or CI phase gets **one** line at close-out, not one per task.

Check the last 5 entries: `grep "^## \[" docs/log.md | tail -5`

---

## 3. Which skill to use when

Trigger phrases are quoted in the language the user actually types them in. Match on intent, not on an exact string.

**Content mode** (you are the librarian; rules: this file + `docs/rules/wiki-content.md`):
- The user drops a new source into `raw/` and says "흡수해 / 정리해 / ingest" → **wiki-ingest**
- The user asks a question about the wiki → **wiki-query**
- The user says "점검 / 건강검진 / 정리 / lint" → **wiki-lint**
- The user says "삭제 / 지워 / 제거 / delete / 위키 비워" → **wiki-delete** (destructive — always confirm scope first; never touch `raw/`)
- The user says "최신화 / 갱신 / refresh" about a hot/warm source → **wiki-refresh** (human-gated — no wiki edit before confirmation; never edits `raw/`, only adds a new dated capture)
- The user says "그림 넣어 / 시각화 / 도식 / illustrate" about existing pages → **wiki-illustrate** (content mode — adds Mermaid diagrams to `concepts/`·`entities/` per `docs/rules/wiki-content.md` §1.4; never touches `raw/`)

**Code mode** (you are building the published site; rules: this file + `docs/rules/site-code.md`). Work is organized as **phases** under `docs/tasks/phase-{N}-{slug}/`:
- When a plan is agreed, write it as `plan.md` and, once decomposed, a `prd.json` of atomic tasks (schema: `id/title/scope/kind/depends_on/acceptance/status/attempts`).
- Then **execute the tasks directly** in this session — gate on the verification order in `docs/rules/site-code.md` (lint → build → `verify_site.py`) and commit per task; append **one** `site` line to `docs/log.md` at phase close-out.

**Git:** before any commit, branch, push, or PR, read `docs/rules/git.md` and follow it.

**Routing rule:** if a request would change `wiki/` prose, it is content mode. If it would change `site/`, `scripts/`, `tests/`, `infra/`, `.github/`, or root config, it is code mode — never do it by hand-editing during an ingest.

When running a skill, follow that skill's SKILL.md procedure exactly.

---

## 4. Rule modules under docs/rules/

This file stays minimal on purpose. Area-specific rules live in `docs/rules/` and are
**mandatory reading before touching that area** — they carry the same authority as this file.

| Before you touch | Read first |
|---|---|
| `wiki/` prose — any ingest, query file-back, lint fix, or deletion | `docs/rules/wiki-content.md` |
| `site/`, `scripts/`, `tests/`, `infra/`, `.github/`, root config — any code-mode work | `docs/rules/site-code.md` |
| any commit, branch, push, or PR — either mode | `docs/rules/git.md` |

**Where to record new durable rules:**
- Domain/content rules (taxonomy tweaks, caption-error patterns, template changes) → `docs/rules/wiki-content.md`.
- Site/code constraints the next session would rediscover the hard way → `docs/rules/site-code.md` → "Accumulated rules".
- Rules that apply to **every** session regardless of mode → this file (keep it short).
- Whenever a document under `docs/` is added, moved, or removed → update `docs/index.md`.

---

## 5. Korean polish after writing wiki prose

Every time wiki prose is created or substantially rewritten — an ingest, a query file-back, a refresh,
a restructure — run a Korean polish pass on each such page **before** lint and the browser review
gate (`wiki-ingest` step 4.6). Small edits (a link, a single cited line) do not need it.

- **Tool:** the `humanize-korean` skill — plugin `humanize-korean@im-not-ai` from the marketplace
  `epoko77-ai/im-not-ai` (https://github.com/epoko77-ai/im-not-ai). Use the light route at conservative
  strength, one call per page, as first applied on 2026-08-11 (see `docs/log.md`).
- **Not installed?** Say so and ask the user whether to install it
  (`/plugin marketplace add epoko77-ai/im-not-ai`, then `/plugin install humanize-korean@im-not-ai`) or
  to skip polishing this time. Never skip silently.
- **Protected spans must come out byte-identical:** frontmatter, headings, wikilinks, citation parens
  `(→ [[...]])`, inline code, tables, Mermaid fences and their captions, URLs. Check by script; if any
  differs, discard the polished version of that page. Strip any `<!-- HUMANIZE-SUMMARY` block the tool
  leaves behind.
- **Polish changes wording, never content:** facts, numbers, dates, as-of markers `(YYYY-MM 기준)`,
  verdict callouts and attributions stay as they were. The register and plain-writing rules in
  `docs/rules/wiki-content.md` §1.2–§1.3 still win over the tool's preferences (e.g. sourced claims
  keep their assertive ending; the first summary bullet stays standalone, with no link or citation).
- A polish pass alone changes no claim, so it does not bump `updated` (§4.3 of the content rules).
