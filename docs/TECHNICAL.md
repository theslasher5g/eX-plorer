# Technical notes: listing, search and "indexing"

**eX-plorer has no persistent index.** There is no database, no background crawler
and no index file on disk. Everything you see is read live from the file system
and kept in memory only while the window needs it. This document explains how
each of the things that *feel* like indexing actually works, and why.

| Feature | Mechanism | Persistent? |
| --- | --- | --- |
| Folder contents | One directory read per folder (`FindFirstFileExW`), streamed in batches | No |
| Folder tree / column view | Bounded breadth-first scan, on demand | No |
| Search (top right) | Live recursive breadth-first walk, name only | No |
| Type-ahead | In-memory prefix match over the loaded folder | No |
| Change detection | OS change notifications, one non-recursive watcher per open folder | No |
| Thumbnails / icons | Shell, on request, via the `shellimg` URI scheme, cached by the WebView | Only HTTP cache |
| OneDrive state | File attributes + reparse tag from the same directory read | No |
| Settings, favorites | `settings.json` in the app data directory | Yes (only this) |

Why no index? An index must be built (CPU/disk load), kept current (watchers on
every folder or USN journal access, which needs elevated rights), and it can be
stale or leak file names. A live walk needs no admin rights, never goes stale,
works the same on removable drives, and cannot trigger OneDrive downloads. The
price is that a search over a huge tree takes as long as walking that tree. The
limits below keep that bounded.

## Architecture overview

```
Svelte UI (WebView2)  ── invoke / Channel ──►  Tauri commands (src-tauri/src/commands)
                                                    │  validate_path() on EVERY path
                                                    ▼
                                         explorer-core crate (portable, tested on Linux)
                                          listing · tree · search · watch · attrs · onedrive
                                                    │
                                                    ▼
                                   Windows APIs (only in `#[cfg(windows)]` modules)
```

* `explorer-core` contains the logic and has no Tauri dependency, so it can be
  unit-tested on any OS. Windows-specific parts are behind `#[cfg(windows)]`;
  non-Windows builds use `listing/portable.rs` (tests only).
* Heavy work runs on blocking worker threads (`commands::blocking`), never on the
  UI thread. Results are streamed to the UI through Tauri `Channel`s in batches,
  so large folders appear progressively.

## 1. Reading a folder (`listing`)

`explorer_core::listing::list_dir` is the single primitive everything else is
built on.

* On Windows it uses `FindFirstFileExW` with `FindExInfoBasic` (no 8.3 short
  names) and `FIND_FIRST_EX_LARGE_FETCH`. The directory data already contains
  name, size, timestamps and attributes, so **no file is ever opened or read**.
  This is what prevents OneDrive placeholders from being downloaded.
* Each result is an `Entry` (`name, is_dir, size, modified_ms, created_ms,
  attributes, hidden, system, is_link, sync`).
* Entries are delivered in batches (`batch_size`, e.g. 1024) to a sink closure.
  The sink returns `false` to stop early; that is how cancellation and a closed
  UI channel end a read.
* Links (symlinks, junctions) are flagged via the reparse tag
  (`IO_REPARSE_TAG_SYMLINK`, `IO_REPARSE_TAG_MOUNT_POINT`) and are reported but
  never followed by recursive code.
* The only `unsafe` in this crate is in `listing/win.rs` (and each block has a
  `SAFETY` comment).

The frontend `Pane` store (`src/lib/stores/pane.svelte.ts`) wraps this: it
collects batches, sorts/groups them in a derived value, and retries transient
failures (`io`, `access_denied`, `busy`) up to `LOAD_ATTEMPTS = 3`. If the UI
channel is lost, the backend returns an error instead of silently delivering an
empty list (this was the cause of the "empty after idle" bug).

### Timeouts for network paths

A Windows call to a dead server cannot be cancelled and may block for minutes.
`timeout::Guard::run` executes such calls on a separate thread; the caller waits
at most `limit` and otherwise gets `CoreError::Timeout` immediately. A key (the
server/share) that timed out is marked "suspect" for a cool-down period so that
repeated attempts fail fast instead of piling up hung threads. Limits derive
from the single setting `networkTimeoutSecs` (default 10 s): directory 10 s,
probe 4 s, shares 8 s, tree level 15 s.

## 2. Folder tree and column view (`tree`)

`explorer_core::tree` scans a subtree with hard limits (defaults
`max_depth 4, max_total 2000, max_per_dir 200`; hard maxima 16 / 50 000 / 5 000):

* **Breadth-first**, so when the total limit is hit the upper levels are complete
  instead of one deep branch eating the budget.
* Per folder only the first `max_per_dir` entries (folders first, then by name)
  are kept; the rest are only counted. Memory therefore does not depend on folder
  size.
* Links are reported, never entered. The scan is cancellable via a scan id
  (`AppState.scans`: id → `AtomicBool`).
* On **network paths** the scan reads only one level and never recurses
  automatically; expanding a node loads on demand.

The column view uses one `Pane` per column (each a normal folder read) plus a
preview panel; it does not use the tree scan.

## 3. Search (`search`)

Implemented in `src-tauri/crates/core/src/search.rs`, exposed as
`search_dir` / `search_cancel` (`commands/search.rs`).

**Query semantics**

* Case-insensitive **substring** match on the file/folder *name* only (never
  contents, never the full path).
* If the query contains `*` or `?` it is treated as a glob over the whole name
  (`*` any run of characters, `?` exactly one), matched with an iterative
  two-pointer algorithm (no regex, no backtracking blow-up).
* Empty/whitespace query returns nothing. Queries over 260 characters are
  rejected.

**Algorithm**

1. Queue of `(directory, relative_path, depth)` starting with the root.
2. Pop a directory, read it with `listing::list_dir` (same primitive as above).
3. For each entry: count it as visited; skip hidden/system entries unless
   "show hidden" is on; queue sub-directories; test the pattern; emit a match.
4. A match is the entry with `name` replaced by the path relative to the search
   root (`sub\dir\file.txt`, separator always `\`).
5. Matches are flushed to the UI in batches (up to 200, but flushed after every
   directory so results appear quickly).

Because it is breadth-first, shallow matches arrive first.

**Limits (`Limits::DEFAULT`, clamped server-side)**

| Limit | Default | Hard max |
| --- | --- | --- |
| Results | 5 000 | 20 000 |
| Directory entries read | 400 000 | 2 000 000 |
| Depth below root | 32 | 64 |

Hitting a limit sets `truncated` in the summary; the UI says so.

**What is deliberately not entered**

* Symlinks / junctions (cycle and escape protection).
* OneDrive **cloud-only folders** (`is_cloud_placeholder`): listing them would
  make Windows fetch their contents. They are counted as `skipped_cloud`.
* Network paths: `search_dir` returns `unsupported` for remote roots (no deep
  recursion over the network).
* Unreadable sub-folders (access denied etc.) are counted as `unreadable` and
  skipped; only the root itself must be readable.

**Cancellation and lifecycle**

* Each search has an id; a `Registration` guard registers an `AtomicBool` in
  `AppState.scans` and always removes it on exit.
* The flag is checked per directory and inside each batch callback. It is set by
  `search_cancel`, and also automatically if sending to the UI channel fails (the
  UI went away).
* Frontend (`SearchState`, `src/lib/stores/search.svelte.ts`): the query is
  debounced 300 ms in `App.svelte`; starting a new search cancels the previous
  one in the backend; stale batches are discarded by comparing the search id;
  hits without a `\` (direct children) are ignored because the folder view
  already shows them.

## 4. Type-ahead (`Pane.typeAhead`)

Pure in-memory, on the already loaded and sorted `visible` list - no backend call.
Typed characters accumulate until a short pause resets the buffer. The first
character starts *after* the current cursor so repeated typing keeps jumping;
`aaa` cycles through entries starting with `a`; comparison uses
`toLocaleLowerCase`.

## 5. Keeping views fresh (`watch`)

`explorer_core::watch::DirWatcher` uses the `notify` crate
(`ReadDirectoryChangesW` on Windows).

* **Never recursive**: one `NonRecursive` watcher per *open* folder (max 64),
  which keeps handle use and load small.
* Events are debounced: after the first event, others are collected for 250 ms
  so an operation touching hundreds of files causes one refresh.
* The UI receives a `dir-changed` event with the folder and reloads that pane
  quietly (keeping selection).
* Network paths are intentionally not watched.
* Events can be lost (sleep, long idle, watcher restart). On window focus /
  becoming visible the app therefore (a) reloads every pane older than 45 s
  (`WAKE_STALE_MS`) and (b) re-registers the watched set.

## 6. Icons, thumbnails and previews

* **Icons/thumbnails**: the custom URI scheme `shellimg`
  (`http://shellimg.localhost/?p=<path>&s=<size>`) returns PNGs from the Windows
  shell. The path goes through `validate_path`; work runs in a pool of 3 threads
  with a queue of 512, never on the UI thread. For cloud placeholders and network
  paths nothing is generated (HTTP 404, the UI keeps its drawn icon). The
  response is `Cache-Control: private, max-age=3600`; the URL contains the
  modification time so a changed file gets a new URL. This WebView HTTP cache is
  the only cache.
* **Preview** (`preview.rs`, `commands/preview.rs`): text up to 256 KiB, images
  up to 40 MiB, PDFs up to 64 MiB (rendered by a bundled pdf.js). The size is
  checked *before* opening. A cloud-only file is only downloaded when the user
  explicitly asks (`download: true`).

## 7. OneDrive state

The state shown on a file (cloud / local / pinned / syncing) is computed from the
data of the directory read itself, with no extra I/O:

* Attributes `OFFLINE`, `RECALL_ON_OPEN`, `RECALL_ON_DATA_ACCESS` mark a
  cloud-only placeholder; `PINNED`/`UNPINNED` express "always keep" / "free up
  space".
* The reparse tag must match `0x9000_?01A` (cloud files), then
  `CfGetPlaceholderStateFromFindData` provides the "in sync" flag. It only
  inspects the structure already in memory.
* For **folders** the in-sync flag is ignored (Windows does not set it reliably);
  non-placeholder files fall back to "local".

Account detection (for the sidebar and Business accounts) reads
`HKCU\Software\Microsoft\OneDrive\Accounts\*` (`UserFolder`, `UserEmail`), then
environment variables, then a profile scan, plus manually added folders from
settings; the result (and why a candidate was accepted or rejected) is shown in
Settings → OneDrive → "Show detection".

## 8. Path safety

Every command that takes a path calls `explorer_core::path::validate_path` first:
traversal (`..`), reserved device names (`CON`, `NUL`, ...), alternate data
streams, invalid characters, trailing dots/spaces, and length limits (32 000
UTF-16 units per path, 255 per component). Long paths are handled via the
extended `\\?\` form after validation. Search and tree scans use the validated
path only; links are never followed.

## 9. What is persisted

Only `settings.json` (theme, view options, favorites, network timeout, manual
OneDrive folders). It is validated on load (`Settings::sanitized`: values are
clamped and favorites/OneDrive paths pass `validate_path`). Nothing about the
file system content is stored.

## Possible future work

If searching very large trees ever becomes too slow, an index could be added as an
*optional* feature (for example reading the NTFS USN journal, which needs
elevated rights and therefore conflicts with the "no admin" rule, or a
user-initiated per-folder cache). This is not implemented and not planned.
