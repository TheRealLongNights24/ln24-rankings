# Changelog — LN24 Performance Rankings

Versioning: MAJOR.MINOR.PATCH — MAJOR = rebuild or change in how the system works,
MINOR = new feature, PATCH = bug fix / technical fix.

> Versions locked 2026-10-08. Clean run = a test model signup that goes through (3 in a row);
> test data removed afterwards.

> **FINAL / legacy.** This version line closed on 2026-10-26 at v1.0.2. The page moved unchanged
> into the LongNights24 Site (one version line, starting at v1.0.0, in the ln24-mail-engine repo)
> and is served at https://longnights24.vercel.app/rankings. This project now only redirects there.

## [1.0.2] — 2026-09-07
### Fixed
- Page loaded scrolled down to the signup form instead of the top; hardened against mobile
  Safari's auto-scroll (9126788, e8ca92a).

## [1.0.1] — 2026-07-29
### Fixed
- Footer X/Twitter and OnlyFans links wired up (d5d8c1f).

## [1.0.0] — 2026-07-23
### Added
- Performance Rankings creator-recruitment page, LN24's first self-hosted live page
  (GitHub → Vercel auto-deploy on push to main). Applications go through Google Forms/Sheets (41804de).
