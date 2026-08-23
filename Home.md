# My Pod wiki

A native macOS app for syncing music to click-wheel iPods, built on
[libgpod](https://gitlab.gnome.org/Archive/libgpod).

Start with the [README](https://github.com/studio-rischio/My-Pod#readme) — it
covers downloading, building, putting the iPod in disk mode, and how syncing and
transcoding work. This wiki is for the things that change faster than the README
does.

## Pages

- **[[Roadmap]]** — what's been settled and what building it taught, library
  validation, the Windows and Linux ports and what actually blocks each of them,
  and the table of iPod models people have verified.

## Reporting something

**Window → Debug Log → Report a Bug** in the app opens a pre-filled issue with
your version, system and log attached. Or file one
[directly](https://github.com/studio-rischio/My-Pod/issues/new?template=bug_report.yml).

Reports that a model *worked* are as useful as reports that one didn't — the
verification table is mostly empty, and "it just worked on a 5th gen" is a row
nobody thinks to send.

If the app's header reads **Invalid / Unknown**, that's an iPod restored by
something modern, which used to mean album art silently never synced. Since 1.9
the app offers to fix it — but say so in the report anyway.
