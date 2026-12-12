# Stagebook

A digital songbook for bands, built as an offline-first PWA. Working name; rename freely.

**The promise:** the band's shared setlist. Everyone gets the right chart, in their own key, with the leader's notes, on any device.

## Status

Prototype stage. `prototype/stagebook.html` is a single-file working demo:

- ChordPro charts with chords over lyrics, transpose and capo
- Library, setlist, autoscroll, metronome with tap tempo, light/dark theme
- Editor with live preview, file import
- Share with a note, a key emoji (🔑) and an emoji tag (file, copy, or share sheet)
- Band tab: send songs, publish a set, per-member keys (prototype sync only)

Open the file in a browser to try it. Data is stored in `localStorage`.

## Roadmap

| Phase | Focus |
|---|---|
| 1 | Vite + TypeScript project, installable PWA, offline storage (IndexedDB), import/export |
| 2 | Accounts, bands with invite links, shared sets, per-member keys, backend sync |
| 3 | Freehand annotations, PDF import, live mode, page-turn pedals |
| 4 | Recordings attached to songs, AI import (photo/PDF to chart), practice tools |
| Later | Subscriptions (Stripe), store apps (Capacitor), full studio module |

See `docs/PRODUCT.md` for the product plan.

## Principles

- Offline first. It must work on stage with no signal.
- Leaders pay, members join free.
- Users import their own charts. Do not ship a song catalog without licensing.
- Build our own code, design and branding. Do not copy SongbookPro or OnSong code, assets or names.
