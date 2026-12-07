# Content-Mode Rules — Wiki Authoring

> Module of the repo's operating rules, split out of `CLAUDE.md`.
> **Read this before creating or editing anything under `wiki/`.** It governs the librarian
> skills (`wiki-ingest` / `wiki-query` / `wiki-lint` / `wiki-delete` / `wiki-refresh` / `wiki-illustrate`) and any
> other change to wiki prose. The common rules in `CLAUDE.md` (language rule, core principles,
> docs/log.md, skill routing) always apply on top of this file.

---

## 1. Page authoring rules

Every page under `wiki/` follows this format. **Body text is Korean; structure and frontmatter keys are English.**

### Frontmatter (YAML)
```yaml
---
title: <page title, in Korean>
label: "<short Korean citation label>"     # source pages ONLY, e.g. "#7 메타 엔지니어 실전편"
type: entity | concept | source | analysis | overview
credibility: high | medium | low          # source pages ONLY — reliability of the source's claims (rubric below)
volatility: hot | warm | cold             # source pages ONLY — how often the underlying source changes (rubric below)
created: 2026-05-31
updated: 2026-05-31
sources: [source-slug-1, source-slug-2]   # source slugs this page relies on
aliases: [alt-name-1, alt-name-2]         # OPTIONAL, concepts/entities — alternate search names (see below)
tags: [<tag1>, <tag2>]                    # tags in Korean
---
```

**`credibility` (source pages only, required).** Grades how much a reader should trust the
source's factual claims — a signal `wiki-query` uses to weight one source over another when
sources disagree (a `high` source outweighs a `low` one). Judge it once at ingest:

- **high** — official documentation, specifications, or first-party / primary sources. (e.g. the Terraform and IBM pages.)
- **medium** — secondary explainer content whose load-bearing claims are corroborated by primary sources or by other wiki pages; identifiable practitioner talks or company blogs.
- **low** — sources with unverifiable authorship (`미상` / `불확인`), known caption / transcription errors on load-bearing facts, or primarily speculative / opinion framing without corroboration. Auto-generated captions raise error risk (§3) but do **not** by themselves force `low` — downgrade only when a material error was actually found, or attribution can't be confirmed *and* the claims aren't corroborated elsewhere.

`credibility` is graded from source quality, independent of `updated`; a metadata-only change to
it does not bump `updated` (§4.3).

**`volatility` (source pages only, required).** Grades how likely the underlying source is to
change after ingest — a signal the wiki-refresh skill uses to target re-checks. Judge it once at
ingest, from the source's nature, not its content:

- **cold** — a fixed snapshot: a published article, a YouTube talk, anything captured once and
  frozen at ingest time (e.g. `raw/youtube-*.md`).
- **hot** / **warm** — living official documentation that gets edited over time (e.g. the
  Terraform and IBM pages); `hot` for documentation revised frequently, `warm` for documentation
  that still changes but less often. When unsure between a fixed article and living docs, default
  to `cold` — only genuinely living documentation earns `hot`/`warm`.

Like `credibility`, `volatility` is metadata about the source, not its content; a metadata-only
change to it does not bump `updated` (§4.3).

**`aliases` (concepts / entities, optional).** A YAML list of alternate names for the page —
typically the English original term behind a Korean title (`title: 컨텍스트 엔지니어링` →
`aliases: [context engineering]`), or a common abbreviation. It records the original term that
the Korean-title rule in §4.4 otherwise hides, so a grep for the English name finds the page.
(`site/build.py` does not read the field — it was site-searchable only under Quartz.) Add one
whenever a page's subject is widely known under a second name; leave it off otherwise. Not a
citation surface — `[[...]]` links still target the slug.

### Body
- **`concepts/`, `entities/` and `analysis/` pages open straight into their first `## ` heading —
  there is no lead paragraph** (2026-08-03, phase-14). Each type has a required opening section
  instead; the templates live beside `source-page.md` in
  `.claude/skills/wiki-ingest/templates/` and §1.1 below lists the required headings.
  > **This reverses the phase-10 rule of 2026-08-02**, which mandated a three-or-four-sentence lead
  > paragraph and applied it to 39 pages. The lead and `## 한눈에 요약` said the same thing twice,
  > and the bullets do the job better. Do not restore the leads; `lint_wiki.py`'s
  > `check_page_structure` reports prose between the H1 and the first `## ` as an error.
- **The first bullet of the opening section is extracted, so it must read standalone.**
  `site/build.py` lifts it into section listings, Pagefind results and the page's
  `<meta description>`/`og:description`. It therefore carries **no citation paren and no wikilink**,
  states plainly what the subject is, and expands any jargon on the spot. `sources/` pages are
  unchanged: their `## 한 줄 요약` is what the extractor reads there. A page with neither an
  opening section nor a lead yields an empty summary and renders with no description anywhere.
- **Cross-links use wikilink syntax** `[[page-name]]` (compatible with Obsidian graph view).
- **Every body wikilink MUST carry a Korean alias** — without one, the raw English slug (`harness-engineering`) lands in the middle of Korean prose. The alias is:
  - for `sources/` pages → the target's frontmatter `label` (short, `#N` playlist prefix, no brackets/`$`/`|`);
  - for all other pages → the target's `title`, shortened deterministically: drop a leading `분석 — `, keep only the part before ` — ` / `: `, strip a trailing ` (...)`, keep only the part before ` / `. (e.g. `CLAUDE.md (컨텍스트 파일)` → `CLAUDE.md`.)
  - Inside markdown tables, escape the pipe: `[[page\|별칭]]`.
  - Match the trailing josa to the alias (받침 rules: 이/가, 을/를, 은/는, 과/와, 으로/로).
- When you first mention a new proper noun or concept, link it with `[[...]]` on the spot, and **if the target page doesn't exist, create at least a stub.** Never leave orphan links dangling.
- Every factual claim carries a **source reference**, e.g. `... (→ [[sources/article-foo|라벨]])`. Multiple citations are joined with `·` inside one paren — `(→ [[sources/a|라벨A]]·[[sources/b|라벨B]])` — never a comma plus repeated `→`. **A source page never cites itself**; on `sources/` pages, cite only *other* pages.
- Mark anything uncertain as an estimate. Never fabricate facts without a source.
- **Never write absolute local filesystem paths** (e.g. `/Users/...`) anywhere in a wiki page — the wiki is published to the web, and an absolute path leaks the operator's username and directory layout. Cite raw sources with the repo-relative form only: `raw: raw/<slug>.md`. (Found the hard way: 5 source pages shipped absolute paths and would have published them; fixed 2026-07-12.)
- **New page vs. edit heuristic:** create a **new page** only when the subject is a distinct entity or concept that other pages would link to with `[[...]]`. If the information is merely an attribute or update of an existing subject, **edit that existing page** instead. When in doubt, edit — page proliferation causes drift.
- **As-of dating for volatile claims:** this domain moves fast. Any time-sensitive claim (pricing, model names, tool capabilities, versions, market share) must carry an as-of marker in the text. Write it in Korean, exactly like this: `(2026-06 기준)`. A claim without a date cannot be judged stale later.

### 1.1 Required headings per page type

Reproduce these **verbatim**. Everything between them is free — pick H2 names that fit the
subject, and split with H3 whenever a section runs long (§1.2 rule 3).

| Type | Required, in this order | Notes |
|---|---|---|
| `concepts/` | `## 한눈에 요약` → 자유 H2 → `## 함께 읽기` | 요약은 불릿 3~5개 |
| `entities/` | `## 한눈에 요약` → 자유 H2 → `## 이 위키에서의 등장` → `## 함께 읽기` | 등장 절은 어떤 맥락에서 이 대상이 나오는지 |
| `analysis/` | `## 결론 먼저` → `## 비교표` → 자유 H2 → `## 함께 읽기` | 결론은 인용구(`> `) 한두 문장 |
| `sources/` | 아래 5개 헤딩 (2차 검증 결과는 페이지에 쓰지 않는다 — §1.5) | |

`## 함께 읽기` is the single name for the closing link section. The older `## 관련 문서`,
`## 같이 보기` and `## 연결` are retired — lint warns on them.

For `analysis/`, the extractor reads the `## 결론 먼저` blockquote instead of a bullet, so the
same standalone-readability rule applies to its first sentence.

### 1.2 쉽게 쓰기 규칙 (plain-writing rules)

The wiki exists to be browsed by other people. These are checkable, not matters of feel; lint
warns on 1, 3 (`check_page_structure`).

1. **문장 100자 이하.** Longer → split. Korean technical prose past ~100 chars stops parsing on
   first read.
2. **문단 4문장 이하.** A fifth sentence means a new paragraph or a new heading.
3. **H2 한 덩이 1,200자 이하.** Over that → introduce H3.
4. **전문용어 첫 등장 = 즉시 풀이.** Pattern: `가비지 컬렉션(garbage collection, 오래된 나쁜 코드를
   주기적으로 청소하는 것)`. First use only — repeat glosses are noise.
5. **3개 이상 비교·열거는 표로.** Prose enumerations of parallel items become a table. Keep tables
   to about five columns; move the overflow into H3 subsections rather than widening.
6. **주의·예외·논쟁은 blockquote 콜아웃(`> `)** — not an inline parenthesis buried mid-paragraph.
7. **핵심 용어는 굵게.** One or two per paragraph, not every noun.
8. **비유는 넣되 한 번만.** Repeating the same analogy three times reads as padding.

### 1.3 어투 — 남에게 설명하는 어투로

Write as if explaining the material to a person sitting next to you, not as if filing a record.
This is a register, **not an imitation of any particular blog**.

1. **종결어미를 섞는다.** `~이다` 일변도를 깨고 `~한다`·`~된다`·`~인 셈이다`·`~라고 보면 된다`를
   함께 쓴다. Monotone endings are most of what makes a page feel like a spec sheet.
2. **어려운 대목 바로 뒤에 쉬운 말로 다시 말한다.** "쉽게 말하면 …", "한마디로 …", "비유하자면 …",
   as a separate short sentence rather than a parenthesis.
3. **주의·예외는 연결어로 잇는다.** "다만 …", "물론 …", "반대로 …".
4. **독자가 걸릴 지점을 짚어 준다.** "여기서 헷갈리기 쉬운데 …", "여기까지만 알아도 충분하다".
5. **정의를 던지기 전에 왜 필요한지 한 문장.** One sentence of motivation turns a lookup into an
   explanation.

**Not adopted**, deliberately: 청유형 `~해보자` (works only where the reader follows a procedure —
concept pages have none), 수사 의문문, `여러분`, 이모지 헤딩 앵커.

**Register exception — `wiki/overview.md` only (2026-08-06).** The rest of this section assumes
해라체 (`~이다` / `~한다`), which is the register for every page under `wiki/`. `wiki/overview.md`
is the single exception: it is written in 존댓말 (`~습니다`) by the operator's decision, because it
is the first page a newcomer lands on and explains the repo to a stranger rather than filing a
record. **Do not "normalize" it back to 해라체**, and do not spread 존댓말 to any other page — a
mixed-register corpus is exactly what this carve-out is scoped to prevent. The rules that follow
(the two carve-outs, §1.2's checkable rules) still apply to overview; only the sentence endings differ.

**Two carve-outs — constraints, not taste:**

1. **인용이 붙은 사실 서술문은 단정형을 유지한다.** A sentence ending in
   `(→ [[sources/slug|#N 라벨]])` is a sourced claim. Softening it ("…인 것 같다", "…라고 보면
   된다") turns an attributed fact into the wiki's own hedge. Vary the *connective* prose around
   those sentences; leave the claim stating what the source stated.
2. **첫 요약 불릿(analysis 는 결론 문장)은 단정형을 유지한다.** It is what `extract_summary` lifts
   into search snippets and link previews, so it must read as a standalone definition out of
   context. Same class of constraint as the citation format (§4.2).

### 1.4 그림 — Mermaid diagrams on concept and entity pages (phase-18)

A page that explains an architecture, a flow or a hierarchy may carry a diagram. Diagrams are
**Mermaid fenced blocks inside the page**, never separate files; GitHub renders them in the
`wiki/*.md` preview and the site renders them in the browser (`site/build.py`, pinned CDN build).
`scripts/lint_wiki.py` `check_diagrams` enforces the form below; it never requires a diagram —
whether a page *needs* one is the librarian's call at ingest (`wiki-ingest` §4) or backfill
(`wiki-illustrate`).

**Form.** A fence followed by a caption:

````markdown
```mermaid
flowchart LR
  API[kube-apiserver] --> ETCD[(etcd)]
```
*그림 1. 컨트롤 플레인의 요청 흐름 (→ [[sources/kubernetes-components|#34 쿠버네티스 컴포넌트]])*
````

**Rules (lint-checked unless marked "judgement").**

1. **Placement.** Directly after the prose of the section it illustrates — prose first, diagram
   after. Never inside `## 한눈에 요약`.
2. **Caption required.** The line after the fence (one blank line allowed) is
   `*그림 N. <설명> (→ [[sources/<slug>|label]])*` — italic, numbered from 1 per page, with at
   least one `[[sources/…]]` citation in the §4.2 alias form. A diagram is a claim; an uncited
   diagram is an uncited claim.
3. **Labels reuse body terms** *(judgement)*. Every node label is a term the body already uses,
   in Korean where the body uses Korean. Do not draw a component or an arrow that the body — and
   its cited source — does not state.
4. **Cap.** At most **3** figures per page; 1 is the norm. Mermaid blocks and `/assets/` images
   count together and share the `그림 N` numbering.
5. **Allowed types** — the first line of the fence starts with one of `flowchart`,
   `sequenceDiagram`, `classDiagram`, `stateDiagram-v2`, `timeline`. Anything else fails lint, so
   a page never ships a block the pinned Mermaid build cannot render.
6. **Draw only when** *(judgement)* one of these holds **and a table would not do the job**:
   ≥3 components with relationships between them; a flow of ≥3 steps; a layered or containment
   hierarchy.
7. **Scope.** `concepts/` and `entities/` only (`type: concept | entity`). A diagram on a
   `source`, `analysis` or `overview` page fails lint.

**Official-documentation image exception.** A third-party image may be embedded only when the
ingested source is official documentation carrying an explicit licence (e.g. kubernetes.io,
CC BY 4.0). Store it at `wiki/assets/<page-slug>/<name>.png|svg` and reference it as
`![대체텍스트](/assets/<page-slug>/<name>.png)` followed by the same caption form plus origin and
licence: `*그림 N. … (출처: <URL>, CC BY 4.0) (→ [[sources/…|…]])*`. Lint fails an `/assets/`
image whose file is missing or whose caption carries no licence marker (`CC BY`, `CC0`, `Apache`,
`MIT`, `public domain`, `퍼블릭 도메인`). **Human gate:** the agent posts the candidate (URL, the
licence text as found on the page, what it shows) in chat and writes nothing under `wiki/assets/`
until the human approves. No general web image search — `wiki/` is public, and an unlicensed
copy is a copyright exposure.

### 1.5 Second-pass verification of ingested sources (2026-12-01)

A source the user hands over — a URL or a file in `raw/` — is **not presumed true**. Links can be
stale, wrong, mis-captioned or fabricated, and the wiki is public. So every ingest runs an
independent check before writing (`wiki-ingest` step 1.5):

- Verify the source itself (URL resolves to what it claims, author/date real) and every
  **load-bearing claim** — proper nouns, numbers, versions, dates, prices, quotes, capability claims —
  against a source **independent** of the one being ingested (official docs, specs, the primary
  source it quotes, a `credibility: high` wiki page). A copy of the same claim is not independent.
- Each claim is judged **확인 / 불일치 / 검증 불가**. Only 확인 claims are written as plain fact.
  불일치 is written as the source's claim plus a `> ` contradiction callout keeping both sides
  (core principle 4); 검증 불가 is marked as an unverified estimate.
- The results are **reported to the user in the terminal, never written to the wiki**
  (2026-12-07 — a per-claim verification list on every page hurt readability). Per source, the
  report gives the source check, every checked claim with its verdict and verifying URL, caption
  corrections, and the tally `확인 N / 불일치 N / 검증 불가 N`. Only the *outcome* reaches the page:
  plain fact for 확인, the `> ` callout for 불일치, the 미검증 marker for 검증 불가, and corrected names
  in prose. Do not add a `## 외부 검증` section; the legacy ones on pages from before 2026-12-07 are a
  separate cleanup.
- The verdict feeds `credibility` (§1): a 불일치 on a load-bearing claim means `low`. A source that
  is largely false is not written at all until the user decides.

### 1.6 Browser review gate before commit (2026-12-01)

An ingest is not committed until the user has looked at the **rendered** pages and approved them
(`wiki-ingest` step 4.7). The agent builds the site (`python3 site/build.py`), serves `site/dist/`
locally (`python3 -m http.server -d site/dist 8000`), opens the main new page in the user's browser,
posts the `localhost` URL of every created/changed page together with the full §1.5 verification report,
and waits. Requested fixes are applied and rebuilt in a loop until the user approves; only then do
the log line and the two commits (§3) happen. Like `wiki-refresh`'s gate (§5), this is a human gate:
a bare-URL "알아서 넣어" ingest automates everything up to it, not past it.

### Source summary page (`sources/`) — required template

Reproduce these headings **verbatim** — they are Korean by design, and the body under each is
Korean too. The canonical copy lives at `.claude/skills/wiki-ingest/templates/source-page.md`;
keep the two in sync.

```markdown
## 한 줄 요약
## 핵심 내용 (3~7 bullets)
## 주요 주장 / 데이터
## 기존 위키와의 연결
- 강화: which claim in [[...]] this supports
- 모순: conflicts with [[...]] — (how it conflicts)
- 신규: new [[...]] introduced here
## 출처 정보 (raw path, author, date, URL)
```

### Librarian-only sections — written, never deleted, never published

Two parts of the template above exist for the librarian and are **filtered out at render time**
by `site/build.py` (`strip_internal_sections`, blocklist in `site-code.md` §2.4):

| Not rendered | Why it still must be written |
|---|---|
| the whole `## 기존 위키와의 연결` section | `wiki-query` and `wiki-lint` read it to trace what a source reinforced, contradicted or created |
| the `- raw: raw/<slug>.md` bullet inside `## 출처 정보` | the raw↔wiki parity check in `lint_wiki.py` and every later re-read depend on it |

So: keep writing both exactly as the template says. **Never delete them from `wiki/` to "clean up
the site"** — the site already ignores them, and removing them breaks the skills that read them.
The rest of `## 출처 정보` (author, collection date, URL) *is* published.

---

## 2. index.md and the category pages (content-oriented catalog)

**`index.md` is a gateway, not a catalog** (2026-09-22, phase-20). It lists the **category pages**
under `wiki/categories/` (one per subject — what PKM jargon calls a MOC, Map of Content), one line
each, and nothing else. The per-page lines — a link plus a one-line Korean description — live in the
category page of that subject. **`index.md` itself is not published**: `site/build.py` skips it, so it
exists only for the librarian skills and lint. Reason: `index.md`
is the first file every skill reads, and a flat 131-line list charged every question the cost of
four unrelated subjects. This replaces the earlier "list every page in index.md" rule.

**Reading order for any query:** `index.md` → the category page of the relevant subject → the pages. That
is one extra read and it is the point — you skip the other subjects entirely.

**A category page** (`wiki/categories/<subject>.md`, `type: overview`, title `<주제> — 카테고리`) carries, in this order:

```markdown
# <주제>
> 한 줄 소개 — 이 주제가 무엇을 모아 둔 것인지
## 처음이라면 이 순서로   <- 입문 순서 3개, 각 줄에 "왜 이 순서인지" 한 마디
## 개념 / ## 엔티티 / ## 분석 / ## 출처   <- 해당 절이 비면 그 절을 쓰지 않는다
## 함께 보기          <- 이웃 카테고리나 경계에 걸친 페이지
```

Rules:
- **Every page belongs to at least one category.** A page listed nowhere is unreachable; lint fails on it.
- A page that genuinely straddles two subjects may be listed in both (e.g. `entities/mitchell-hashimoto`
  is in AI coding for the harness term and in infrastructure as a HashiCorp founder). Duplication is
  the exception, not the default.
- The one-line description is the same sentence the index used to carry: what it is, plus what makes
  the page worth opening.
- **`index.md` changes only when a subject is added or removed.** An ordinary ingest touches its category page.

**The lint coupling is load-bearing** (same class as the citation format, §4.2). `check_index_coverage`
accepts a page listed in `index.md` **or** in a category page that `index.md` links — it follows exactly
one hop, so a category page the index does not link covers nothing. `build_inbound_map` ignores
`categories/` pages as link sources and `check_orphans` skips the category pages themselves, because a
hub that links everything would otherwise make the orphan check always pass. The site reads the same
links to group every listing (`/concepts/`, `/entities/`, `/sources/`, `/analysis/`, `/tags/<tag>/`) by
category — there is no `category:` frontmatter; the category page **is** the membership record. Change the layout, change `scripts/lint_wiki.py` with it.

**Scaling criteria** (revisit when crossed):
- When `sources/` exceeds ~100 files, the flat listing inside a category page stops scaling — evaluate a hybrid
  search tool (e.g. `qmd`: BM25 + vector + LLM re-rank) instead of listing+grep.
- When a single category exceeds ~80 entries, split it by sub-theme (the AI-coding hub is the one to watch;
  it sat at 65 in 2026-09) rather than growing a second flat list.

---

## 3. Domain customization

> **Wiki charter (2026-07-19):** a growing personal knowledge base in the spirit of Karpathy's
> LLM-wiki experiment (https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f) — it
> absorbs whatever sources the user chooses to ingest and is **not limited to any playlist or
> medium**. Never describe the wiki itself as "a digest of the YouTube playlist" on wiki pages;
> the 25-video playlist was only the initial seed (2026-06-23), and non-playlist web documents
> have been ingested since 2026-07-18.
> **What the wiki *is* (2026-08-03):** accumulating and developing knowledge the user chose, and
> making it easy for anyone else to browse. That is the identity — **neither a topic nor a medium
> defines it.** Never write a wiki page, index line or site string that declares the wiki's
> central subject to be any particular topic.
> **Topics accumulated so far:** AI-agent coding (Claude Code, harness engineering) and
> infrastructure-as-code. These are topics the user picked, and the list grows — state them as
> what has been collected, never as what the wiki is about.
> **Focus within those topics:** comparing tool and workflow methodologies (the CLAUDE.md debate; building a harness up vs. slimming it down; single-tool vs. multi-model) and how practices shift over time.
> **Scope boundary (2026-07-12):** developer career strategy (resumes, job hunting, 이직/물경력) lives in the sibling `../career-llm-wiki` repo — the career pages this wiki once held were migrated there. When a new source is career-focused, tell the user it belongs in career-llm-wiki instead of ingesting it here.
> **Source types:** full YouTube transcripts (mostly Korean, some English) — `raw/youtube-<video_id>.md`; since 2026-07-18 also web articles / official docs saved as `raw/<slug>.md`.

**Every ingest ends with two commits, not one** (2026-08-06, phase-15). `raw/` is no longer part of
this repo — it is a nested private repo (`omottomo/llm-wiki-raw`) and the parent `.gitignore`
ignores it, because this repo is public and `raw/` holds other people's work. So after writing the
wiki pages:

```bash
git -C raw add . && git -C raw commit -m "..." && git -C raw push   # 원문 → 비공개 저장소
python3 scripts/lint_wiki.py --update-manifest                       # docs/raw-manifest.txt 갱신
git add wiki/ docs/ && git commit && git push                        # 요약본 → 공개 저장소
```

Both steps matter. Skip the push and the parent repo no longer backs the sources up, so a disk loss
takes them and the `raw/ ↔ wiki/sources/` parity rule becomes unverifiable. Skip
`--update-manifest` and lint reports the manifest as drifted (it is the only copy of the raw slug
list that CI can see). `git status` at the repo root does **not** show `raw/` — check it with
`git -C raw status`.

Domain-specific rules accumulated so far:

- Sources are auto-generated captions, so **speech-recognition errors are common** (e.g. "André Capaci" is really "Andrej Karpathy"). When a proper noun looks garbled, verify it via web search, write the corrected form in the page prose, and list the correction in the terminal verification report (§1.5) — no `## 외부 검증` section on the page.
- Channel attribution: if the channel or author cannot be confirmed, write `(불확인)` or `미상` on the page — never guess.
- This domain changes monthly. The as-of dating rule in §1 is mandatory, and lint should treat claims older than ~6 months as candidates for re-verification.

Adjust the `entities/` and `concepts/` taxonomy and the page templates to fit the domain, and record any changed rules in this file so the next session inherits them.

---

## 4. Conventions (tags, citations, dates, titles)

### 4.1 Controlled tag vocabulary

Tags are **Korean by default** (§1 frontmatter). Each concept gets **exactly one canonical
tag form** — no case variants (`Codex` vs `codex`), no script variants (Latin vs Korean for
the same referent), no spacing/hyphenation variants. When you add a tag, check it against the
merge table below before writing it; when you encounter an existing page with a non-canonical
variant, normalize it to the canonical form as part of whatever edit touches that page (do not
do a repo-wide sweep just for this — that is lint's job, not authoring's).

Audited variant pairs and their canonical form:

| Variant forms found in the corpus | Canonical tag |
|---|---|
| 하네스 / 하네스엔지니어링 | `하네스엔지니어링` |
| 클로드코드 / ClaudeCode / 클로드봇 | `클로드코드` |
| 클로드md / claude-md / CLAUDE-md | `클로드md` |
| 코덱스 / Codex | `코덱스` |
| 온디바이스AI / 엣지AI | `온디바이스AI` |
| MCP / mcp | `MCP` — 통용 한글형이 없는 두문자어. 개념 페이지 제목도 `MCP (Model Context Protocol)`. 대소문자 변형이라 lint 가 정규화만으로 잡으므로 `KNOWN_TAG_VARIANT_GROUPS` 에는 넣지 않는다 |

**Semantic consolidations (2026-07-19 lint).** Unlike the rows above (case/script/spacing
variants the deterministic linter catches by normalization), these are *semantic* near-duplicates
that the linter reports 0 hard collisions for. A lint pass merged them to the canonical form:

| Variant forms found in the corpus | Canonical tag |
|---|---|
| 역할변화 / 직업변화 / 개발자역할 / 개발자역할변화 | `개발자역할변화` (단 `개발자`·`일자리` 는 더 포괄적이라 유지) |
| API비용 / API비용절감 / 토큰비용 / 비용절감 | `비용절감` (단 `토큰관리` 는 관리 측면이라 별개) |
| 기초 / 기초역량 / 기초개념 | `기초개념` (단 `핵심개념` 은 "핵심"이라 별개) |
| 진화 / 진화서사 | `진화서사` |
| 적대적검증 / 적대적리뷰 | `적대적리뷰` (본문 헤더가 "적대적 리뷰(Adversarial Review)") |
| 워크플로우최적화 / 워크플로우 | `워크플로우` |
| 기업 / 조직 | `조직` — 엔티티 유형 태그. `AI기업` 은 하위 성격 태그라 병기 유지 |
| AI자동화 / 자동화 | `자동화` |
| 컨텍스트 / 컨텍스트엔지니어링 | `컨텍스트엔지니어링` (단 `컨텍스트부패`·`신선한컨텍스트` 는 별개 개념) |

의도적으로 병합하지 **않은** 근접쌍: `카파시`(인물) vs `카파시가이드라인`(그의 65줄 지침) — 지시 대상이
다른 별개 개념이다. 위 표는 문서(사람·에이전트)용 기록이며, 이 시맨틱 변형들을 결정적 linter 의
`KNOWN_TAG_VARIANT_GROUPS` 에 넣어 재도입을 자동 차단하는 것은 code-mode 후속 작업으로 남긴다
(정규화가 아닌 이름 매핑이라 스크립트 수정이 필요).

This table is not exhaustive — it records what a corpus audit found, not every tag that could
ever collide. When wiki-lint's tag-hygiene report flags a new variant pair, add it here.

### 4.2 Source citations use the wikilink-alias form, never a bare `#N`

Every in-body citation to a source must be a wikilink with an alias, per §1: `(→ [[sources/article-foo|라벨]])`. **Never write a bare `#7` or `#7번`** as a citation — `lint_wiki.py`
rejects it, and only the wikilink form is recognised by the citation-chip parser described
below. If you need to reference a source's
playlist number in prose, embed it inside the wikilink alias (the `label` frontmatter field
already carries this, e.g. `label: "#7 메타 엔지니어 실전편"`) rather than writing the hash mark
loose in a sentence.

**The citation format is load-bearing, not decorative** (2026-08-02, phase-10).
`site/build.py`'s `render_citations` parses `(→ [[sources/slug|#N 라벨]])` and collapses it into
a numbered superscript chip, taking the chip's number from the `#N` prefix of the label and its
tooltip from the whole label; a group holding only `sources/` links loses its `(→ … )` wrapper
entirely. Consequences for authoring: a citation written in any other shape (a different arrow, a
comma instead of `·`, a label with no `#N`) is not recognised as a citation and renders as raw
text in the middle of the sentence — the parser degrades quietly, it does not error. Deviating
from §1's citation form is therefore a rendering bug, not a style preference. This coupling runs
the same way as `KNOWN_TAG_VARIANT_GROUPS` (§4.1): the convention lives here, the parser mirrors
it — edit one, edit the other.

### 4.3 Bump `updated` only when content changes

The frontmatter `updated` date (§1) reflects the last time the page's **claims, structure, or
sources** changed — not the last time it was touched. A formatting-only pass (fixing a wikilink
alias, normalizing a tag per §4.1, correcting a typo) leaves `updated` as-is. If you're unsure
whether an edit counts as content, ask: would a reader who last read this page need to re-read
it to stay current? If no, don't bump the date.

**This rule applies retroactively, and it is not cosmetic.** It was written 2026-07-13, after
the readability pass that bumped 21 pages for what was purely alias/tag/josa formatting; those
dates were restored to their pre-pass values on 2026-07-17. The reason to care: `updated` is
what the site actually sorts by — the 최근 갱신순 toggle on every listing reads it
(`data-updated` in `site/build.py`). A formatting bump does not just break a convention, it
pushes genuinely-updated pages down that order. When you find a past
bump that no content change justifies, restore the previous value from git rather than leaving
it — but confirm it is formatting-only by comparing the prose with every wikilink and citation
paren stripped, because an alias-level diff looks like a content diff and is not.

### 4.4 Frontmatter titles must be Korean, with a proper-noun exception for entities

`sources/` and `concepts/` page titles must contain Hangul — the title is not required to be
*entirely* Korean (a page can still name a Latin proper noun, e.g. `CLAUDE.md (컨텍스트 파일)`),
but at least one Hangul character must be present. `entities/` pages may use a Latin proper noun
as the title with no Hangul requirement (e.g. `Claude Code`, `Codex (OpenAI)`) — the entity
*is* the proper noun, and forcing a Korean gloss into the title would be awkward where the
industry itself uses the Latin name. This does not relax the body-text language rule in
`CLAUDE.md` — only the frontmatter `title` field gets this exception, and only for entities.

---

## 5. Refresh workflow (wiki-refresh)

Governs `wiki-refresh`, the skill that re-checks `hot`/`warm` sources (§1 `volatility`) for
drift and updates the wiki only after the human confirms. `cold` sources are out of scope —
they are frozen snapshots by design.

**New-capture naming.** `raw/` is immutable (CLAUDE.md core principle 1) — a refresh never
edits the original `raw/<slug>.md`. When a re-fetch turns up a *material* (non-cosmetic) change,
save the fresh fetch as a new file `raw/<slug>-<YYYY-MM-DD>.md` (original slug + refresh date,
ISO). Cosmetic-only changes (wording/formatting with no factual delta) need no new capture.

**Refresh history.** Every refresh check, whatever its outcome, is recorded on the source page
`wiki/sources/<slug>.md` under a `## 최신화 이력` section (create it after `## 출처 정보` if
absent), one line per check: date, classification (cosmetic/additive/contradictory), and the new
raw slug if one was created. When a new capture is added, also append its slug to the source
page's frontmatter `sources:` list (§1) and bump `updated` — a material capture is real content,
not metadata, so the §4.3 metadata-only exemption does not apply.

**Contradictions.** Handled exactly like ingest (§1 `기존 위키와의 연결` / 모순): keep both the
old and new claim, flag the contradiction explicitly on the affected page(s) — never silently
overwrite (CLAUDE.md core principle 4).

**Human gate.** No wiki page is edited, and no new raw file is saved, until the human has seen
the diff classification and confirmed. This mirrors `wiki-delete`'s confirm-before-mutate
discipline — refresh mutates less destructively, but the same one-way-door caution applies to
any content change on a page the human may already be relying on.
