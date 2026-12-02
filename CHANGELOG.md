# Changelog

All notable changes to the CrucibleCpp website.

## v1.16.0 — 2026-12-03

### Added

- Admin forced username changes, GUI/GUI+CLI bans, unban time and reason.
- Client ban notice with appeal form; admin ban appeal review.

## v1.15.0 — 2026-12-03

### Changed

- Usernames can be changed at most once per China Standard Time day.

## v1.14.0 — 2026-12-03

### Added

- Device-bound random IDs, usernames with uniqueness checks, daily ID-change requests and admin approval.
- Usernames are visible in the admin user list and CSV export.

## v1.13.0 — 2026-12-02

### Fixed

- Admin sessions persist in SQLite across service restarts.
- Runtime announcement, policy and update manifest files are excluded from website deployments.
- Announcement and policy backups moved outside the web root.

## v1.12.0 — 2026-12-02

### Changed

- Pure white is now the default admin theme; login page uses the same white/black treatment.

## v1.11.0 — 2026-12-02

### Added

- Pure white admin theme: white surfaces, black text, gray borders and monochrome controls.

## v1.10.0 — 2026-12-02

### Added

- Admin version control and forced-update policy for GUI clients.
- Six dashboard themes and announcement editor.

## v1.9.0 — 2026-12-02

### Added

- Admin console v3: six themes, announcement editor, user detail drawer, version distribution, system status, CSV export, chart range selector and feedback status management.

## v1.8.0 — 2026-12-02

### Added

- Rebuilt admin console: sidebar layout, KPI cards, 14-day activity chart, user search/sort/pagination, feedback inbox with status management, mobile layout and auto-refresh.

## v1.7.0 — 2026-12-02

### Added

- Feedback form documentation in the Chinese and English docs.
- Public admin source archive, excluding password config, database and logs.
- No preprocessor Release was published with this website update.

## v1.6.0 — 2026-12-02

### Added

- V3.1.3 downloads, SHA-256 values and release links.
- Anonymous telemetry and admin dashboard release notes.
- V3.1.3 changelog entries.

## v1.5.0 — 2026-12-02

### Added

- V3.1.2 downloads, SHA-256 values and release links.
- V3.1.2 and V3.1.1 changelog entries.
- Chinese and English download pages updated; all locale download pages now point at v3.1.2.
- Other locale indexes received the current version bump to 3.1.2.

## v1.4.0 — 2026-11-26

### Added

- V3.1.0 download links and checksums.
- Full Simplified Chinese and English GUI presentation: homepage section, features, documentation, download and changelog.
- GUI screenshot asset.
- Chinese and English version and release links updated to v3.1.0.

### Changed

- Other locale indexes only received the version bump to 3.1.0.

## v1.3.0 — 2026-11-19

### Added

- "附属项目" navigation entry on the Chinese desktop site
- Dedicated `vscode.html` page introducing the official VS Code extension
- Links to the extension repository, VSIX releases and documentation

## v1.2.1 — 2026-11-18

### Fixed

- Translating the two Chinese comments inside the PowerShell code blocks
  for every locale
- Keeping command lines and the surrounding HTML structure unchanged

## v1.2.0 — 2026-11-18

### Changed

- Rebuilt every non-Chinese locale directly from the Chinese 7-page source
- Every locale now has the same HTML structure, section ids, link count,
  code blocks and text-node count as the Chinese source
- Replaced section aliases with real translated pages
- Added RTL direction for Arabic, Persian, Hebrew and Urdu
- Verified 32 locales × 8 pages (index, features, docs, download, changelog,
  license, about, 404) with a parity checker

## v1.1.0 — 2026-11-18

### Added

- 8 new languages: Urdu, Bengali, Tamil, Czech, Hungarian, Finnish, Danish and Norwegian
- Full translated sections for each new locale
- Locale routes for features, docs, download, changelog, license and about
- RTL support for Urdu
- Updated language hub with 33 language cards
- Updated screenshots and language count in the README

## v1.0.0 — 2026-11-18

First public release of the website source.

### Added

- Desktop home page and six content pages: features, docs, download, changelog,
  license and about
- Dedicated language hub at `languages.html`
- 25 language entries with inline SVG flags
- Full translated pages for every non-Chinese locale
- Section aliases for `/features.html`, `/docs.html`, `/download.html`,
  `/changelog.html`, `/license.html` and `/about.html` in every locale
- RTL layout support for Arabic, Persian and Hebrew
- Custom language picker with keyboard controls and outside-click close
- Cyan light theme
- Static 404 page
- Sanitized Nginx example
- Screenshots for the home page and language hub

### Changed

- The top language dropdown keeps the nine primary languages; additional
  languages live on the language hub
- The mobile website is intentionally excluded from this repository

### Notes

- No build step and no runtime dependencies
- Website source is MIT licensed
- The product license is CC BY-NC 4.0 for V3.0.0 and later, MIT for V2.9.0 and
  earlier
