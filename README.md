# CB App

> A self-contained, offline-first multi-window productivity app that runs as a single HTML file.

**Version:** `v4.8.1`  
**Released:** October 22, 2026  
**Size:** ~707 KB (single file)  
**License:** Provided as-is

![HTML](https://img.shields.io/badge/HTML-5-E34F26?logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6+-F7DF1E?logo=javascript&logoColor=black)
![Offline](https://img.shields.io/badge/Offline-First-10b981)
![Accessibility](https://img.shields.io/badge/WCAG-AA-0f766e)

CB App is a lightweight, offline-first productivity tool that runs entirely in the browser as a single HTML file. It provides a desktop-like multi-window environment with notes, task lists, a calculator, clock, and more.

It was originally built to work inside highly restricted **Enterprise Browser** environments (where external clipboard access and many web features are blocked), but works great in any modern browser.

---

## Features

- **Multi-window interface** — Drag, resize, minimize, and lock individual windows
- **Notes** with line numbers, word/character counts, case conversion, and per-note logging
- **Task Lists** with checkboxes, per-task deletion, and completion tracking
- **Sticky Notes** with customizable colors
- **Five built-in calculators** behind one Type dropdown — Standard
  (expressions, operator precedence, square root, and `h:mm` time arithmetic),
  Time Card, Energy Cost, Ohm's Law and Liquid Volume — each with its own history
- **Clock** with multiple timezones, stopwatch, and a countdown timer that ends
  in an in-app alert card and a soft synthesised chime (mutable) — no OS
  notifications, no permission prompts
- **Calendar** with events, all-day entries, daily/weekly/monthly/yearly
  repeats and in-app reminders (a soft chime and a card, no OS notifications).
  One set of events shared by both workspaces; reminders missed while the app
  was closed are listed once when it reopens
- **Log** with timestamped entries and per-entry deletion
- **Session persistence** — Everything is automatically saved to localStorage
- **Optional passphrase protection** — AES-GCM encrypts your session in the browser; the passphrase is entered masked, with a Show toggle, and is never stored
- **Always-encrypted Backup** — Backup writes your session out as an AES-GCM `.json` file and never as plaintext. With Protect on it reuses that passphrase; with Protect off it asks for one for that file. Import reads a backup back, through strict schema validation
- **One-click HTML download** — Save a blank standalone `cbapp.html`; copies carry the program only, never your notes
- **Dark & Light themes**, both meeting WCAG AA contrast
- **Keyboard shortcuts** and full focus-ring support
- **Two layouts, chosen by the device** — the familiar windowed desktop, and a
  phone layout where the toolbar is a bottom sheet and windows fill the screen
  (see [Two shapes](#two-shapes))
- **Touch and pen support** — drag, resize and pinch-zoom on tablets and phones
- **T2 Template** — Quick support ticket template for enterprise workflows
- Fully offline — no external dependencies after the initial load

---

## Two shapes

CB App lays itself out two different ways, chosen by the device rather than by
you. Both are the same app and the same session — only the arrangement differs.

**Desktop** is the original: a toolbar along the bottom, windows you drag and
resize freely.

**Phone** (new in v4.2.0):

- the toolbar rests collapsed as a **☰ bottom sheet** that closes itself again
  after any action, instead of twenty buttons wrapped into four rows
- windows are **full-bleed and stacked** rather than floating, with a tab strip
  along the top to switch between them
- dragging and resizing are off — every window is already the whole screen
- the canvas keeps its world, and gains **pinch-to-zoom** and a phone-sized
  minimap

The switch happens at `(max-width: 720px) and (pointer: coarse)`,
`(max-height: 520px) and (pointer: coarse)`, or `(max-width: 560px)`. The
pointer test earns its place: a desktop browser with devtools docked is often
under 720px wide but still has a mouse, and it keeps the desktop layout. So
does the height clause — a phone in landscape is *wider* than 720px.

**Two, and only two.** Until v4.6.0 the CSS quietly had four. A
`max-width: 720px` block top-anchored the toolbar on width alone, with no
pointer test, so a mouse-driven window at 641px got a top bar over
free-floating windows — neither shape. A `max-width: 600px` block did the same
thing 40px further down. The toolbar is bottom-anchored at every width now and
only wraps when it is narrow, and the rules a phone genuinely needs are keyed
on `body.mobile-ui` rather than on a width — which is also why they work in
landscape, where a width-keyed rule never fired.

Nothing about the phone layout reaches a desktop, and the test suite has a
block whose only job is to fail if it ever does.

---

## Getting Started

- **Primary file:** [`cbapp.html`](cbapp.html) — The complete application (v4.8.1)

Simply save the file and open it in your browser.

### Quick Start

1. Save `cbapp.html` to your computer
2. Open it in any modern browser (best in Chrome / Edge / Enterprise Browser)
3. Create notes, tasks, sticky notes, etc.
4. Click **Backup** in the toolbar to save an encrypted copy of your notes

No installation or server required.

### Table of Contents

- [Features](#features)
- [Two shapes](#two-shapes)
- [Getting Started](#getting-started)
- [Keyboard Shortcuts](#keyboard-shortcuts)
- [Recommended Usage](#recommended-usage-enterprise-browser)
- [What's New in v4.8.1](#whats-new-in-v481)
- [What's New in v4.8.0](#whats-new-in-v480)
- [What's New in v4.7.0](#whats-new-in-v470)
- [What's New in v4.2.0 – v4.6.4](#whats-new-in-v420--v464)
- [What's New in v3.1](#whats-new-in-v31)
- [What's New in v3.0](#whats-new-in-v30)
- [Developing](#developing)
- [Technical Notes](#technical-notes)

---

## Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | New note |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>T</kbd> | New task list |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> | Search / replace |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>W</kbd> | Close the active window |
| <kbd>Esc</kbd> | Close search, or cancel a rename |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+arrows | Move the active window |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>=</kbd> / <kbd>-</kbd> | Zoom the canvas in / out |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>0</kbd> | Canvas back to 100% |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>9</kbd> | Fit all windows on the canvas |

The window with the highlighted outline is the active one — Copy, Paste and
Search all act on it.

---

## Recommended Usage (Enterprise Browser)

- Keep `cbapp.html` in your Documents folder or a dedicated location
- Create a bookmark or desktop shortcut for quick access
- Use the in-app **Backup** button regularly to back up your work — it writes an
  encrypted `.json` file, and **Import** reads it back. This is the only way to
  move notes off a browser. **Download CB App** is a different thing: it saves a
  blank copy of the *program*, with none of your notes in it.
- The app works best when opened from within an active Enterprise Browser session

> **Note on pasting:** the asynchronous clipboard API is unavailable when a page
> is opened from `file://`. The **Paste** button will focus the target note and
> prompt you to press <kbd>Ctrl</kbd>+<kbd>V</kbd>, which the browser handles
> natively.

---

## What's New in v3.0

A UX and accessibility overhaul. Highlights:

- **The `Download .html` export actually works.** It previously baked open
  windows in as dead, empty markup — no content, no event listeners, duplicated
  on load. It now exports a clean document with your session embedded.
- **Windows cascade** instead of stacking on top of each other, stay clear of
  the toolbar, and can never render above it.
- **You can see which window is focused.** The active-window styling existed in
  the code but was never actually drawn.
- **Status messages are visible** — they used to render behind the toolbar.
- **Locking works on every window type**, not just notes and sticky notes.
- **Touch and pen support** — windows previously could not be moved at all on a
  tablet or phone.
- **WCAG AA contrast** across 84 elements in both themes.
- The calculator respects operator precedence (`2+3*4` was returning 20).
- Keyboard shortcuts, focus rings, screen-reader labels, `prefers-reduced-motion`,
  and a responsive toolbar that fits a phone screen.
- **Removed:** the Calendar window, and the long-dead Drawing window.

**v3.0.1–3.0.4** fix sticky notes created before v3.0 staying dark after
switching to light mode, restore the hover and active highlight on the Calc,
Clock, Log, Theme and Search buttons, give dragging a window visible feedback
in light mode, stop a sticky note's border pulsing on every focus change, make
a window properly translucent while it is being dragged, and add one-click
**Copy** and **Reset** buttons to the sticky note toolbar.

## What's New in v3.1

**A big canvas.** `Canvas` in the toolbar turns on a work surface three screens
wide and three tall, so a session can be laid out rather than stacked.

- **Off by default.** While it is off, the app behaves exactly as it did
  before — the view is the identity transform, so window coordinates are the
  same numbers they always were and old sessions are untouched.
- **Pan** by dragging the empty background, middle-dragging, holding `Space`
  while you drag (only when you aren't typing), or with the wheel.
  `Shift`+wheel pans sideways.
- **Zoom** with `Ctrl`+wheel or a trackpad pinch, around the pointer.
- A **zoom widget** zooms, fits every open window on screen, or snaps back to
  100% — `Ctrl+Shift+=`, `-`, `9`, `0` do the same.
- An **overview map** shows every window and where you are looking. Click or
  drag it to jump.
- Turning the canvas off **pulls any off-screen window back into view**, so
  nothing can be stranded out there.

Resizing also changed: the browser's native corner ran at the wrong speed once
a zoom existed, so a custom grip replaces it everywhere. That also restores
resizing on touch devices, which never had it — the native corner is unusable
with a finger and was already disabled there.

See [CHANGELOG.md](CHANGELOG.md) for the full list.

---

## What's New in v4.8.1

**Fixes for ways to lose notes, plus Undo.**

A title, note or task that went past its length cap could stop the whole session from opening. Now the over-long item is shortened instead, and the editor stops typing at each cap. A mistyped passphrase on an encrypted import no longer changes this browser's session key. A second tab open on the same session stops saving and asks which version to keep, so the two tabs no longer overwrite each other. Closing a window or clearing a note can be undone for 10 seconds. Passphrase errors now appear inside the dialog instead of in browser pop-ups.

See [CHANGELOG.md](CHANGELOG.md) for the full list.

---

## What's New in v4.8.0

**Same-origin exposure, stronger new passphrases, and the headers the docs already described.**

With Protect off, notes are still encrypted with the browser's device key. On a normal website that key sits in IndexedDB for the whole origin, so other pages on that site can decrypt the session. CB App now says so and offers a passphrase. Choosing one deletes the device key after the passphrase envelope is saved. Opening the file from disk (`file://`) does not show that notice. Sessions saved by v4.7.0 still open.

A new passphrase has to be at least 12 characters. One you already use still unlocks, even if it is shorter. New backups and saves use PBKDF2-SHA256 at 600,000 iterations. An older envelope marked 210,000 iterations still opens and is re-sealed at 600,000 the next time it saves.

`vercel.json` in this repo sends the Content-Security-Policy (including `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `nosniff`, `Referrer-Policy: no-referrer`, and a Permissions-Policy for camera, microphone, and geolocation. Those headers apply to `/` and to `/cbapp.html`. The project is static: Vercel does not install or build, and `/` serves `cbapp.html`. The site is live at https://cbapp.phbeks.com. https://phbeks.com/cbapp.html redirects to https://cbapp.phbeks.com/cbapp.html.

Importing a file that is not an encrypted backup asks before it replaces the session.

The public host is **https://cbapp.phbeks.com**.

---

## What's New in v4.7.0

**Your session is encrypted even without a passphrase.** With Protect off, the
session used to sit in `localStorage` as plain JSON. Now the browser generates
a random AES-GCM device key once, keeps it in IndexedDB (`cbappDeviceKey`) as
non-extractable (page scripts can use it but can't read it out), and every
save is encrypted with it, in the same envelope the passphrase path uses.
Setting a passphrase works exactly as before, and a session saved by an older
version is encrypted on its first save. Without a passphrase this protects the
stored data from anyone reading the profile's files, not from someone using the
same browser profile. If browser data is partly cleared and the key is lost,
the saved session can't be decrypted, so keep a Backup.

---
## What's New in v4.2.0 – v4.6.4

**A phone layout** — see [Two shapes](#two-shapes). Until now the app was
shaped for one screen: on a phone the toolbar's twenty buttons wrapped into
four rows and ate a quarter of the display, and the 557px windows underneath
put their own close and minimise buttons past the right edge with no way to
reach them.

Building it turned up four bugs that were never phone-specific:

- **Every note in the app clipped its own word count.** The height arithmetic
  summed the window chrome from constants and omitted three 10px flex gaps, so
  every note was 30px shorter than its own contents — invisible, because
  windows are `overflow: hidden`, with no scrollbar to say so. It only became
  *noticeable* on a phone, where the same 30px is a much larger share of the
  window.
- **A restored note was capped to the size of the screen instead of the
  canvas**, hiding the bottom of it. A `ResizeObserver` usually raced in and
  corrected it afterwards — which is why it looked intermittent, why resizing
  the window appeared to fix it, and why it reproduced on a real phone and on
  no emulator.
- **The minimap's blocks stopped tracking the world after a viewport change.**
  They kept their old pixel positions while the map around them was rescaled,
  so rotating a phone put every block in the wrong place until you touched a
  window.
- **Reset wiped the layout** along with the theme.

Also in this release: pinch-to-zoom on the canvas, a minimap sized for a phone,
a keyboard-scrollable calendar list, and a lint pass that took the project from
eleven standing warnings to zero — now gated, so the next one fails the check.

Testing grew with it: both phone orientations are gates now rather than
courtesy runs, alongside a layout suite that asserts no window ever hides its
own contents, and pixel baselines for each shape.

**v4.2.1** fixes the one thing none of that caught. Safari on iOS zooms the
whole page whenever a focused text field's computed font-size is under 16px,
and the zoom stays after the field is dismissed — so the first tap into the
passphrase box left the app rendered wider than the screen with its right-hand
edge, and that modal's own Unlock button, off it. Every field is 16px in the
phone shape now (`user-scalable=no` was not on the table; pinch-zoom is an
accessibility right), and the line-number gutter moved with the textarea it
numbers. It also stops the search panel covering the toolbar sheet, which both
now share the bottom edge.

Chromium does not zoom, so the entire suite passed while a real iPhone was
unusable. There is an `iphone` project on WebKit now, and it found the
search-panel collision on its first run.

**v4.2.2** moves the Download chip into the toolbar sheet on a phone, as a
full-width row at the bottom of *Session* — the bottom edge had the sheet, the
lock button and the chip all competing for it, and the chip is the least urgent
of the three. It also shows the version there, legibly, instead of as a 10px
suffix in a corner.

It also fixes the window title-bar controls — rename, minimise, freeze and
close — which failed WCAG AA contrast. They used a dim token measuring 4.52:1
on the dark title bar: over the 4.5 line by two hundredths, close enough that
axe passed it on Chromium and failed it on every WebKit build. In light mode it
was far worse, and nothing was catching that because the accessibility suite
only ever scanned dark. They are full-contrast now and that suite runs on every
project again — 72 checks across six, where it had been 12 on one.

**v4.2.3** makes the minimise button visible on an iPhone. It used U+1F5D5, a
bare astral symbol with *text* rather than emoji presentation, and iOS ships no
font covering it — so the button rendered as empty space over a touch target
that went on working perfectly. Invisible and fully functional is the hardest
kind of missing. It is `−` (U+2212) now, which every platform can draw and
which pairs with the `×` already used for close.

**v4.2.4** gets the on-screen keyboard off the note you are typing into. A
full-bleed window keeps its controls along its bottom edge — the format row and
word count on a note, the Log button, the calculator's last row — and on iOS
the keyboard landed on exactly those. Android was never affected, which is the
whole shape of the bug: `interactive-widget=resizes-content` makes the keyboard
shrink the layout viewport there, so the existing CSS already had the right
number. iOS Safari ignores that hint — the keyboard is an overlay and
`window.innerHeight` never moves.

The difference between the two viewports *is* the overlay
(`innerHeight - visualViewport.height - offsetTop`): ~0 on Android, the
keyboard's height on iOS, one formula with no platform branch. Pinch-zoom
shrinks the visual viewport too, so anything but scale 1 is ignored — this app
permits zoom on purpose, since v4.2.1 fixed tap-zoom by raising the font size
rather than by locking the page down.

**v4.3.0** gives the app a home-screen icon and brings the calendar window back
into line with everything around it.

Saved to a phone's home screen, CB App had no icon of its own: iOS used a
screenshot of whatever happened to be on screen, Android scaled up the 24px SVG
pencil favicon. The icons cannot be files — this app is opened from `file://`
with nothing serving alongside it — so every one of them travels inside the HTML
as a base64 PNG: three `apple-touch-icon` rungs in `<head>`, and 192/512 plus a
512 maskable in a manifest that is assembled at runtime and linked as a `blob:`
URL. The art is generated by a script, not hand-written.

The calendar's *engine* is untouched — the store, the recurrence maths, the
alert scheduler and every id in the window are the same. Its surface had quietly
grown its own dialect: nine buttons with no `:hover` rule in an app whose
buttons are all pills that light up, ✏️ and 🗑 boxed as row actions where the
Log window uses bare glyphs, the search row sharing a class with the heading
below it, and the one scrolling region in the file that never got the shared
accent scrollbar. 🗑 also had to go on its own merits: U+1F5D1 is another bare
astral symbol with text presentation, the same trap as v4.2.3's minimise button.

Two things it fixes rather than restyles. The window opened 64px underneath the
floating toolbar on a 720px-tall screen — which is exactly where the add/edit
form's Save and Cancel sit, so the toolbar was eating the clicks; its height is
clamped now to the band it is placed in. And nothing in this window had ever
been measured for a finger: cells and controls are 42px on a phone, and on a
landscape phone, where a month grid and an agenda cannot both fit in 309px, the
cells drop to 32px and the month bar sticks to the top of the scroll.

**v4.4.0** fixes a layout that a narrow browser window used to eat, and teaches
the calculator to do time.

Split a Chrome tab, snap the window to half the screen, or drag its edge in, and
every open window slid toward the top-left corner and stayed there — widening it
again gave nothing back. The clamp that pulls windows into view on a resize is
correct; what was wrong is that it wrote its result into the only record of
where the window was, so each resize overwrote the layout with a squeezed copy
of itself. Position and intent are separate fields now: the clamp reads the
user's position and never writes it, which makes it a projection rather than an
edit — idempotent, and reversed the moment the width comes back.

The calculator works in durations as well as numbers, because `7:30 - 6:15` was
being done by hand in minutes and converted back. Values carry a unit:
`time ± time` is a time, `time × num` and `time ÷ num` are times, `time ÷ time`
is a plain count, and the four combinations with no meaning (`8:00 + 2`,
`0:30 × 0:30`, `3 ÷ 0:30`, `√1:30`) are refused with a sentence rather than
guessed at. Answers come with both readings — `1:15 (1.25 h)` — so a timesheet
field and a clock reading never need a second calculation. `90m` and `1.5h` are
accepted as input, and `h:mm:ss` because a stopwatch produces it. The `0` key
gave up its double width for a `:` key, which is otherwise unreachable on a
touch keypad. Expressions with no time in them are unchanged to the digit.

**v4.5.0** turns the Calculator into five calculators, picked from a **Type**
dropdown at the top of the window — the same control the Clock uses, for a
better reason: the toolbar has no room for five more buttons.

- **Standard** — the expression calculator, times included.
- **Time Card** — a start, an end and a break in minutes, with a running list
  and a total in both `h:mm` and decimal hours. An end before the start is read
  as overnight, so 22:00–06:15 is 8:15 and not a negative number; a break longer
  than the shift is refused rather than added, because a negative row in a total
  someone gets paid from is the worst thing it could do.
- **Energy Cost** — watts, hours per day, days and rate per kWh, returning the
  kWh used, the cost, and what that is per day and per year.
- **Ohm's Law** — fill in any two of V, I, R and P and the other two are solved
  *and written into the empty boxes*. All six pairs are written out rather than
  derived; the square-root cases do not fall out of a generic solver and getting
  one wrong is silent.
- **Liquid Volume** — US and imperial gallons, litres, millilitres, quarts,
  pints, cups, fluid ounces and cubic metres, any one to any other. Both gallons
  are named: "gallon" alone is a 20% error between the two systems.

Enter submits whichever panel you are standing in. The chosen type and the Time
Card's rows ride the session, Protect and Backup; field values do not. A saved
type this build has never heard of opens on Standard rather than showing an
empty window.

**v4.5.1** gives each of those calculators its own history list. v4.5.0 shipped
one shared scrollback on the theory that a shift total, an energy cost and a
conversion in the same list was useful — and it is not, because the list sits
directly beneath the panel with nothing between them, so a row from the
expression calculator reads as the Energy Cost fields' own answer. Rows are
stamped with the calculator that produced them, the view is filtered to the one
showing, and the heading above the list names it. Clear History clears what is
on screen rather than the four lists you cannot see.

**v4.5.2** fixes what the Time Card's clock looked like. The start and end are
`input[type="time"]`, which Chrome draws as hour / minute / AM-PM segments with
a literal space before the meridiem — and in the app's monospace face every one
of those advances is the widest the font has, so it read as `09:00  AM` with
gutters in it, native picker included. Those two fields render in the UI font
now; everything else in a calculator panel stays monospace. The same release
stops the runtime web manifest logging two warnings on every open: its URLs are
absolute rather than relative (a relative URL in a manifest resolves against the
manifest's own `blob:` URL, where there is no directory to walk up from), and
from `file://` the manifest is not installed at all, since an install prompt
needs a secure origin that `file://` can never be.

**v4.6.0** cuts the layouts back to the two there are supposed to be, and
fixes two things a width sweep turned up on the way. The toolbar is
`width: max-content` — 940px with today's twenty buttons — and centred, so
below about 956px it did not shrink, it overhung: at 721px its left edge
measured −109px, with the whole Create group off the side of the screen. It
wraps below 1000px now, the bar's own width plus margins rather than a device
size. And it sits at `bottom: 56px` rather than 10px, clear of the band the
lock button, the minimised chips and the download chip stand in — all three
are drawn above it, so between 1001 and about 1318px the download chip had
been covering **Canvas** and **Reset** outright. iPads are tested from this
release too, on both sides of the 720px boundary: nine Playwright projects.

**v4.6.1** gets the top of the app out from behind the system clock. On an
installed iPhone the viewport is `viewport-fit=cover` and the status bar is
translucent, on purpose — the desk background runs to the top edge rather than
stopping at a grey band — which makes the safe-area inset load-bearing. A
full-bleed window is offset by `--stack-top`, and that was the height of the
window-tab strip, which only exists once there is a second window to switch
between. With one window open, the shape every fresh install starts in, it was
zero: the title bar and the close button were drawn under the clock and the
battery. The inset is a floor under that variable now, and windows are inset
on the left and right too, for the same notch turned sideways. The three
insets are named in custom properties so the test suite can fake a notch —
nothing emulates one, which is why this was only ever findable on a real
phone.

**v4.6.2** gives the canvas its pinch back on an iPad. Pinch-to-zoom is two
halves: the app's handler, which tracks two touch pointers and was never
phone-only, and `touch-action: none` on the canvas layer, which stops the
BROWSER acting on the same two fingers first. The second half was keyed on
the phone LAYOUT — and an iPad is 810px wide in portrait and takes the
desktop layout by design, so it never matched: the app scaled the world while
Safari scaled the page on top of it. The gate is `any-pointer: coarse` now,
which asks whether a finger exists rather than whether this is a phone. iOS
Safari needed both halves separately — it raises non-standard `gesture*`
events for a pinch and will scale the page from those too — so those are
refused on the canvas layer, and only while the canvas is on. Pinch-zooming
the page itself, on the windowed desk, is untouched.

**v4.6.3** is three things seen rather than driven, all reported from real
hardware. The canvas dot grid keeps a fixed 1.5px dot radius while its spacing
scales with the zoom, so zooming out packs the pattern instead of shrinking it
and the visible density climbs as 1/zoom² — calm at 100%, stipple at 62%. It
fades as it packs now, easing to a 0.15 floor at the 25% minimum, because a
canvas with no grid at all stops reading as a canvas. The collapsed mobile
toolbar was drawing two 44px boxes edge to edge, the panel around its own ☰
button, which reads as a square scribbled on the icon; the container gives up
its skin when collapsed and the button IS the FAB, round to match the lock
standing beside it. And Safari on iOS and iPadOS draws an empty
`input[type="time"]` as nothing at all, where Chrome draws greyed `--:--`
segments — so the Time Card's Start and End were two blank rectangles until
they were tapped. There is no `::placeholder` for a time input, so the hint is
ours: laid over the field, and gone the moment it has a value or takes focus.

**v4.6.4** adds a fifth row to the clock's timezone list: **Zulu (UTC)**, under
Pacific and following the same 12/24 selector as the rest. It is computed
differently from the four above it — the US rows round-trip through
`new Date(now.toLocaleString(...))`, while Zulu reads straight off the instant
with `timeZone: "UTC"`, so there is no offset arithmetic to get wrong and it
stays right across a DST boundary. The clock's default height goes 506 → 526 to
pay for the row without handing WebKit a scrollbar Chromium would absorb.

> **Between v3.1 and v4.2.0**, the Calendar returned (v4.0.0, rebuilt so its
> events ride Protect and Backup), Backup became always-encrypted, and the
> corner lock button and first axe-core pass landed in v4.1. See
> [CHANGELOG.md](CHANGELOG.md).

---

## Technical Notes

- **Single file** — The entire application (HTML + CSS + JavaScript) lives in one `~707KB` file, with no build step.
- **Persistence** — Uses `localStorage` under the key `notepadSession`, always encrypted: with a non-extractable device key kept in IndexedDB (`cbappDeviceKey`) by default, or with your passphrase when Protect is on. On a shared website the device key does not stop other pages on that site from reading the session; a passphrase does, and setting one deletes the device key.
- **Download behavior** — "Download CB App" writes a pristine, *blank* copy of the app. It carries no session, so opening a copy can never touch what is already saved in your browser. Use Backup + Import to move content.
- **Backup format** — AES-GCM-256 over a PBKDF2-SHA256 key (600,000 iterations; 210,000-iteration files from older builds still open), with a fresh salt and IV per file. There is no plaintext backup path.
- **HTTP headers and deploy** — `vercel.json` sets CSP (the meta policy plus `frame-ancestors 'none'`), `X-Frame-Options: DENY`, `X-Content-Type-Options: nosniff`, `Referrer-Policy: no-referrer`, and `Permissions-Policy: camera=(), microphone=(), geolocation=()`. A meta tag cannot set `frame-ancestors`. The same headers are on the `/` route and on `/(.*)`, so `/` and `/cbapp.html` both get them. The file tells Vercel this is a static directory: no framework, no install, no build, output `.`. `/` serves `cbapp.html`, which stays at the repo root. The site is https://cbapp.phbeks.com. https://phbeks.com/cbapp.html redirects to https://cbapp.phbeks.com/cbapp.html.
- **Window limit** — 25 windows. A session containing more restores what fits and reports what was skipped.
- **Browser support** — Works in any modern Chromium-based browser. Best experience in Chrome/Edge.

---

## Developing

This repository is the home for CB App. Lint and tests run against `cbapp.html` at the repo root. There is no site build.

```bash
npm install
npx playwright install
npm run lint
npm run test:cbapp-security
npm run test:cbapp          # desktop Chromium
npm run test:cbapp:all      # every Playwright project
npm run test:cbapp:a11y
npm run test:cbapp:visual   # win32 baselines; see tests/cbapp-visual.spec.ts
```

`npm run test:cbapp:all` is the release gate: desktop, mobile, mobile-landscape, iphone, iphone-se, ipad, ipad-small, firefox, and webkit. Read the summary counts. With the line reporter, a failure and a skip can look alike in the tail.

The pixel baselines under `tests/cbapp-visual.spec.ts-snapshots/` were recorded on Windows (`*-win32.png`). A run on another operating system looks for its own snapshot names and does not replace those files. Do not pass `--update-snapshots` from Linux or macOS.

The release notes for doing that work are in `.claude/skills/deploy-cbapp/SKILL.md`. Merging to `main` publishes to https://cbapp.phbeks.com.

## File Structure

```
cbapp/
├── cbapp.html                 # The complete application (v4.8.1)
├── vercel.json                # Static deploy (no build) and security headers
├── package.json               # Lint and Playwright scripts
├── playwright.config.ts
├── eslint.config.mjs
├── CHANGELOG.md               # The only changelog
├── README.md
├── scripts/
│   ├── cbapp-security-check.mjs
│   ├── make-cbapp-icons.mjs
│   └── cbapp-icons.json
├── tests/
│   ├── cbapp.spec.ts
│   ├── cbapp-a11y.spec.ts
│   ├── cbapp-visual.spec.ts
│   └── cbapp-visual.spec.ts-snapshots/   # Windows (win32) baselines
└── .claude/skills/deploy-cbapp/SKILL.md
```

---

## License

This project is provided as-is for internal and personal use.

---

**CB App v4.8.1** — A self-contained productivity workspace that just works.
