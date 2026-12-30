---
name: aa-book
description: 'Book acquisition helper. Search Many Copies and Libgen (Anna''s Archive is down since 2026-12-16), download with resumable curl, convert epub to Markdown/PDF, transfer to NAS, and ingest into the docs brain. Use when: (1) user asks to find/download a book, (2) user asks for Anna''s Archive, Many Copies or Libgen search, (3) user needs a book file staged for downstream ingest. Triggers: "find book", "download book", "search anna", "manycopies", "aa-book", "grab the books".'
metadata: {"moltbot":{"requires":{"bins":["aa-book","agent-browser","secrets"]}}}
---

# aa-book: book acquisition → NAS

Workflow: search → download → optional convert → NAS transfer → (optionally) docs-brain ingest.

**2026-12-27 status: Anna's Archive shut down.** Its official mirrors (annas-archive.gl/.pk/.gd) serve the 16 Dec 2026 farewell notice and search/torrents are offline. The fork welib.org sits behind a Cloudflare Turnstile checkbox; don't use agent-browser there. **Many Copies and Libgen are the working routes** — use the routes below; `aa-book download`'s Anna's Archive partner flow is likely dead.

The binary lives at `~/Code/joelhooks/aa-download/bin/aa-book`, symlinked into `~/.local/bin/aa-book`. If `aa-book` isn't on PATH, use the repo path — don't hunt.

## Quick Reference

```bash
# Search
aa-book search "designing data intensive applications"
aa-book search "clean architecture" pdf    # PDFs only

# Download
aa-book download <md5>
aa-book download <md5> /Users/joel/clawd/data/pdf-brain/incoming
aa-book download <md5> /Users/joel/clawd/data/pdf-brain/incoming --keep-local

# Check status & quota
aa-book status
aa-book login
aa-book mirrors      # probe/refresh mirror list when things act dead

# Many Copies search + direct download (works 2026-12-30, no login)
KEY='libgenrs:nonfiction:149946'
curl -sG https://manycopies.org/find \
  --data-urlencode group=books --data-urlencode 'q=garden lighting' --data-urlencode offset=0
ENC=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=""))' "$KEY")
curl -fL -C - -o book.djvu "https://manycopies.org/download/$ENC"

# Libgen direct (works 2026-12-27 while Anna's Archive is down)
UA='Mozilla/5.0 (X11; Linux x86_64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/126.0 Safari/537.36'
curl -sL -A "$UA" "https://libgen.gl/index.php?req=digital+lighting+and+rendering" -o libgen.html  # rows link to /ads.php?md5=<md5>
curl -sL -A "$UA" "https://libgen.gl/ads.php?md5=<md5>"  # find href="get.php?md5=<md5>&key=<KEY>"
curl -sL -C - -A "$UA" -e "https://libgen.gl/ads.php?md5=<md5>" --max-time 900 \
  -o book.pdf.part "https://libgen.gl/get.php?md5=<md5>&key=<KEY>"   # loop with -C - until byte count == content-length
```

## Commands

### search
```bash
aa-book search "query terms" [format]
```
- Shows MD5 + format + size + title
- Optional format filter: `pdf`, `epub`, `mobi`

### download
```bash
aa-book download <md5> [output_dir] [--keep-local]
```
Steps:
1. Ensure browser login/session
2. Resolve partner download URL
3. Download file (retry)
4. Make ingest-ready files: epub → Markdown via `bin/epub2md` (stdlib, keeps chapter headings and `[pNNN]` printed-page markers) plus a PDF of the same text printed by headless Chrome; mobi/azw3 → PDF via Calibre; pdf as-is
5. Copy to the configured NAS book root unless `--keep-local` is set

**`--keep-local` semantics matter**: WITHOUT it, the local file is DELETED after a successful NAS transfer. If the book is headed for docs-brain ingest, you need the local file — see the standard flow below.

### status
```bash
aa-book status
```
Shows current progress, daily count, and a bounded SSH writeability check for the configured NAS book root. A missing or stale storage target makes the command exit non-zero.

## Standard flow: grab a book for the docs brain

Verified end-to-end 2026-10-28 (This Is Personal, Brennan Dunn):

```bash
# 1. Download. The original goes to the NAS (with the .md sibling for epubs); the
#    ingest-ready PDF and the .md stay local. The last line printed is the PDF path.
aa-book download <md5> /Users/joel/clawd/data/pdf-brain/incoming

# 2. Register it. Use an ABSOLUTE path: a relative one fails in docs-ingest with
#    "file not found at requested path or NAS fallbacks".
joelclaw docs add /Users/joel/clawd/data/pdf-brain/incoming/<file>.pdf --title "<Proper Title (Author)>" --category <business|design|...>

# 3. Build the search index. docs add alone indexes 0 chunks (it reports chunksIndexed: 0;
#    chunk indexing moved to reindex-v2), and reindex-v2 takes PDFs only.
joelclaw docs reindex-v2 /Users/joel/clawd/data/pdf-brain/incoming/<file>.pdf --title "<Proper Title (Author)>"

# 4. Verify: joelclaw event <event-id> shows COMPLETED with indexed > 0; then joelclaw docs search "<phrase>"
```

`--keep-local` skips the NAS step entirely (testing, or the NAS is down).

## Many Copies route (first stop for direct downloads, verified 2026-12-30)

Many Copies indexes books, Project Gutenberg and articles and serves files directly, no login or browser.

1. **Search books**: `curl -sG https://manycopies.org/find --data-urlencode group=books --data-urlencode 'q=<title or author>' --data-urlencode offset=0`
   - Returns JSON: `{ rows: [...], more: bool, booksAt, updated }`. Each row has `kind` (`book`), `key` (e.g. `libgenrs:nonfiction:149946`), `title`, `author`, `year`, `lang`, `format`, `bytes`, `doi`, `status`, `btih`.
   - Query words are ANDed across title and author (word order does not matter); try fewer words or the author's surname if a full title returns nothing. Results page 20 at a time — advance `offset` (0, 20, 40, …) while `more` is true.
   - `group=gutenberg` searches Project Gutenberg (`kind: pg`, key is the Gutenberg ebook number); `group=articles` searches the ~8.9M paper/article index.
   - Coverage is smaller than Libgen: 183,002 books as of 2026-12-30. Some Libgen titles are absent (e.g. Birn's *Digital Lighting and Rendering* on 2026-12-30); absence here is not evidence the book is unavailable elsewhere.
2. **Download**: URL-encode the `key` and fetch `https://manycopies.org/download/<encoded-key>`.
   ```bash
   ENC=$(python3 -c 'import urllib.parse,sys; print(urllib.parse.quote(sys.argv[1], safe=""))' "$KEY")
   curl -sIL "https://manycopies.org/download/$ENC"   # content-disposition, content-length, accept-ranges: bytes
   curl -fL -C - -o book.epub "https://manycopies.org/download/$ENC"
   ```
   - Returns the original file (`epub`, `pdf`, `djvu`, `azw3`, …) with `content-disposition` and `content-length`; range/resume works.
   - A 404 with `No file was found for this edition.` means that version is not held — pick another version or fall back to Libgen.
   - Verify the downloaded size equals `bytes`/`content-length`, then continue at the **Standard flow** above (epub → MD/PDF, docs add, docs reindex-v2).

## Libgen direct route (when `aa-book search`/`download` can't reach Anna's Archive)

Verified 2026-12-27 for Birn, *Digital Lighting and Rendering* 3rd ed (PDF) and Hooks, *Acting for Animators* 4th ed (EPUB):

1. **Search**: `GET https://libgen.gl/index.php?req=<url-encoded+query>` (or `libgen.vg`; also `libgen.bz`, `libgen.li`). The HTML results table has one row per book: title/edition, author, publisher, year, pages, size, extension, and a link `/ads.php?md5=<32 hex>`. Parse rows with Python stdlib `html.parser` — `bs4`/`lxml` are not installed on sloat. `libgen.li` sometimes returns a truncated/odd response; prefer `.gl` or `.vg`.
2. **Download link**: `GET https://libgen.gl/ads.php?md5=<md5>` and extract `href="get.php?md5=<md5>&key=<KEY>"`. That URL 307s to `cdn3.booksdl.lc` (with `content-length`, `accept-ranges: bytes`). The same key also worked on `libgen.vg`.
3. **Download**: use `curl -sL -C -` in a background/resume loop until the file size equals `content-length`. Speed can be tens of KB/s (a 28 MB PDF took tens of minutes); dropouts are normal, so keep resuming. Fetch the real `content-length` with `curl -sIL`; don't trust a hardcoded size (a 4,000,000-byte target truncated a 4,620,204-byte EPUB).
4. Continue at the **Standard flow** above (epub → MD/PDF, copy to Flagg incoming + NAS, `docs add`, `docs reindex-v2`, verify).

## Materials swarm: finding a batch of books

When several titles need finding, fan out one read-only research worker per title (`peon_swarm` or DeepSeek subagents). Give each worker the exact title, author, edition/ISBN if known, and these ordered sources:

1. **Many Copies**: query `/find?group=books` (and `group=gutenberg`), report matching `key`, title/author/year, format, bytes, and the direct `https://manycopies.org/download/<urlencoded-key>` URL. Verify the download URL with `curl -sI`.
2. **Libgen direct**: if Many Copies has no match, search `https://libgen.gl/index.php?req=<query>` (or `libgen.vg`) and report the `/ads.php?md5=<md5>` record, format, and any `get.php?md5=<md5>&key=<KEY>` download link.
3. **Archive/lender**: if neither has it, report archive.org/Open Library identifiers and whether they are borrow-only or downloadable.

Workers report concrete keys/md5s/URLs and evidence; they do not download or write to the NAS. The parent downloads the selected file and runs the Standard flow.

## Daily Limits

- 25 fast downloads per day (tracked automatically)
- Check quota with `aa-book status`
- Resets at midnight

## Progress Monitoring

Monitor:
```bash
tail -f /tmp/aa-book-progress.log
aa-book status
```

## When search returns nothing

`aa-book search` is curl-based. As of 2026-09-10 every Anna's Archive mirror
302s `/search` into a DDoS-Guard bot check that curl cannot pass, so the AA
half of search is blank. Since 2026-12-16 Anna's Archive is shut down entirely.
`aa-book search` still falls back to Libgen (`libgen.li`, then `libgen.vg`);
if that finds nothing or `aa-book download` fails, use the **Libgen direct route**
above (`libgen.gl` search → `ads.php` → `get.php`). Libgen shares md5s with
Anna's Archive. Verified 2026-09-10 (Rebuilding Milo) and 2026-12-27 (Birn, Hooks).

Before giving up, check **Many Copies** via `/find?group=books` (and `group=gutenberg`) with the author surname or a shorter title phrase — its catalogue is smaller than Libgen, but direct downloads are reliable when it holds a copy.

If Libgen is also empty → `aa-book mirrors` re-probes. Statuses mean:
   - `ok` — curl search works on this mirror
   - `shielded` — bot check; search blank, download fine (this is normal now)
   - `parked` — squatter page (`annas-archive.li` since ~2026-09); never used
   - `dead` / `http-NNN` — unreachable
Still nothing → the book probably isn't on either index under that title.
   Try author name or ISBN as the query before giving up.

The old agent-browser search fallback (open `/search` in the logged-in
browser) is **dead**: DDoS-Guard serves a manual "I'm not a robot" checkbox to
agent-browser and clicking it by coordinates does not clear it. Don't burn
time on it. The md5 page check below still works if you already have an md5:

```bash
agent-browser open "https://annas-archive.gd/md5/<md5>"
agent-browser wait --load networkidle --timeout 15000
agent-browser eval "Array.from(document.querySelectorAll('a')).filter(a=>/fast partner/i.test(a.textContent||'')).length"
```

## Paid book with no downloadable file: Play Books reader rip (private use only)

When no free file exists and the book is owned in Google Play Books, the fleet has read it privately through the Play Books flowing-text reader via Burrow on Flagg (e.g. *The Art and Science of Digital Compositing*, 526 page-screens → ~210k words). Never strip DRM or use Google's export. Method: walk the reader iframe with Burrow (`frame-pierce` → iframe → body), capture text per screen and advance with `ArrowRight`, join into Markdown with `[pN]` page markers, print a PDF, then `docs add` + `docs reindex-v2` as above. Working details and docIds live in dark-wizard `.brain/resources/books.svx`.

## Gotchas

- **Headless Chrome on Flagg needs a writable `--user-data-dir`** — use `$(mktemp -d)/profile`. Passing a path under `/data/...` (not writable on macOS) made Chrome hang until the 180 s timeout. Working command after `epub2md`: `"/Applications/Google Chrome.app/Contents/MacOS/Google Chrome" --headless=new --disable-gpu --no-pdf-header-footer --user-data-dir="$D/profile" --print-to-pdf="$PDF" "file://$HTML"` with `D=$(mktemp -d)`. Then check `pdfinfo` Pages and rename if needed (the title comes from the HTML filename).
- **`docs add` then `docs reindex-v2` is two events** — `docs add` reports `chunksIndexed: 0` and returns a docId; wait for its event `COMPLETED`, run `joelclaw docs reindex-v2 <same pdf> --title "..."`, wait for `indexed > 0` / `errors: 0`. Verify with `joelclaw docs show <docId>` (`chunkCount`) and `joelclaw docs search "<phrase>" --doc <docId>`.
- **NAS copy from Flagg** — `scp -O -q <file> joel@100.102.65.115:/volume1/services/joelclaw/books/aa-book/2026/` works (plain `scp` fails; NAS has no SFTP). Keep the original epub plus its `.md` and `.pdf` siblings together on Flagg incoming and the NAS.
- **Anna's Archive is down (2026-12-16)** — official mirrors show the farewell notice; `welib.org` is Cloudflare-Turnstile-shielded. Libgen `.gl`/`.vg` search still works; don't waste time probing AA or the fork.
- **Anna's Archive format labels can lie** — A "pdf"-labeled md5 may be a zip/epub. Verify the `/md5/<hash>` page has a Fast Partner Server link before downloading; prefer passing an explicit verified md5.
- **Libgen-slow-only md5s** — Some md5s fail with bare exit 1 on `aa-book download`. No retry; pick a different copy.
- **Calibre can hang at launch** — 2026-10-28: `ebook-convert --version` sat at `_dyld_start` forever while macOS `syspolicyd` logged `Unable to initialize qtn_proc`. Removing the quarantine xattr didn't help; a `syspolicyd` restart needs sudo. epub no longer depends on Calibre. aa-book times Calibre out at 180 s and says so.
- **The NAS has no SFTP subsystem** — plain `scp` gets `Connection closed`; use `scp -O` (aa-book does since 2026-10-28).
- **azw3 conversion** — azw3 needs conversion to PDF before docs-ingest. aa-book's auto-convert historically only covered epub/mobi; a March-2026 azw3 of A Pattern Language sat on the NAS unconverted and never reached the docs brain — the gotcha is real. Verify before relying on it.
- **Status codes lie about mirror health** — a parked domain answers 200 and a DDoS-Guard mirror answers 200 on `/` then 302s `/search` into a check page. The resolver now classifies mirrors by fetching `/search?q=test` and looking for md5 links (`ok`), a bot-check page (`shielded`), or squatter text (`parked`). It prefers `ok`, accepts `shielded` (download still works), never picks `parked`/`dead`, and caches the pick for an hour in `~/.config/annas-archive/active-mirror.txt`. `aa-book mirrors` forces a re-probe.
- **NAS placement comes from machine config.** `JOELCLAW_NAS_HOST` and `JOELCLAW_NAS_BOOKS_DIR` may be exported directly or stored in `~/.config/system-bus.env`. `aa-book status` proves the configured directory exists and is writable before claiming storage health.
- **Many Copies download keys are not md5s** — they look like `libgenrs:nonfiction:<id>` and must be URL-encoded in `/download/<key>`. Don't pass a Many Copies key to `aa-book download`, which expects a 32-hex md5.
- **This skill's source of truth** is `~/Code/joelhooks/aa-download/skills/SKILL.md`; `~/.claude/skills/aa-book` is a symlink. Edit in the repo, commit, push — same-session, like any durable surface.
