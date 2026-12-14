# BookNojo

> 🇫🇷 [Lire en français](README.fr.md)

## Why this project

Book collection manager. Book Collector for Mac is an Intel app that
depends on Rosetta 2. Apple has announced the planned end of Rosetta 2
(full support only through macOS 27, largely removed starting with
macOS 28, ~fall 2027) — so Book Collector has a limited remaining
lifespan on an up-to-date Mac. BookNojo imports a [Book Collector](https://www.collectorz.com/book)
(Collectorz) collection's database into its own database, and is
gradually evolving toward an **independent** database — bootstrapped
from an existing collection, then kept fed with its own tools — so it
keeps working the day Book Collector no longer can.

> Actively developed project, publicly available since 2026-11-08.

## What it does today

- **macOS application** (icon, window, native menus) to view, add, edit
  and delete books in a collection — with confirmation before any write
  and automatic backups.
- Import once from Book Collector (File > Import Collection…) into
  BookNojo's own independent database, then reopen it anytime (Open
  Collection…) — the original file is never modified.
- Online search (OpenLibrary, Google Books, BnF) to prefill a new
  book's fields and cover.
- Grouping by author/genre/publisher/format/language/country, search,
  full detail card (credits, characters, contents, links...).
- Bilingual French/English interface.
- Command-line export to **CSV**, **JSON**, and a standalone **HTML
  page** reproducing the application's interface.

➡️ Full guide to using the application: [`MANUAL.md`](MANUAL.md).
Command-line tools also exist (CSV/JSON/HTML export, scripts) —
optional, not needed for everyday use: see [`CLI.md`](CLI.md).

## Installation

Download the `.dmg` from the [latest release](https://github.com/sergiodadi/BookNojo/releases/latest),
open it, and drag BookNojo.app into Applications.

> ⚠️ **"BookNojo is damaged and can't be opened" (or it won't open at
> all)?** BookNojo isn't signed with an Apple Developer certificate, so
> macOS Gatekeeper blocks it — the app isn't actually damaged. Fix it
> **once**, from an **administrator** account on the Mac (even if
> BookNojo will actually be used from a different, standard account —
> this fixes it for every account on that Mac, not just the one running
> the command):
> ```bash
> sudo xattr -cr /Applications/BookNojo.app
> ```
> It will ask for that admin account's password. After that, BookNojo
> opens normally from any account on the Mac — nothing else to do, and
> no need to repeat this after an update (only after reinstalling from a
> fresh `.dmg`).
>
> Without any administrator account on the Mac, there's no reliable way
> around this — macOS's own "Open Anyway" option in System Settings >
> Privacy & Security doesn't appear for standard accounts either.

To compile from source instead of using the `.dmg`, see
[`BUILD.md`](BUILD.md).

> Tested only on **macOS Tahoe (26)** — not verified on other macOS
> versions.

## Screenshots

![Library view](screenshots/library.png)
![Add a book](screenshots/add-book.png)

## Version history

See [`CHANGELOG.md`](CHANGELOG.md) — one entry per version published on
GitHub.

## License

[MIT](LICENSE).

---

These packages were built, tested and published with the help of Claude, the AI assistant by Anthropic.

Book Collector and Collectorz/CLZ are trademarks of their respective owners. BookNojo is an independent project, not affiliated with these companies.
