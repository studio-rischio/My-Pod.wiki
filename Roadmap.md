# Roadmap

Where My Pod is going, and — more usefully — what actually stands in the way.

Nothing here has a date. This is a single-maintainer project, and the honest
status of both ports below is **not started**. They're listed because people keep
asking, and because the interesting part is *why* they're hard: the answer is
smaller than you'd expect at the bottom of the stack and larger than you'd expect
at the top.

Current release: **1.2** (macOS 15.7+, Apple silicon).

---

## Where the port boundary already is

My Pod is four layers. The bottom two are already portable, and they're the two
everyone assumes are the problem.

| Layer | What it is | Size | Portable today? |
|---|---|---|---|
| 1. `Vendor/libgpod/` | The iTunesDB reader/writer | — | **Yes.** It's a GNOME library. Linux is its native home. |
| 2. `My Pod/IPodKit/` | C shim over libgpod | ~1,600 lines | **Yes.** Plain C99 + GLib, no Apple headers. |
| 3a. Models, sync engine, scanner, playlists | The logic | ~2,200 lines | **Yes.** Foundation-only Swift. |
| 3b. Probing, metadata, artwork, conversion | The audio backend | ~570 lines | **Interface yes, implementation no.** AVFoundation, AudioToolbox, `afconvert`. |
| 4. Views + AppKit services | The interface | ~3,800 lines | **No.** SwiftUI and AppKit throughout. |

18 of 36 Swift files import AppKit or SwiftUI. The other 18 — `SyncEngine`,
`LibraryScanner`, `TrackKey`, `M3UParser`, `PlaylistStore`, the models — compile
against Foundation alone and would move to Linux or Windows essentially unchanged.

The useful number is 3b: **the audio work that has to be reimplemented per
platform is about 570 lines**, and it's already behind narrow interfaces because
the sync engine only ever asks it four questions — what format is this, how long
is it, where's the cover, and give me a playable file.

That boundary wasn't planned for portability. `ipod-api.c` exists to keep GLib's
memory semantics out of Swift and to keep the licensing line clean (MIT code that
*calls* LGPL code rather than containing it). It just happens that the line you
draw to isolate GLib is the same line you'd draw to isolate a platform.

**The genuinely platform-bound work is a UI layer and an audio backend.** Not the
iPod protocol.

---

## 1. Windows build

**Status: not started.** No branch, no prototype.

### What ports for free

libgpod's dependencies — glib, gobject, gmodule, sqlite3, libplist, gdk-pixbuf —
are all available under MSYS2/mingw-w64. The autotools build should need
configuration work rather than source changes. Disk mode works identically; the
iPod mounts as a drive letter instead of `/Volumes/<name>`.

### What has to be rebuilt

| Piece | Today | Windows needs |
|---|---|---|
| Interface | SwiftUI | WinUI 3, or a cross-platform toolkit. Swift's Windows UI story is immature. |
| Device detection | `NSWorkspace.didMountNotification` | `WM_DEVICECHANGE` / `RegisterDeviceNotification`, then poll for `iPod_Control/` |
| Encoding | `afconvert` | See below — this is the hard one |
| Format probing | AudioToolbox `kAudioFilePropertyFormatList` | Hand-parsed MP4 atoms |
| Metadata / artwork | AVFoundation | A tag library, or hand-parsed atoms |
| Dock progress | AppKit | Taskbar progress via `ITaskbarList3` |

### The encoder problem

This is the blocker, and it's a licensing problem wearing an engineering costume.

My Pod encodes with `afconvert`, which is Apple's CoreAudio AAC encoder. It is
genuinely one of the best AAC-LC encoders available, and it isn't on Windows in
any redistributable form. The three options each fail differently:

- **qaac** produces byte-identical quality, because it drives the same Apple
  encoder — via the CoreAudio DLLs from Apple Application Support. Those DLLs
  can't be bundled. The user would have to install iTunes.
- **libfdk-aac** is comparable in quality, but the Fraunhofer FDK licence is
  GPL-incompatible; an FFmpeg build linking it can't legally be distributed.
- **FFmpeg's native `aac` encoder** is fully redistributable and has improved a
  lot, but at 256 kbps it still sits below Apple's, and it has no equivalent to
  `-s 2` constrained VBR — which exists in My Pod specifically because true VBR
  breaks seeking on an iPod Photo.

There's a consequence worth naming: **a different encoder means different output
bytes for the same source file.** The `.mypod/` conversion cache is keyed by
`ConversionService.cacheVersion`, which currently encodes only the *settings*. A
cross-platform build would have to fold the encoder's identity into that key, or
a library synced from a Mac and then from a PC would silently mix two encoders'
output across one album.

### Realistic first step

Not the GUI. A headless CLI over layers 1–3, built with the Swift toolchain for
Windows, that can list, add and remove tracks. That proves libgpod, the shim, and
the sync engine all survive the move, and it's useful on its own. The interface
is a separate project after that.

---

## 2. Linux build

**Status: not started.**

Linux inverts the difficulty: the bottom of the stack is nearly free, and the top
is arguably harder than Windows.

### What ports for free

Everything in layers 1 and 2, plus more of layer 3 than on Windows. libgpod
builds natively — every dependency is a distro package. Swift on Linux is
well-supported and Foundation is complete enough for the scanner, the sync engine
and the playlist code.

### What has to be rebuilt

Same list as Windows, with different answers:

- **Interface** — GTK4 is the obvious target, but Swift's GTK bindings are
  third-party and immature. Qt means C++. This is the real cost.
- **Device detection** — udisks2 over D-Bus, or udev directly. Cleaner than
  either Apple's or Microsoft's API.
- **Encoding** — the same fork in the road as Windows, except distributions
  already solved it: depend on the system FFmpeg rather than bundling one, and
  the licence problem becomes the packager's, not ours.
- **Probing / metadata** — libavformat, or GStreamer. libgpod already optionally
  links taglib.

### The question worth asking first

**gtkpod** already does this job on Linux, and did it for fifteen years — it's the
reference application for libgpod, by the same authors. It's now archived, which
is exactly why a replacement might be worth building. But "port My Pod" and
"maintain the tool Linux users already know" are different projects, and the
second one may be the better use of the effort. Anyone seriously interested in a
Linux build should say which of those they actually want.

---

## 3. Verified iPod models

Firmware behaviour varies more between generations than Apple's specifications
suggest — particularly around sample rate, bit depth and HE-AAC. This table
records what has actually been put in front of hardware, not what should work.

**Verified as of v1.2.**

| Model | Generation | Detect | Sync | Artwork | Playlists | Notes |
|---|---|---|---|---|---|---|
| iPod photo (U2 Special Edition) | 4th | ✅ | ✅ | ✅ | ✅ | Primary development device. Every release is checked against it. Format matrix below. |
| iPod (click wheel, monochrome) | 4th | — | — | — | — | Untested |
| iPod video | 5th / 5.5th | — | — | — | — | Untested. Most-reported model for hi-res skipping. |
| iPod classic | 6th / 6.5th | — | — | — | — | Untested |
| iPod mini | 1st / 2nd | — | — | — | — | Untested |
| iPod nano | 1st–5th | — | — | — | — | Untested |
| iPod nano | 6th / 7th | — | — | — | — | Untested. These use the newer SQLite database rather than the classic iTunesDB; libgpod's support for it is partial. |
| iPod shuffle | 1st / 2nd | — | — | n/a | n/a | Untested — see below. No screen, so artwork and playlists don't apply. |
| iPod shuffle | 3rd / 4th | — | — | n/a | n/a | Untested. VoiceOver-era firmware; least likely of the two to work. |

✅ works · ❌ known not to work · — no report yet

**On shuffles specifically:** they may well already work, and nobody has checked.
libgpod writes the `iTunesSD` database shuffles need, and it does so from inside
the same `itdb_write` call My Pod already makes — the dispatch is in
[`itdb_itunesdb.c`](https://github.com/studio-rischio/My-Pod/blob/main/Vendor/libgpod/src/itdb_itunesdb.c#L6141),
conditional on `itdb_device_is_shuffle`. So there's no missing code path; there's
just no evidence. What's likely to need attention is everything around it —
detection (a shuffle mounts as a normal volume with an `iPod_Control/` folder, so
this should work), and a UI built around album art and playlists that a shuffle
has no use for. **If you have one, this is the single most valuable report you
could send.**

### Format results — iPod photo (4th gen)

From a 13-variant test matrix rendered from one 96 kHz / 24-bit master, so
differences between files are the format and nothing else.

| Format | Result |
|---|---|
| ALAC 44.1 kHz / 16-bit | Plays |
| ALAC 48 kHz / 24-bit | Plays |
| ALAC 96 kHz / 24-bit | **Does not play** |
| ALAC 192 kHz / 24-bit | **Does not play** |
| AAC-LC 256k CVBR @ 44.1 kHz (My Pod's output) | Plays |
| AAC-LC 256k CVBR @ 48 kHz | Plays |
| AAC-LC CBR at 160k / 256k / 320k | Plays |

Two things this establishes and one it doesn't.

It confirms the hi-res limit is real: 96 and 192 kHz ALAC don't play at all, so
the conversion rules are doing load-bearing work. It also found **no crackling on
any AAC variant**, which is the artefact most often reported second-hand — it did
not reproduce here on synthetic material.

What it can't establish is that 48 kHz is safe. Both 48 kHz files played cleanly
for 20 seconds, but the original reason for forcing 44.1 kHz was *intermittent*
skipping across a full album, and a short clean clip cannot disprove that. So the
threshold stays where it is. See
[Why it converts more than it strictly has to](https://github.com/studio-rischio/My-Pod#how-it-works)
for the reasoning, which applies to every row of this table: **adding a
restriction needs much less evidence than removing one.**

### Adding your model

Sync some music and report what happened — including "it just worked", which is
the result nobody thinks to send.

Useful to include: the model and generation, roughly how many tracks, whether
artwork and playlists appeared, and anything that skipped or refused to start.
If a specific file misbehaves, `afinfo "/path/to/file.m4a" | head -5` identifies
the format in one line.

Open an [issue](https://github.com/studio-rischio/My-Pod/issues/new?template=bug_report.yml)
— or use **Window → Debug Log → Report a Bug** in the app, which fills in the
version, system and log fields for you.

---

## Under consideration

**Additive sync mode.** Sync is a mirror today: unchecked music is removed, and
music that isn't in your library folder counts as unchecked. That's the right
default for one computer and the wrong one for two, where each machine holds a
different subset and syncing from either strips the other's tracks.

An "add only, never remove" mode would fix that, and it isn't a one-line change.
Track identity is `(artist, album, title)` parsed from filenames, so a machine
that names files differently would add duplicates rather than match; storage would
never be reclaimed; and removal would become the one operation whose meaning
depends on which computer you're standing at.

There is now a guard for the worst version of this: if the library folder scans as
empty while the iPod holds tracks — an unplugged external drive, a folder that
moved or was renamed — the sync is refused outright rather than proposed as a
wipe. That's on `main` but **not in 1.2**; it ships with the next release.

## Not planned

- **iPod touch, iPhone, iPad.** Different protocol entirely (libimobiledevice),
  and the modern music database is DRM-gated. Different project.
- **Relaxing conversion thresholds to preserve quality.** Deliberate — see above.
  [Rockbox](https://www.rockbox.org) replaces the firmware and plays far more than
  the stock software will.
- **Buying every iPod model to fill in the table.** Reports are how it gets
  filled.
