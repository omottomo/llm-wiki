---
name: wiki-ingest
description: "Ingest a new source document (article, paper, note, image, data) into the wiki. Use whenever the user drops a source into raw/ and says \"흡수해 / 정리해 / 위키에 넣어 / ingest / 이거 읽고 반영해\", or sends a message starting with \"wiki-ingest <URL>\" (no leading slash — e.g. \"wiki-ingest https://example.com/123\"). For URL commands, fetch the page, save to raw/ as .md, then process as a normal ingest. Use this in any situation where you must not merely summarize a source but also update existing wiki pages and maintain cross-links."
---

# Wiki Ingest

> **CLAUDE.md** — Read this file first and follow its rules for all wiki content.
> **Rules module: `docs/rules/wiki-content.md`** — Read this too; it holds the page authoring / index / domain rules for all wiki content.

Read a new source → extract → **integrate it into the existing wiki**.
This is not a plain summary. The point is to **weave** the new information into what already exists so the whole wiki gets one step richer. A single source typically touches 10–15 pages — but touching a page means grepping to the relevant slice and editing it, not reading the page end to end.

> **All wiki content you write must be in Korean.** See CLAUDE.md LANGUAGE RULE.

## Procedure

### 0. Detect input type
- If the user sends a message starting with "wiki-ingest <URL>" (no leading slash):
  1. **Detect platform**: YouTube video URL → use `youtube-transcript-api` (see YouTube handling note below). All other URLs → fetch the page's full readable text (see `references/content-extraction-techniques.md`).
  2. Derive a slug from the URL: `tistory-1709`, `arxiv-2401-00001`, `devto-how-to-xxx`, `youtube-wr4nCMUy1dk`
  3. Save content to `raw/<slug>.md` — **this becomes the immutable source**
  4. **Bare URL = "그냥 알아서 넣어"**: If the user sends only `wiki-ingest <URL>` with no further instructions, skip step 2 (surfacing key points) — the user explicitly wants full automation. Automation does **not** skip step 1.5 (second-pass verification) or step 4.7 (browser review gate); both still run.
  5. Proceed with step 1 treating `raw/<slug>.md` as the source file
- If the user puts a file in `raw/` and asks to ingest → skip to step 1

> For non-YouTube URLs, see `references/content-extraction-techniques.md` for which extraction method to pick per page type and how to avoid a truncated capture.

### YouTube handling (important — do not use browser for video pages)
Video pages (youtube.com, youtu.be) have no accessible text in the DOM. **Never** try to extract content from a YouTube video URL with a page fetch or a browser tool — the player is opaque and interactive elements yield no transcript.

**Use `youtube-transcript-api`:**
```bash
python3 -m youtube_transcript_api <video_id> --languages ko 2>/dev/null
# e.g. video_id = wr4nCMUy1dk from https://youtu.be/wr4nCMUy1dk
# --languages en for English. Returns: [{"start": 0.033, "duration": 2.669, "text": "..."}, ...]
# One-time install: python3 -m pip install youtube-transcript-api
```

> **Why not yt-dlp?** `yt-dlp --write-auto-sub` fails with `Sign in to confirm you're not a bot` on public videos. `youtube-transcript-api` works without auth.
>
> **Video ID extraction:** The video ID is the 11-character string between `youtu.be/` (or after `v=`) and any `?`. For `https://youtu.be/HDjiNGvaurw?si=...`, the ID is `HDjiNGvaurw`.
>
> **Fallback behavior:** If `--languages ko` fails with `No transcripts were found for any of the requested language codes`, call again with `--languages en`. There is NO automatic fallback — you must retry explicitly.
>
> **Output format:** Returns a JSON list of segment objects `{"start": float, "duration": float, "text": str}`. Join `text` fields with newlines (in time order) to produce the raw transcript body.
>
> See `references/youtube-transcript-handling.md` for segment format, joining strategy, slug conventions, channel attribution pitfalls, and what to capture in raw/.

Join segment texts with newlines (in time order) to produce a plain-text body before saving to `raw/<slug>.md`. Use slug format `youtube-<video_id>`.

### 1. Understand the source
- Read the target file in `raw/` in full (if markdown with inline images, read text first then open referenced images from `raw/assets/` separately).
- Capture source metadata: author, date, URL, raw path.
- Judge `credibility` (high|medium|low) per the rubric in `docs/rules/wiki-content.md` §1 — record it in the source page frontmatter (step 4.1).
- If the source is **official documentation with an explicit licence** (e.g. kubernetes.io, CC BY 4.0), note any diagram URLs and the licence text as found on the page — candidates for the official-image exception in `docs/rules/wiki-content.md` §1.4. Do not download anything yet.

### 1.5 Second-pass verification (2차 검증 — mandatory)
A source the user hands over is **not presumed true** — a link can be outdated, wrong, mis-captioned or
plain fabricated. Before anything is written to `wiki/`, verify it independently
(rules: `docs/rules/wiki-content.md` §1.5).
1. **The source itself.** Confirm the URL resolves to what it claims to be, and that the author / channel /
   publication date are real. Attribution that cannot be confirmed is `미상` / `(불확인)` — never guessed.
2. **Pick the load-bearing claims** — every claim the wiki pages will state as fact: proper nouns, numbers,
   versions, dates, prices, quoted statements, "X does Y" capability claims. Not every sentence; the ones a
   reader would act on or cite.
3. **Check each against a source independent of the one being ingested** — official docs, specifications,
   the primary source it quotes, or an existing `credibility: high` wiki page. Use web search / fetch.
   Another article that merely repeats the same claim is not independent.
4. **Classify** each claim:

   | 판정 | Meaning | How it goes into the wiki |
   |---|---|---|
   | 확인 | An independent source agrees | Write it as fact, citing the source page as usual |
   | 불일치 | An independent source says otherwise | Do **not** write the source's version as fact. Write it as "이 소스는 …라고 주장" with a `> ` 콜아웃 flagging the contradiction, recording both sides (core principle 4) |
   | 검증 불가 | No independent source found either way | Write it marked as an estimate / 미검증 claim of this source |

5. **Report the result in the terminal, not on the page** (`docs/rules/wiki-content.md` §1.5). Per source:
   the source check, one line per checked claim (claim — 판정 — verifying URL), caption corrections, and the
   tally. Keep the working notes outside the repo (e.g. a scratch file) until the report is posted.
   **Never write a `## 외부 검증` section** — only the outcome (fact / `> ` 불일치 callout / 미검증 marker /
   corrected names) goes into the wiki.
6. **Feed it into `credibility`.** A 불일치 on a load-bearing claim, or an unconfirmable author with mostly
   unverifiable claims, means `low`. If the source turns out to be largely false, or the URL is not what the
   user said it was, **stop and tell the user before writing any page** — ask whether to ingest it as a
   flagged `low` source or drop it.
7. Post the full report at step 4.7 and repeat the tally at step 6 (확인 N / 불일치 N / 검증 불가 N), listing every 불일치.

### 2. Surface the key points with the user (optional but recommended)
- Briefly tell the user 3–5 key takeaways and lightly agree on what to emphasize. Communicate in Korean.
- If the user says "그냥 알아서 넣어," proceed directly.

### 3. Reconcile with the existing wiki (most important)
Read `wiki/index.md` (the subject gateway) and then the category page of this source's subject — `wiki/categories/<subject>.md` — to find pages related to this source. For each candidate page, locate the section you need with a `grep` for the claim, heading, or existing `[[...]]` link, and read only that slice plus enough surrounding context to edit it correctly — don't open the whole page. Reserve whole-page reads for pages that genuinely need restructuring (e.g. splitting a section, reorganizing headings). For each key claim, decide:
- **강화 (supports)**: Does it back an existing claim? → add it as supporting evidence on that page.
- **모순 (contradicts)**: Does it conflict with an existing claim? → keep both and flag the contradiction explicitly (never delete).
- **신규 (new)**: Is it a person/concept/topic appearing for the first time? → create a new page (or stub).

### 4. Write (follow the page rules in docs/rules/wiki-content.md)
Do these in order:
1. Write the source summary page at `wiki/sources/<slug>.md` (use `templates/source-page.md` in this skill — the canonical form of the template in `docs/rules/wiki-content.md` — **in Korean**).
2. Update relevant `entities/`·`concepts/` pages — add new facts, connect with `[[...|한글 별칭]]` wikilinks (every body link carries a Korean alias; cite sources as `(→ [[sources/<slug>|label]])`, multiple joined with `·` — format rules in `docs/rules/wiki-content.md` §1), flag contradictions.
   Every page you create or restructure follows its own template in this skill's `templates/`: `concept-page.md`, `entity-page.md`, `analysis-page.md` (required headings and the plain-writing / voice rules: `docs/rules/wiki-content.md` §1.1–§1.3). **No lead paragraph** — a page opens on its first `## ` heading, and its first summary bullet is what the site extracts, so that bullet carries no citation and no wikilink.

   **Diagrams (`docs/rules/wiki-content.md` §1.4).** When a `concepts/` or `entities/` page you create or update meets one of the draw criteria — ≥3 components with relationships, a flow of ≥3 steps, a layered/containment hierarchy — and a table would not do the job, add one Mermaid fence directly after the prose of that section with a caption `*그림 N. … (→ [[sources/<slug>|label]])*`. Labels are the body's own Korean terms; draw no component or arrow the body does not state. At most 3 per page; never inside `## 한눈에 요약`. If §1 noted an official-image candidate, post the URL, licence text and what it shows in chat and wait for approval before writing anything under `wiki/assets/`.
3. For every newly mentioned proper noun/concept, create at least a stub so no orphan links remain — a stub still uses its template.
4. If the source shifts the big picture, update `wiki/overview.md`.
5. **Reflect new/changed pages in the subject's category page** — `wiki/categories/<subject>.md` (`docs/rules/wiki-content.md` §2).
   Add one line per new page under that category page's `## 개념` / `## 엔티티` / `## 분석` / `## 출처` section, in the
   same `- [[key|별칭]] — 한 줄 설명` form the section already uses, and put new sources at the end of `## 출처`
   so the `#N` order stays the ingest order. Bump the category page's `updated`.
   - **Existing subject → touch only that category page.** `wiki/index.md` does not change.
   - **New subject** (the source starts a topic no category covers) → create `wiki/categories/<subject>.md` from the shape in
     `docs/rules/wiki-content.md` §2, then add one gateway line for it to `wiki/index.md`. A category page the index does
     not link covers nothing — lint fails the pages listed in it.
   - A page that straddles two subjects may be listed in both; do that only when it genuinely belongs to both.
6. **Polish, then lint.** First run the Korean polish pass required by `CLAUDE.md` §5 on every page
   you created or substantially rewrote (protected spans byte-identical; revert any page where they differ).
   Then **run `python3 scripts/lint_wiki.py` before committing.** It exits non-zero on a missing required heading or a
   leftover lead paragraph on any page you touched, and prints readability warnings (over-long sentence, H2 over
   1,200 chars) that do not affect the exit code but are worth fixing while the page is still open.
7. **Browser review gate (human-gated — `docs/rules/wiki-content.md` §1.6).** Nothing is committed until the
   user has looked at the rendered pages in a browser and approved them.
   1. Build and serve the site locally (run the server in the background so the session keeps going):
      ```bash
      python3 site/build.py && python3 -m http.server -d site/dist 8000
      ```
      `build.py` must exit 0 (it fails on any broken internal link). If port 8000 is taken, use the next free one.
   2. Open the main new page in the user's browser — `xdg-open` (on WSL, `wslview` or `explorer.exe` when
      available) with `http://localhost:8000/sources/<slug>/`. If no browser can be opened from this
      environment (e.g. a remote/Slack session), skip the open but still give the URLs.
   3. Post, in Korean, the list of every page created or changed as clickable `http://localhost:8000/...`
      URLs (path = the page's `wiki/` path without `.md`, with a trailing slash), plus the step 1.5
      verification report (per source: claims, verdicts, URLs, tally) with every 불일치 first, so the user
      knows what to look at. Then **stop and wait**.
   4. If the user asks for changes, apply them, re-run `lint_wiki.py` and `build.py`, and ask again. Repeat
      until the user approves ("좋아 / 승인 / OK / 커밋해").
   5. After approval, stop the local server, then continue to step 4.8. If the user rejects the ingest
      outright, leave the edits uncommitted and ask whether to revert them.
8. Append one line to `docs/log.md`: `## [date] ingest | 자료 제목 — sources/xxx + concepts/yyy + concepts/zzz 갱신`
9. Commit, one per ingest, in the shape `docs/rules/git.md` sets (English title, Korean body from `.claude/git-message-template.md`, `Task: <slug>` trailer); title `ingest: <slug> — <summary>`.

> **Branch: `wiki-ingest`, always.** Never name a branch after the source (`ingest/youtube-<id>` is banned).
> Start from the latest default branch (`git checkout -B wiki-ingest origin/main`); if a `wiki-ingest` PR is
> already open, add this ingest's commit to that same branch and let the PR grow instead of opening a second
> one. `main` is protected, so the ingest lands through a PR. *Why:* every ingest touches a category page under `wiki/categories/` and
> `docs/log.md`, so per-source branches stack on each other and conflict the moment `main` moves — PRs #3 and
> #4 had to be collapsed into #5 for exactly this reason (2026-08-09).

> Example: `## [2026-06-05] ingest | 이영희 '이직 플랜 & 경력 기술서 전략' — sources/youtube-aOVxvjLOcQE + concepts/이직플랜 + concepts/면접경험데이터 생성, concepts/경력기술서 + overview + index 갱신`
> The slug-rich format (vs generic "N개 갱신") keeps the log greppable by page.

### 5. Commit both repos
`raw/` is a nested **private** repo — the parent (public) repo ignores it, so one commit is not
enough. See `docs/rules/wiki-content.md` §3 for the why.
```bash
git -C raw add . && git -C raw commit -m "..." && git -C raw push
python3 scripts/lint_wiki.py --update-manifest
```
Then commit `wiki/` and `docs/raw-manifest.txt` in the parent repo as usual.

### 6. Report
Briefly tell the user (in Korean) what you created/changed (page list) and especially **any contradictions found or new connections formed.**

## Notes
- Never modify `raw/`.
- Never skip step 1.5 or step 4.7, even for a bare-URL ingest or a batch — they are the two quality gates.
  In a batch, verify each source separately but run one browser review over all of them before the commit.
- Never fabricate facts without a source. If uncertain, say so.
- If asked to ingest several sources at once, repeat the procedure per source, but consolidate shared pages once at the end.
- If the source references another source worth reading later (but not now), add it to `docs/backlog.md` — the ingest backlog — rather than ingesting it inline. `docs/backlog.md` is a candidate queue, never citable as factual evidence.
