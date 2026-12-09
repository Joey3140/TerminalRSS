# TerminalRSS — Rules for Claude


Inherits every rule in `~/.claude/CLAUDE.md` and `~/claude-projects/CLAUDE.md`. Only project deltas go below; duplicating global rules makes maintenance lossy.

## Project MUST DO

1. **Verify before committing** — run `swift test` (suite in `tests/TerminalRSSTests`; CI runs it on every push to main), plus a `./build.sh` live check for UI changes.

## Project PREFER

1. **Assess blast radius before broad changes** — if a task touches 10+ files, consider breaking it up.
2. **Structural/architectural changes** — suggest new rules and wait for review before restructuring.


---

## Project-Specific Rules

### What This App Is

TerminalRSS is a personal RSS reader for macOS, styled like a terminal. It renders feed content with markdown formatting in a monospace, terminal-aesthetic UI. Think: reading RSS feeds as if they were output in a beautifully styled terminal.

### Architecture

- **Swift 5.9 / SwiftUI** targeting macOS 14+
- **No external dependencies** — uses only Apple frameworks + Foundation's XMLParser for RSS/Atom
- **Local-first** — feed list and read state stored on-disk (JSON or SQLite), no cloud sync
- **Single-window app** with sidebar (feed list) + detail (article content)

### Visual Design Principles

- **Terminal aesthetic** — monospace font (SF Mono / Menlo), dark background, green/amber/white text
- **Markdown rendering** — articles rendered with proper headings, bold, italic, code blocks, links
- **No browser chrome** — content is rendered natively in SwiftUI, not in a WebView
- **Minimal UI** — keyboard-driven navigation, sparse chrome, information-dense

### Key Files

All under `Sources/TerminalRSS/`; tests in `tests/TerminalRSSTests/`.

| File | Responsibility |
|------|---------------|
| `App.swift` | Entry point, window setup |
| `TerminalTheme.swift` | Bloomberg-style palette and fonts |
| `Models/Feed.swift` | RSS/Atom feed data model |
| `Models/FeedItem.swift` | Individual article model |
| `Models/FeedStore.swift` | Persistence + feed management |
| `Models/DateFilter.swift` | Time-window filter (1H … 24H) |
| `Models/MarketData.swift`, `Models/MarketStore.swift` | Quotes, indices and the watchlist |
| `Utilities/FeedParser.swift` | XMLParser-based RSS/Atom parser |
| `Utilities/HTMLRenderer.swift` | Article HTML to content blocks for SwiftUI |
| `Utilities/ArticleRanker.swift` | Clusters the same story across sources and ranks it |
| `Utilities/TopicClassifier.swift` | Groups ranked clusters by topic |
| `Utilities/MoltbookFetcher.swift` | Moltbook posts as a feed |
| `Utilities/URLSafety.swift` | `URL.isWebURL`: only http/https from untrusted feed text may be opened or loaded |
| `Views/ContentView.swift` | Main layout (sidebar + detail) |
| `Views/FeedListView.swift` | Sidebar feed list |
| `Views/ArticleListView.swift` | Article list for selected feed |
| `Views/ArticleDetailView.swift` | Full article content view |
| `Views/WebBrowserView.swift` | In-app WKWebView with terminal chrome |
| `Views/DateFilterBar.swift` | The date-filter presets |
| `Views/MarketDashboardStrip.swift`, `Views/MarketPanel.swift`, `Views/SparklineChart.swift` | Market strip, watchlist panel, sparklines |
| `Views/TabbedUtilityPanel.swift`, `Views/WorldClocksPanel.swift` | Health / portfolio / hotkeys tabs, world clocks |

### Recent Debugging Lessons

- **Rebuild the installed app, not just the SwiftPM binary** — if behavior in the running UI does not match the current source, compare timestamps for `/Applications/TerminalRSS.app` and the current `.build` binary. This project is often run from the packaged app bundle, and stale bundles can make a real fix look broken.
- **Use `bash build.sh` for end-to-end verification** — that script builds release, refreshes `build/TerminalRSS.app`, installs `/Applications/TerminalRSS.app`, and launches it. A successful `swift build` alone does not prove the app the user launched is current.
- **For US market status, prefer Yahoo `currentTradingPeriod` over hand-rolled ET conversion** — Yahoo's chart metadata exposes pre/regular/post session start and end times as epoch timestamps. Derive open/closed state from those periods first, and only fall back to a holiday-aware NYSE schedule if Yahoo fails.
- **Expect Yahoo anti-bot/rate-limit behavior** — raw requests can return `Too Many Requests` or `Unauthorized`. Send a browser-like `User-Agent` on finance requests and make market-status logic resilient when Yahoo omits `marketState`.
