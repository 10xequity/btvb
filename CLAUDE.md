<!-- CLAUDE.md · v0.50.4 · 2026-12-24 · trimmed again (context tune-up): repetition cut, every rule kept; inherited-claims table in docs/VERIFY-LOG.md -->

# CLAUDE.md — Boomtown Athletics website (`btvb`)

**Version** v0.50.4 · **Created** 2026-08-06 · **Updated** 2026-12-24 · **Status** Active
**Supersedes** v0.50.3 (same rules, repetition cut) and the old chat `EXEC-PROMPT` workflow (you have the repo now).
**Companion** `~/.claude/CLAUDE.md` holds the operating stance. This file is repo rules only. Read it fully before touching anything.

- **"Denver, Colorado's Official Volleyball Company" is TRUE (owner-confirmed 2026-12-08). Keep it in the home page `<title>` and the banner; never remove or question it.**

---

## 1. The one rule that matters most: verify, don't inherit

**Six releases running, a documented "fact" here was wrong** (15 rows in `docs/VERIFY-LOG.md`).

You are in a real checkout. **Check the file. Never restate a prior document's claim as fact without re-running the check.** Record a new catch in `docs/VERIFY-LOG.md` and in the release handoff.

Corollary: **check the tooling before accepting a constraint** ("the sandbox can't read the sheet" stood for three releases and was never true).

Corollary: **for visual symptoms, screenshot before theorising.**

## 2. What this is

Static marketing site for Boomtown Athletics (Denver volleyball: tournaments, women's/men's/co-ed leagues, training, nightly drop-in). The job: convert visitors into registrations and mailing-list signups, and rank locally.

- **Plain HTML/CSS/JS. No framework, build step or package.json.**
- **Each page inlines its own CSS and JS** (no shared stylesheet; the CSS is *copy-pasted* into each page). **A cascade fix must be applied to every copy, and a rule can sit inert on a page lacking the matching markup.** `grep` before assuming a rule is or isn't present.
- **Host:** GitHub Pages (`10xequity.github.io/btvb`), `CNAME` → `www.boomtownathletics.com`, behind Cloudflare (DNS + CDN). `www` is canonical.
- **URLs include `.html`** (GitHub Pages does not rewrite extensionless URLs): internal links, canonicals, OG tags and JSON-LD self-URLs all carry it.
- **`box-sizing:border-box` is global**: inherited padding can floor a box above its declared width/height (the v0.26.0 reel badge bug).

Pages: **12 indexable** (the original 11 plus `queens-club.html`, opened to search in v0.31.0 with canonical, metadata, `robots.txt` and `sitemap.xml` entries), plus `library.html` (noindex, unlinked, internal photo reference) and `404.html`.

`[FACT]` **`queens-club.html` is indexable but its body is ~25 words.** Metadata is complete, content is not: it will not rank until real copy exists, and its "you have been invited" framing reads oddly from search. Flagged to the owner in v0.31.0, not silently rewritten.

## 3. Workflow

```bash
bash scripts/validate.sh     # 77 checks. Run before every commit. Exit 0 = safe.
```

**Requires `python3` and `node` on PATH.** `[FACT]` The script calls `python3` at five points with **no `command -v` guard** (its `node` calls skip gracefully), so a missing Python reports spurious `FAIL`s (first Windows run: 37 spurious failures). On a wall of failures run `python3 --version` **before** believing any; on Windows `python3` may be a Microsoft Store stub ahead of the real one.

1. Work in the checkout on a branch: `git switch -c vX.Y.Z-<topic>`
2. Make the change **in every affected copy** of the CSS/JS (see §2).
3. Bump the line-1 version comment on **every** file you edited (§4).
4. `bash scripts/validate.sh` — must be 0 failures.
5. Commit with a message saying what was wrong, not just what changed.
6. **Do not push to `main` without the owner saying so in this session.** Open a PR or hand over the branch (pushing is a one-way door on a live site).
7. Update `README.md` ("What's new") and prepend to `design.md` (append-only; corrections go in the newest entry).

**No zip.** Commit real files.

## 4. Version header rule — read this before editing near the top of a file

Exactly **one** version comment per page, on **line 1**, immediately after `<!DOCTYPE html>`:

```html
<!DOCTYPE html><!-- v0.28.0 · 2026-08-06 · short summary of what changed -->
```

Bump it on every file you edit. Two traps that have bitten: a comment may share its line with `<html lang="en">` (8 of 11 pages), so **comment surgery must be comment-scoped, never line-based** (a line delete destroys the document); and a comment body can contain `>` (e.g. `onerror -> local fallback`), so `[^>]*` terminates early: use a tempered `(?:(?!-->)[\s\S])*?`.

Per-page version comments drift; read them with `grep -m1 -o '<!--[^>]*-->' *.html`, never a list in this file.

## 5. Frozen constants — do not change without asking

| Thing | Value |
|---|---|
| Meta Pixel ID | `120232615176120623` — on **11** pages (the original 11 indexable ones); `queens-club.html` was **deliberately left untracked** (owner asked for search metadata, not analytics). `validate.sh` check 7 expects exactly 11. |
| Liability waiver URL | `https://forms.gle/4vAwn3prUqkBDKqVA` — the form titled "BOOMTOWN LIABLITY WAIVER" (sic). On `facility-rules.html`, `mens-league.html`, `tournaments.html`. |
| Drop-in digital sign-in URL | `https://forms.gle/vwEY2aC4SA9SrZPQA` — "Boomtown Sports Drop-In Digital Sign-In"; asks whether you've read the waiver and links to it. On `index.html` (drop-in card) and `drop-in.html`. (Docs through v0.34.4 wrongly called it the waiver.) |
| Sheet publish token | `https://docs.google.com/spreadsheets/d/e/2PACX-1vRH7LfAZ_IHxc3cntV3yGVJtFa5vlCADbHrcq_Mc-yKj-EEt4X2pXrlpWgPH18eZPvoLA19NvHwPpds/pub?gid=<GID>&single=true&output=csv` |
| Raw sheet ID (Drive MCP) | `1UFsYrtD1pf27f6D0m3O45oA3MUtfG2wiV9x1zyl-H4w` |
| GIDs (the only two in the repo) | Events `2097603747` · Partners `454802271`. Both league pages read **Events** filtered by `division` (WomensLeagues `1645496886` / MensLeagues `1824462476` unused since v0.36.0). |
| Behold feed | `feeds.behold.so/JgI7koDkWULorgLXnzkz` |
| Behold image host | **`behold.pictures`** (not `hop.behold.pictures`) |
| CNAME | `www.boomtownathletics.com` |
| robots.txt exclusions | `/queens-club-schedule` only (`/library` removed v0.47.0, relies on its `noindex`; `/queens-club` removed v0.31.0) |

The sheet's `Leagues`, `Tournaments`, `WomensLeagues` and `MensLeagues` tabs are **legacy, consumed by nothing** (since v0.36.0). `womens-league.html` and `mens-league.html` read the **Events** tab, keep `type=League` rows, and match `division` by token (womens/women, mens/men; "Womens & Mens" lands on both, "coed" on neither). A blank or rolling/on-going `start_date` renders **Rolling**; other text renders as typed; a non-URL `registration_link` renders as typed (blank → "Coming soon"). A row with unreadable dates stays visible; set `status` to `past` to retire it.

## 6. The three invariants that have caused live bugs

### 6a. Renderers are `textContent`-only
Every table cell is built with `document.createElement` + `textContent`; `innerHTML` appears only as `MOUNT.innerHTML=""` and one static skeleton `<span>`. **Never build row or feed data with `innerHTML`.** Register links are gated on `/^https?:\/\//i`, so a pasted `javascript:` URL cannot become an anchor. `esc()` was removed as dead in v0.27.0: **do not re-add it as "safety."**

### 6b. `.ig-card` children must set all four inset sides
`.ig-card span` sets `inset:auto 0 0 0` and `padding:24px 11px 10px`; a higher-specificity child rule setting only `top`/`left` **inherits `right:0;bottom:0`** (and the padding) and stretches across the tile (the v0.26.0 yellow-tile bug).
Known-good on `index.html`: `.t` → `inset:9px auto auto 9px`; `.pl` → `inset:9px 9px auto auto;padding:0`.
`[FACT]` The IG grid markup and Behold fetch exist on **`index.html` only**; other pages carry an inert partial CSS copy. `validate.sh` check 6 enforces the rule.

### 6c. Never retype a `start_date` cell in the sheet
The parser is `/^\d{4}-\d{1,2}-\d{1,2}$/`, so **`2026-8-25` is already valid; do not "normalise" it.** The cells are text; retyping invites Sheets to coerce them to dates, the published CSV then emits `8/25/2026`, which fails the test and prints raw. If a date must change, set the column to **Plain text first.**

| CSV value | passes `_isISO` | renders as |
|---|---|---|
| `2026-8-25` | yes | Tuesday, August 25, 2026 |
| `2026-08-25` | yes | Tuesday, August 25, 2026 |
| `8/25/2026` | **no** | `8/25/2026` (raw) |
| `2026-08-25T00:00:00` | **no** | raw string |

## 7. Data layer

League CSV schema — **do not alter**:
`type, title, division, format, day, start_date, end_date, time, location, registration_link, status, notes`

The renderer parses **by header name** (column order is free) and renders **League · Day · Format · Time · Date · Register**. Guards: the header must contain `title` + `start_date` or it falls back to sample rows; a stray leading `type`/`League`/`Tournament`/`Event` value is dropped; a non-ISO `end_date` is ignored. No warning banner in any mode, only an invisible `console.warn` on fetch failure.

**Reading the sheet:** use the **Google Drive MCP** (`read_file_content` on the sheet ID): all 7 tabs, **read-only** (sheet fixes are always owner-side). A plain HTTP fetch of `docs.google.com` is blocked by robots; the MCP is not. It reads the *source sheet*, not the *published-CSV cache* the browser fetches, so publish latency is browser-verifiable only.

## 8. Available tooling — check before declaring something impossible

- `git` (full checkout) · **Google Drive MCP** (reads the sheet, read-only) · **Cloudflare MCP** (`workers_list`, `workers_get_worker_code`) · `node` v22 (`--check`, scratch scripts; no dependencies).
- **Chrome MCP** — live-site inspection (network codes, console, DOM geometry, injected-CSS trials); how you check a *visual* claim.

Known egress blocks: `clearbit.com`, `wixstatic.com`, Google, Behold. Don't retry them.

## 9. Out of scope — do not touch

- **`boomtown-api` Cloudflare Worker** — backend of the *separate* members platform (`10xequity/btplatform`). **Not a proxy.** Owner decision: out of scope.
- **`cobo-ig-feed` Worker** — Behold proxy for a partner facility. Unrelated.
- **`boomtownvb.com`** — owner-owned. `[FACT]` The 301 to `boomtownathletics.com` is **already live** (verified 2026-08-06; old docs said "deferred"). Nothing to do; don't re-open it.

## 10. Companion docs

| File | What it is |
|---|---|
| `docs/DESIGN-SYSTEM_v0.28.0_2026-08-06.md` | Extracted tokens (colours, type, spacing, components). Read before any visual change. |
| `docs/ASSET-LIBRARY_v0.28.0_2026-08-06.md` | Every image, size, and pages using it. Read before adding or deleting an image. |
| `docs/HANDOFF_v0.28.0_2026-08-06.md` | State at the chat→Claude Code transfer, and the open work. |
| `docs/HANDOFF_ARCHIVE_pre-v0.28.0.md` | Old root `HANDOFF.md`. **Historical, not current state.** |
| `design.md` | Append-only decision log + changelog. Current through 0.28.0. |
| `README.md` | Ships to the repo root; carries the "What's new" section. |
