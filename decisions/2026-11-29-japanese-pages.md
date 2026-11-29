# Japanese pages for the website and part of Dyne's documentation

- Date: 2026-11-29
- Decided by: the maintainer. This record was written with an AI assistant.
- Affects: physical-edge-native.github.io, dyne, pena-meta (coordinator)
- Changes: the decision of 2026-11-18 in [`2026-11-25-decisions-before-pena-meta.md`](2026-11-25-decisions-before-pena-meta.md)
  ("Project website ... Dyne documentation ... English only")

## Context

The website and Dyne's documentation were English only. A printed booklet handed out at an event at the end of
December links to the website's top page with a QR code, and many of its readers read Japanese first.

## Decisions

1. **Website: every page also in Japanese**, under `/ja/` (or an equivalent path), with a language switch reachable
   from the top page.
2. **Dyne's documentation: only these in Japanese** — getting started (without hardware in about 5 minutes, and with
   two ESP32 boards in about 1 hour), how it works (concepts), and Status and limits. Specifications and API
   descriptions stay English only.
3. **English is canonical.** Each Japanese page states the date (and commit) of the English version it is based on.
   Where they differ, the English page is right until the Japanese page is updated.
4. **The coordinator checks every night** for differences between the English and Japanese pages — above all in
   Status and limits — and lists them in the Maintainer inbox.
5. **Published by late December 2026**, before the event at the end of December.
6. **Public wording**: the maintainer confirms the Japanese pages before they are published
   (`2026-11-28-goals-watch-and-public-wording.md`).

## Reasons

- Readers who arrive from the booklet should find the project's aims and status in their language.
- Keeping specifications and API descriptions in English alone keeps one source for what code depends on.
- A dated base version and a nightly check keep a translation from quietly claiming more than the English page.

## Options considered

- **Website all pages, Dyne docs selected pages — chosen.**
- Everything in both languages (more to keep in step; specifications would drift).
- English only (the earlier decision).
