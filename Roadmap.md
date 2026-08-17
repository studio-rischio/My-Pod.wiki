# Roadmap

Where My Pod is going, and — more usefully — what actually stands in the way.

Nothing here has a date, and the honest status of all three items below is **not
started** — this is a single-maintainer project. They're written up anyway,
because for each one the interesting part is *why* it isn't done, and that's
worth more to anyone considering contributing than a list of features would be.

The device table at the end is different: it's a live record of what has actually
been put in front of hardware, and it grows from reports.

Current release: **1.7** (macOS 14+, Apple silicon and Intel).

---

## Settled in 1.7: a setting per iPod

This used to sit under *Under consideration* as "per-device settings". It's done,
and it's worth recording why it turned out to be the enabling change rather than
a convenience.

Each iPod now keeps its own quality ceiling **and** its own checked music. The
selection half matters as much as the format half: an 8 GB nano cannot hold what
a modded 256 GB classic holds at any codec, so a per-device ceiling on its own
would have meant re-ticking the whole library on every swap.

Two consequences worth knowing:

- **Converted music is now filed per quality setting**, so a lossless iPod and an
  AAC iPod can both stay warm and swapping re-encodes nothing. The cost is disk —
  roughly 3× more for lossless than AAC — so Settings › Cache breaks down what
  each quality is using and offers to delete any no iPod is on. Caches for a
  setting nothing is using are collected automatically.
- **Whether a file needs converting is now decided when it's synced, not when
  it's scanned.** One library scan serves every device, and changing a quality
  setting is instant rather than a full re-scan. That was the change that made
  everything above affordable.

It also gives *additive sync* somewhere to live. "Manage this iPod manually",
in the iTunes sense, is now a flag on the device profile plus one branch in the
sync diff, rather than a new concept — see **Under consideration** below.

---

## 1. Library validation and artwork fetching

**Status: not started.** The nearest-term of the three, and the only one that
doesn't need a second operating system.

### Why

Everything My Pod gets wrong about a library, it gets wrong *silently*, on
hardware with no error reporting. A track can copy across successfully and then
refuse to play, and there is nothing on the iPod's screen — or in My Pod — to say
why. This is the same argument as
[conservative conversion](https://github.com/studio-rischio/My-Pod#how-it-works):
a failure the user can't diagnose is much worse than one the app is noisy about.

A validator would run over the scanned library and report what will go wrong
before the sync does. The known silent failures, all of them real:

| What | Why it's silent today |
|---|---|
| **Album has no cover art** | `ArtworkLocator` checks the album folder for `cover`/`folder`/`front`/`albumart`, then embedded art. If both miss it returns nil and the track syncs with no art, no warning. |
| **Duration can't be read** | The iPod skips any track whose `tracklen` is zero. That's read per track during the add phase, so a failure produces a track that copies fine and won't play. |
| **DRM'd files** | Apple Music downloads and pre-2009 Protected AAC. An unreadable file probes as nil, and nil means "leave it alone" — so it passes through unconverted and fails on the device. |
| **Two tracks with one identity** | Matching is `(artist, album, title)`, normalized and lowercased. Files that reduce to the same key are indistinguishable to the diff and one of them never syncs. Live albums, "feat." variants and multi-disc sets do this constantly. |
| **Files outside the layout** | The scanner walks `Root/Artist/Album/Track`. Anything at a different depth is never seen, so it can't even be reported as missing. |
| **Filenames the parser can't read** | Track number and title come from the filename. A file that doesn't match the convention gets a strange title on the device and nothing says so. |
| **Playlist entries pointing outside the library** | 1.3 shows this per playlist. A library-wide count would be more useful. |

### Artwork fetching

The natural companion: having found the albums with no cover, offer to go and get
one. Two candidate sources, both usable without an API key — the
**Cover Art Archive** (via MusicBrainz, which wants a descriptive User-Agent and
about one request a second) and the **iTunes Search API**, which returns
high-resolution art from the same catalogue most of these libraries were ripped
from.

Two design decisions worth settling up front.

**Write the result into the album folder as `cover.jpg`.** Not into a hidden
cache. `ArtworkLocator` then picks it up with no code change at all, the file
survives the app, and every other player benefits. That's the same reasoning
behind `.m3u` playlists and `.mypod/` conversion caches: plain files, in the
open, that outlive the tool that made them.

**This would be My Pod's first network request.** The app makes none today, and
that's a real property worth keeping deliberate rather than losing by accident —
looking an album up means sending part of your library's contents to a third
party. It has to be something you invoke, never something that happens during a
sync, and the roadmap commits to that now rather than arguing about it later.

### The hard part isn't fetching

It's matching. Lookups key on artist and album — which, in this app, come from
*folder names*. The albums most likely to be missing artwork are the ones most
likely to be named badly, so the two problems are the same problem, and a fetcher
that assumes clean metadata will miss exactly the cases the validator flagged.
Which is the argument for building the validator first and the fetcher second.

### Not worth doing for every device

Monochrome iPods have no artwork support in firmware at all — confirmed on a 4th
generation click wheel, where syncing art is harmless and simply never appears.
Fetching covers for one of those is pure waste, and the feature should know that
from the device model rather than doing the work and discarding it.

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

## 2. Windows build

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

## 3. Linux build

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

## 4. Verified iPod models

Firmware behaviour varies more between generations than Apple's specifications
suggest — particularly around sample rate, bit depth and HE-AAC. This table
records what has actually been put in front of hardware, not what should work.

**Verified as of v1.7.**

| Model | Generation | Detect | Sync | Artwork | Playlists | Notes |
|---|---|---|---|---|---|---|
| iPod photo (U2 Special Edition) | 4th | ✅ | ✅ | ✅ | ✅ | Primary development device. Every release is checked against it. Format matrix below. |
| iPod (click wheel, monochrome) | 4th | ✅ | ✅ | n/a | ✅ | Monochrome display — the hardware has no artwork support at all. Syncing art to it is harmless; it simply never appears. Converted ALAC confirmed playing at 1.6, from an Intel Mac. Used alongside the U2 to verify per-iPod settings at 1.7. |
| iPod video | 5th / 5.5th | — | — | — | — | Untested. Most-reported model for hi-res skipping. |
| iPod classic | 6th / 6.5th | — | — | — | — | Untested |
| iPod mini | 1st / 2nd | — | — | — | — | Untested |
| iPod nano | 1st–5th | — | — | — | — | Untested |
| iPod nano | 6th / 7th | — | — | — | — | Untested. These use the newer SQLite database rather than the classic iTunesDB; libgpod's support for it is partial. |
| iPod shuffle | 1st / 2nd | — | — | n/a | n/a | Untested — see below. No screen, so artwork and playlists don't apply. |
| iPod shuffle | 3rd / 4th | — | — | n/a | n/a | Untested. VoiceOver-era firmware; least likely of the two to work. |

✅ works · ❌ known not to work · n/a not supported by the hardware · — no report yet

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
| HE-AAC 64k @ 44.1 kHz | Sounded fine — but see the caveat below |
| **ALAC 44.1 kHz / 16-bit produced by My Pod** | **Plays, and seeks correctly** |

Three things this establishes and one it doesn't.

It confirms the hi-res limit is real: 96 and 192 kHz ALAC don't play at all, so
the conversion rules are doing load-bearing work. It also found **no crackling on
any AAC variant**, which is the artefact most often reported second-hand — it did
not reproduce here on synthetic material.

The last row is from 1.6 and is a different kind of result: not a file bounced
from Logic, but **My Pod's own ALAC output**, converted from the 96 kHz master
through the app. Both playback and *seeking* were checked on the device. Seeking
is worth naming separately, because it is exactly what went wrong the last time
this app changed container format — true VBR AAC produced files the firmware
couldn't index, which is why `-s 2` is pinned in the encoder. ALAC takes an
entirely different path through afconvert, so that guarantee didn't carry over
and had to be re-established.

**The HE-AAC row is the weakest result in this table**, and is recorded that way
deliberately. It sounded fine, but the diagnostic that would actually settle it
was never run: firmware that decodes only the AAC-LC core reports the track's
duration as *double* its real length, and that check went unrecorded. A 64 kbps
file through iPod headphones can sound acceptable while missing everything above
roughly 11 kHz. My Pod converts HE-AAC at every setting regardless, so nothing
depends on this — but it should not be read as a pass.

What it can't establish is that 48 kHz is safe. Both 48 kHz files played cleanly
for 20 seconds, but the original reason for forcing 44.1 kHz was *intermittent*
skipping across a full album, and a short clean clip cannot disprove that. So the
threshold stays where it is. See
[Why it converts more than it strictly has to](https://github.com/studio-rischio/My-Pod#how-it-works)
for the reasoning, which applies to every row of this table: **adding a
restriction needs much less evidence than removing one.**

### Host Macs

| Host | Verified | Notes |
|---|---|---|
| Apple silicon | ✅ | Primary development machine. |
| Intel (x86_64) | ✅ | Verified on real Intel hardware at 1.6: reset, sync, and playback of converted ALAC. |

The Intel build is cross-compiled from Apple silicon against staged x86_64
Homebrew bottles, so it was worth confirming on the real thing rather than only
under Rosetta — the parts most likely to differ are in libgpod's iTunesDB
reader/writer, which is 2007-era C doing byte-order and struct-packing work. It
behaves.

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

1.3 added a guard for the worst version of this: if the library folder scans as
empty while the iPod holds tracks — an unplugged external drive, a folder that
moved or was renamed — the sync is refused outright rather than proposed as a
wipe.

**Where it stands after 1.7.** [PR #2](https://github.com/studio-rischio/My-Pod/pull/2)
contributed a well-built manual-transfer path, and its author and I agreed on the
shape: a per-device *"manage this iPod manually"* mode, closest to what iTunes
actually did, rather than a second transfer path fighting the mirror. Manual add
on its own isn't enough — the next ordinary sync would remove everything it added,
because the removal diff derives from what's on the device but not in the current
selection, and does so correctly.

1.7 makes that affordable. Device profiles already exist, so the mode is a flag on
the profile plus one branch in the diff. The remaining hard part is unchanged and
is about identity, not plumbing: manual add reads embedded tags while the scanner
reads filenames and folders, so the same file through the two paths can produce two
different `TrackKey`s and match as a duplicate. That wants solving centrally, for
every producer of a key, rather than per feature.

## Not planned

- **iPod touch, iPhone, iPad.** Different protocol entirely (libimobiledevice),
  and the modern music database is DRM-gated. Different project.
- **Relaxing the *default* conversion thresholds.** Deliberate — see above. Since
  1.6 the limits can be raised per-install — and since 1.7 per *iPod*, in the
  General tab — including keeping lossless music lossless as ALAC, but the
  default stays on the safest
  rung: someone who can't tell whether their model is affected has to land on
  working behaviour without choosing it. Raising the *default* still needs
  evidence of the absence of failure across full albums on multiple models.
  [Rockbox](https://www.rockbox.org) replaces the firmware and plays far more than
  the stock software will.
- **Buying every iPod model to fill in the table.** Reports are how it gets
  filled.
