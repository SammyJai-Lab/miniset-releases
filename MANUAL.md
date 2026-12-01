# miniset — User Guide

miniset turns Ableton Live 12 into a stage-ready setlist machine: label songs and
sections in your arrangement, then run the show from any browser — phone, tablet, or
laptop — with mixer control, lyrics, and OSC for hardware controllers.

Nothing to install on the devices; they just open a web page.

---

## Installation (the .pkg)

Two ways to run miniset: the **installer** (recommended — nothing else needed)
or straight from the repo with Node.

### Installer (macOS 13+)

1. Double-click the downloaded `miniset-<version>.pkg` (from the
   [Releases page](https://github.com/SammyJai-Lab/miniset-releases/releases/latest)).
   Review the license, agree, install. It puts **miniset.app** in
   `/Applications`, the **Remote Script** in
   `~/Music/Ableton/User Library/Remote Scripts/miniset`, and a private copy
   of the Node runtime *inside the app bundle* — nothing goes into
   `/usr/local`, your shell PATH, or any other software.
2. In Live: **Settings → Link / Tempo / MIDI → Control Surface: miniset**,
   then (re)start Live.
3. The menu-bar app manages everything:

   | Menu item         | What it does                                                    |
   |-------------------|-----------------------------------------------------------------|
   | status line       | stopped / starting / running (port) / Live connected            |
   | Open Web UI       | opens <http://127.0.0.1:8799> in your browser                   |
   | Start/Stop Server | runs the bundled server (auto-restarts if it crashes)          |
   | Start at Login    | registers the app as a login item (System Settings → Login Items) |
   | Uninstall miniset…| removes app + Remote Script + receipts (data kept by default)  |
   | Quit miniset      | stops the server and the menu-bar app                           |

   The menu-bar icon's color is the same story as the web UI dot: gray =
   stopped, yellow = running but Live not connected, green = Live connected,
   red = server failed.

   Quitting Live (or closing the set) flips the icon to yellow within about a
   second and the status line reads "waiting for Live" — the server keeps
   running and reconnects automatically the moment Live comes back.

### Uninstalling

Either double-click **`Uninstall.miniset.pkg`** (attached to every release) or use the app's
**Uninstall miniset…** menu item (it can also delete your data). The
uninstaller refuses to run while Live is open. By default it keeps your data:

| Location | Uninstalled? |
|----------|--------------|
| `/Applications/miniset.app` (incl. bundled Node) | removed |
| `~/Music/Ableton/User Library/Remote Scripts/miniset` | removed |
| installer receipts (`pkgutil --pkgs`) | forgotten |
| `~/.miniset` (settings + setlists) | **kept** (menu-item uninstall offers deletion; the pkg never deletes it) |
| `miniset/` folders next to saved Live sets | **kept — they're your project files** |

The uninstall pkg leaves one receipt behind — `com.miniset.uninstall.scripts`
— because an installer cannot forget its own package mid-install; run the
app-menu uninstall once or `sudo pkgutil --forget com.miniset.uninstall.scripts`
to clear it. On another person's Mac the pkgs are ad-hoc signed: Gatekeeper
will ask you to confirm (right-click → Open) the first time.

### From source (developers)

miniset is proprietary software, licensed and not sold; each installer package
carries the full source of the app it installs. A source checkout runs the same
server without the app wrapper:

```sh
npm run install-remote   # copy the Remote Script (re-run after script changes)
npm run control
```

---

## 1. Starting up

1. **Open Live** with your set. The `miniset` control surface must be enabled once:
   Live **Settings → Link / Tempo / MIDI → Control Surfaces → miniset**.
2. **Start the server** — launch **miniset.app** (menu-bar icon), or from a
   source checkout run `npm run control`.

3. **Open the UI**: <http://localhost:8799> on the Mac, or `http://<mac-ip>:8799`
   from any device on the same Wi-Fi. (OSC clients: UDP port 39991.)

The dot in the top-right corner tells you how the connection is doing:

| Dot  | Meaning                                                          |
|------|------------------------------------------------------------------|
| green | Script alive **and** Live API bound — everything works           |
| amber | Script alive but Live API not bound — reopen/reselect the set    |
| red   | No signal — Live closed, control surface disabled, or the server started before Live (restart the server) |

More detail (cue count, track count, actions sent) lives in **Settings → Live bridge**.

The header tempo dims to `— bpm` while no Live is connected (the number would
be a fiction); it comes back with the next bridge signal. One tradeoff: a tempo
set over OSC alone, with zero bridge signal, also shows dim.

> **macOS privacy prompt (one time)**: the first time Live opens a set that lives in
> Downloads, Documents or Desktop, macOS asks once for folder access. Click
> **Allow** — the web UI stays responsive while the dialog is up, and the set
> finishes loading right after.

> **Tip for stage**: keep Live in the foreground on the Mac. In the background macOS
> throttles its timers and everything gets sluggish.

---

## 2. The views

Tap **Tab** to cycle views. The lock button (🔒 / **Shift+L**) freezes all control —
only the lock key keeps working. Great before handing a tablet to a singer.

### Setlist

Your show in play order.

- **Tap a song** → jump to it (respects the jump mode; with *Safe mode* on, jumps
  while playing ask for confirmation).
- The **active song expands** into its sections — tap a section to jump straight
  into it. Each section shows its description, badges (`LOOP ×n`, `PAUSE`, `SKIP`,
  `END`), transition targets (`→ Chorus`) and duration.
- **⟳ on a song** loops the whole song; **⟳ on a section** loops just that section.
  Tap again to release. The button lights up teal while its loop is active.
- A queued song is marked **★**; the footer shows **J** (jump now) / **C** (cancel).
- Footer: song count, total set time, set name, plus **⟳** (loop), **play/pause**,
  and **Edit**.

**Edit mode** (footer → *Edit*): reorder songs (↑ ↓), drop them from the program
(✕) — they move to an *excluded* list you can add back from (＋) — *Restore full
order*, *Copy titles* (setlist as text, paste it anywhere), *Save setlist…* (name it;
reload it later under Settings → Saved setlists).

**⌘K / Ctrl+K** opens the quick-jump dialog: type any part of a song name,
description, or tag, **Enter** jumps to the first hit.

### Performance

One glanceable screen for while you play. The **⚙ gear** toggles modules on/off
(per device — your phone can differ from the drummer's):

- **Song info** — title (in its color), description, duration, *N songs left*, tags
- **Section info** — current section + description, with ◀ ▶ to step sections
- **Next / queued** — next song and section; queued target with *Jump now* / *Cancel*
- **Song progress** — colored segments per section (tap one to jump there); thin bar
  = progress within the current section
- **Quick-play** — one-tap buttons for every `>>`-marked section (drops, hits…)
- **Bars.beats + times** — 4.3 with beat dots, remaining time in song / set
- **Lyrics inline** — previous / current / next line; tap for the full lyrics view
- **Patches** — current guitar/processor snapshot (from a `+PATCHES` track) plus
  `→ next snapshot · N bars` countdown, exactly like the lyrics module
- **Transport** — ⏮ ▶/❚❚ ⏭, ⟳ loop, 🎹 metronome, and **GO**

**GO is the one-button brain**: playing with something queued → jump to it;
playing in a loop → escape the loop; stopped at a song's end → next song; stopped
anywhere else → play; otherwise → next section.

A status strip appears for count-ins (with beats remaining), pauses at `+PAUSE`
locators, and active loops (`LOOP ×3`).

### Mixer

Personal monitoring, Ableton-style. Pick a **bus** from the tabs — **MAIN** (the
house mix) or any **return track** (in-ears bus) — then every channel is a fader
strip:

- **MAIN strips** control channel volumes, with **M** / **S** mute & solo.
- **Bus strips** control each channel's *send into that bus* — your personal mix.
  **M** there zeroes just that send (it remembers the level and restores it on
  unmute).
- **Grab a fader anywhere**: press anywhere on the track and drag — the level
  moves relative to where it was, no jump to the press point. A quick clean
  click on the track sets the level to the click position.
- **Double-click a fader** snaps it to unity (0 dB).
- Faders show **dB**; the bus master strip (first strip) is admin-only, as are the
  **Groups** section below (mute / solo / volume / **Fade** — 5-second fade to the
  slider value — and **↩** to fade back).
- **Pull several channels at once**: hit **▤ select** (or ⌘/ctrl-click strips) and
  pick channels — on a phone, long-press a row. Grab any selected fader and every
  selected channel moves by the same amount **relative to its own level**
  (each clamps at the ends, so channels never trade places). On a phone with 2+
  picked, the strip column becomes an **"N channels" group fader** whose readout
  shows the live delta in dB. **M** / **S** on a selected strip apply to the whole
  selection (majority rule), double-tap-to-unity is disabled while a strip is
  multi-selected, one **⌘Z** undoes the entire group move, and a bus switch or
  **Esc** clears the selection.

External moves (someone else's fader, running fades) animate in the UI in real
time, but never fight your finger while you're dragging.

**Scenes** (admin, below Groups): snapshot the whole console — every channel's
fader/mute/solo/pan/sends, returns, master and group levels — under a name, and
recall it later with one tap on its chip. Saving again under the same name
overwrites in place; ✕ deletes. Recall replays only the values that differ, so
switching scenes mid-show sends a small burst, not a full reset. Scenes are
saved per project (`miniset/scenes.json` next to the `.als`).

**Backups** (Settings → Backups, admin): every save of *settings*,
*permissions*, *performance presets* or *scenes* first copies the previous
file into the backup history — the 10 most recent per file, newest first.
**Restore** swaps a backup back in as the live config; the current file is
backed up first, so a restore can itself be undone.

**Settings → Mixer → hide tracks** lists every track as a tree table mirroring
the Live group hierarchy (groups indented over their members). Tick a track to
hide it from every mixer screen — handy for utility lanes (MIDI automation,
`+OSC` triggers). Ticking a **group hides its whole branch**; a half-hidden
branch shows as *part hidden*. The list is saved with the Live set (in the
`miniset/` folder next to the `.als`), so it survives server restarts and is
shared by every device on the project.

### Lyrics

Name a track e.g. `Lead Vox +LYRICS` and put **one clip per line** (the clip name
is the lyric). The current line follows the playhead; past lines dim.

- Multiple singers/tracks → tabs
- **▲ ▼** (or `,` `.`) step lines, **📌 pin** holds a line manually (e.g. to free-run
  a chorus), **tap any line** to pin to it
- Auto-scrolls; if you scroll manually it leaves you alone for ~4 s. **B**
  re-centers on the current line.

### Guitar patches / snapshots

For MIDI-automated gear (modelers, synths, harmonizers…), name the automation
track with **`+PATCHES`** — e.g. `2 Sammy GTR Automation +PATCHES`. Every **named
clip** on that track becomes a patch change at its timeline position:

- The performance view shows the **current patch** big, and `→ [SN] Heavy · 12 bars`
  counting down to the next one — so you always know what your guitar is about
  to turn into.
- The clip name is displayed verbatim — name your clips what you want to read
  on stage (`[SN] Lead`, `Verse — Clean+Delay`, …). The MIDI inside the clip does
  the actual program change; miniset only mirrors the timeline.
- Empty-named clips are ignored (use them for pure MIDI housekeeping).
- OSC: `/patches/<track-slug>/current` and `/patches/<track-slug>/next`
  (e.g. `/patches/2-sammy-gtr-automation/current`).

### Performance presets (saved in the Live set)

Every player can have their own performance screen — Sammy sees his guitar
automations, the synth player sees theirs, FOH sees timings. Presets come from
two places, with identical semantics: a track in the Live set, or **shared
templates created right in the browser** (see below).

**Clip presets** live in the Live set itself (they travel with it): make a
track named e.g. `Perf Presets +PRESETS` and add **one clip per preset**, named:

```
Sammy {patches: Sammy GTR; modules: song,section,patches,transport}
Leo   {patches: Leo Synth; lyrics: Leo}
FOH   {patches: none; modules: progress,bars,transport}
```

- **patches / lyrics**: comma-separated name fragments (case-insensitive
  substring match against track names), `all` (default) or `none` — controls
  which automation/lyrics tracks that person's performance view shows.
- **modules**: which modules appear — `song, section, next, progress,
  secprogress, quickplay, bars, clock, lyrics, transport, patches, metro`.
  Omit it to let each device keep its own ⚙ choices.

**Shared templates (✎)**: any device — admin or person — can author
presets in the browser. Open the ⚙ gear in the performance view and tap the
**✎** chip in the preset row to create or edit a template (name, modules,
which patches/lyrics tracks it shows). Templates are **shared**: they are
stored on the server next to the Live set (per-project `perfPresets.json`,
like settings and permissions), so every device sees them, can recall them,
and can edit or delete them — no Ableton access required. A template with the
same name as a `+PRESETS` clip takes precedence over it.

**Recall**: a device automatically gets the preset named after it (set your
device name in Settings — the same names as the mixer permissions). The ⚙ gear
menu also lists every preset for manual switching, plus **auto** (back to
name-matching). Ticking/unticking modules in the gear overrides the preset on
that device; **↺** clears those local overrides.

### Settings

**Branding** — make it yours (see §2a below): app name, theme, accent color,
icon, and the macOS .app icon.

**Playback** — *Jump mode* (see §4), autoplay on jump, auto-jump to next song,
always stop at song end, restart song before jumping back, stop instead of pause,
keep playing on queued jumps (bridges STOP locators), disable loop when jumping,
re-enable automation on jump, back to arrangement on jump, and *Safe mode*
(confirm jumps while playing).

**Count-in** — before section jumps, seek N bars early and count in; optionally
solo the click during it.

**General** — default view, beats per bar, **Device name** (see §5), 24-hour clock,
**Saved setlists** (Load / delete).

**Live mode** (macOS host only) — the gig profile for the Mac running Live:
Do Not Disturb for the set and no sleep mid-song.

- *Focus on / Focus off* — miniset ships two **signed shortcuts**
  (`miniset Live Focus On/Off`). Press **Add to Shortcuts**: Shortcuts opens its
  import sheet and you press *Add Shortcut* **once**. macOS gives apps no way to
  create a Focus or to switch one behind Shortcuts' back, so that single click
  is the whole setup. Once the shortcut is in Shortcuts the button turns into a
  greyed **Added ✓** (the server asks `shortcuts list` — no app update needed),
  and *Turn on* / *Turn off* run it. The shortcuts are ordinary Shortcuts, so
  they also work from a keyboard shortcut, a Stream Deck/Flic pedal, the menu
  bar or Siri.
- *Keep this Mac awake* — starts `caffeinate -dimsu` while the toggle is on
  (display, idle, disk and system sleep stay off) and stops it when the server
  exits. Works independently of Focus.

Anything that fails (import denied, a shortcut edited into an error, Focus not
available) is reported under the card, verbatim, so a bad import never sits
silently in "did it work?" limbo.

**App update** (macOS host only) — one place to see whether a newer release
exists and to install it without leaving the app. Opening Settings checks the
newest GitHub release (throttled to every 10 minutes); **Check for updates**
forces it. When a newer `miniset-<version>.pkg` is published, **Install**:

1. downloads the pkg to a temp folder (progress shown on the card),
2. drops the quarantine flag on that download,
3. runs `installer` through one macOS admin prompt,
4. restarts miniset.app itself.

What it deliberately does not do: install silently — the admin prompt is the
confirmation, and **Live keeps playing through the whole thing**. It also does
not touch the Max device inside an existing Live set (the update replaces the
app and the Remote Script, not the `.amxd` saved in your set — re-drop the
device if a release changes it). The card exists only in the installed macOS
app: the Max device and a source checkout (`npm start`) hide it and never call
GitHub.

**Live bridge** — health readout: node alive, API bound, cue points, tracks,
actions sent, tempo, version.

### Branding

Settings → **Branding** renames and re-skins the web UI — the tab title, the
favicon / home-screen icon, the browser chrome color, the color theme, and the
footer credit (`<your name> by Lazy Perfectionist Studios`).

- **App name** — what the browser tab, home-screen bookmark and footer show
  (blank = *miniset*, max 48 chars).
- **Theme** — `default` (dark), `contrast` (pure-black stage mode with maximum
  text contrast), `light` (daylight).
- **Accent color** — any color picker value; overrides the theme's accent.
  *theme default* clears it.
- **Icon** — upload a PNG, JPEG or SVG (≤ 2 MB). It becomes the favicon and the
  iOS/Android home-screen icon on every connected device. **PNG or JPEG works
  best**: SVG only renders in the browser, not as a home-screen or .app icon.

Like every setting, branding is **saved with the Live set** (the `miniset/`
folder next to your `.als`); with no set open it falls back to the global
`~/.miniset` store — perfect for per-project identities.

**The macOS .app icon** — *Apply* rebuilds `/Applications/miniset.app`'s
`AppIcon.icns` from the uploaded PNG/JPEG and refreshes Finder. The first run
backs the original icon up; *Restore original* puts it back. If the app is
root-owned (a .pkg install), the button shows a one-line `sudo` command to run
in Terminal instead:

```
sudo bash /Applications/miniset.app/Contents/Resources/app/tools/set-app-icon.sh ~/.miniset/icon.png
# or, manually, for any image and any bundle:
/Applications/miniset.app/Contents/Resources/app/tools/set-app-icon.sh <image.png|jpg> [/Applications/miniset.app]
/Applications/miniset.app/Contents/Resources/app/tools/set-app-icon.sh --reset   # restore the original icon
```

---

## 3. Keyboard shortcuts

| Key | Action |
|-----|--------|
| `Space` | play / pause |
| `Shift+Enter` | play |
| `→` / `←` | next / previous song (**→ also escapes a loop** while looping) |
| `Shift+→` / `Shift+←` | jump ±1 bar |
| `Alt+→` / `Alt+←` | jump ±1 beat |
| `↓` / `↑` | next / previous section |
| `L` | loop toggle (current section/song) |
| `Shift+L` | lock / unlock the UI |
| `J` | jump to queued · `C` cancel queue |
| `G` | GO (see above) |
| `P` | play cued song (next song after this one) |
| `Shift+R` | toggle recording |
| `Tab` / `Shift+Tab` | cycle views |
| `,` / `.` | lyrics line back / forward |
| `B` | re-center lyrics on current line |
| `?` | notation reference |
| `1`–`9` | jump to song N of the program (setlist order) |
| `Shift+1`–`9` | jump to program song 10–18 |
| `⌘Z` / `Ctrl+Z` | undo (⌘⇧Z / Ctrl+Shift+Z redo) — per device, covers mixer moves and edits |
| `⌘P` / `Ctrl+P` | print the setlist (in the setlist view) |
| `Esc` | close any open dialog; leave mixer multi-select |
| `⌘K` / `Ctrl+K` | quick-jump dialog (Enter = first hit, Esc closes) |

---

## 4. Labeling your set in Live (the notation)

Everything is parsed from **locator names** and **track names** in the arrangement.
Right-click the timeline → *Add Locator*, double-click to rename. Changes show up in
the UI within a few seconds — no restart needed.

### Songs & stops

| Locator | Meaning |
|---------|---------|
| `Song Title` | a song starts here |
| `Song Title {some notes}` | …with a description (shown in the UI) |
| `Song Title [3:20]` | duration override (otherwise computed from tempo) |
| `Song Title [blue]` | color badge — 18 named colors |
| `#encore #hit` | tags on the song |
| `. Song Title` | stop before this song starts |
| `* Song Title` | ignore this locator entirely |
| `SONG END` | song ends here — auto-advance to the next song |
| `SONG END {encore}` | end + a stop description |
| `STOP` / `AUTOSTOP` | hard stop of playback |

### Sections

| Locator | Meaning |
|---------|---------|
| `> Intro` | section inside the current song |
| `>> Drop` | quick-play section (the one-tap buttons) |
| `> Verse {loud}` | section with description |
| `> Outro >>> Bridge` | when Outro ends, jump to Bridge |
| `> Outro >>> SONG END` | when Outro ends, the song ends |
| `>>> SONG END` | standalone: the preceding section ends the song |

### Flow flags (append to a song or section locator)

| Flag | Meaning |
|------|---------|
| `+LOOP` | loop this section/song forever |
| `+LOOP:3` | loop 3 times, then continue |
| `+LOOPFULL` | from this section, loop the whole song |
| `+PAUSE` | pause when the playhead reaches it |
| `+SKIP` | never played — jumped over |
| `+END` | this section marks the song end (tail excluded from duration) |
| `+JUMP` / `+STAY` | override "stop before" on the next song |

### Track names

| In the track name | Meaning |
|-------------------|---------|
| `+G:BAND` / `+GROUP:BAND` | put the track in mixer group BAND |
| `+GUIDE` | guide track — muted except count-in lead-ins |
| `+CLICK` | click track (auto-hidden Click mixer group) |
| `+NM` / `+NEVERMUTE` | never mute this track |
| `+LOOPGUIDE` | unmute near loop boundaries as a guide |
| `+JUMPGUIDE` | unmute before jumps as a guide |
| `+SECTIONS` | clips on this track name sections (alternative to `>` locators) |
| `+LYRICS` | clips on this track are lyric lines |
| `+PATCHES` | clips on this track are processor patch changes (clip name = snapshot) |
| `+PRESETS` | clips on this track are performance-view presets (one per clip, see below) |
| `+OSC` | clips on this track are OSC scripts fired as the playhead crosses them (see below) |

### `+OSC` scripts

Name an arrangement track e.g. `Lights +OSC` and every **named clip**
becomes an OSC script that fires when the playhead reaches it — automate
lighting desks, FX racks, anything that listens to OSC. The clip name *is*
the script:

```
/lights/verse ON; //sleep 2500; /lights/chorus 0.8
@desk /desk/chorus 0.8
# whole-line comment
```

- `/addr arg1 arg2` — message to the default target. Args: ints, floats,
  quoted strings; bare words are strings (`ON` / `OFF` stay strings — X32-style).
- `@name /addr args` — send to the named target instead.
- `//sleep 2500` — wait that many ms before the next statement.
- `# …` — comment (whole statement).
- Statements are separated by `;` (splitting respects quoted strings);
  empty-named clips are ignored.

Targets (name / host / port, with an enabled toggle) are configured in
**Settings → External OSC**; the first enabled target is the default, `@name`
picks any other by name. With no targets configured, scripts only log to the
server console. The same view lists every `+OSC` track with each clip's parse
status and a **Fire** button for testing.

### Jump modes (Settings → Jump mode)

| Mode | A jump request while playing… |
|------|-------------------------------|
| `quantized` (default) | happens immediately |
| `end-of-section` | fires when the current section ends |
| `end-of-song` | fires when the current song ends |
| `dynamic` | section jumps at section end, song jumps at song end |
| `manual` | waits until *you* stop playback, then goes |

Queued targets are highlighted (★) and run with **J** / **GO** whenever you want.

### A worked example

```
Locators:                              Tracks:
Cyclothymia [teal] #opener             Leo Guitar +G:BAND
> Intro                                Guide Keys +GUIDE
> Verse {watch the tempo}              Click +CLICK
> Chorus +LOOP:2                       Sections +SECTIONS
> Bridge >>> Chorus                    Lead Vox +LYRICS
> Outro {fade, talk} +LOOPFULL
SONG END {tune guitars}
. Rift {piano swap}
```

Result: Cyclothymia shows in teal with `#opener`, the Chorus loops twice on its own,
the Bridge jumps back to the Chorus, the Outro loops the whole song until you escape
it (→ or GO), playback stops with *"-- tune guitars --"* shown, and Rift waits
*. -prefixed* so nothing rolls into it accidentally.

---

## 5. Multiple devices & personal monitoring

Every browser identifies itself with its **Device name** (Settings → General — e.g.
"drums iPad"). In the **Admin** view (visible to unnamed devices) you list people
and tick which tracks they may control:

- **Blank / unlisted name = admin** — full control, including groups and masters.
- **Listed person** — sees only their channels: their fader and their sends into
  every bus. Groups, returns, and the master are hidden. Transport and setlist
  control stay available, so a singer can still see lyrics and jump songs.

Permissions are pushed live to all connected devices.

---

## 6. OSC (hardware controllers, TouchOSC, Stream Deck…)

miniset speaks OSC on **UDP 39991**.

- **Subscribe** to get value updates:
  `/subscribe [yourIp|'auto'] [yourPort] [name] [fine] [filter globs…]`
  — e.g. `/subscribe auto 9000 touch "setlist/*" "!*Description"`. A full snapshot
  arrives immediately; changes stream after that; a `/heartbeat` arrives every 2 s.
- **Snapshot on demand**: `/getValues [ip] [port] [filters…]`.
- **Read** e.g. `/setlist/activeSongName`, `/global/isPlaying`, `/global/tempo`,
  `/setlist/activeSectionName`, `/lyrics/leadvox/current`, `/mixer/BAND/volume`…
  `/version/app` answers e.g. `miniset 2.5.1` — handy for spotting a stale
  server that outlived a rebuild (a device keeps its node process until the
  set reopens).
- **Send commands** e.g. `/setlist/jumpToSong "Rift"`, `/setlist/go`,
  `/global/playPause`, `/setlist/jumpBySections 1`, `/mixer/BAND/fadeTo 0.2 1`,
  `/click/mute 1`.

---

## 7. Troubleshooting

| Symptom | Fix |
|---------|-----|
| Bridge dot red | Live closed, control surface not enabled, or server started before Live — restart miniset (menu bar → Start/Stop Server) |
| Dot amber, nothing works | Live API not bound — reopen the set or reselect the control surface |
| Locator/track changes don't show | They're scanned every ~5 s — give it a beat, then check Settings → cue points count |
| Jumps from stopped take 2–3 s | Live's global Launch Quantization — set it to *None* in Live's settings for instant starts |
| Everything laggy | Live is in the background — bring it forward (or disable App Nap for Live) |
| I broke the arrangement mid-show | Lock the UI (**Shift+L**) and use a second device in restricted mode |

Housekeeping: script (Remote Script) changes need a **full Live restart**; server,
engine, and web changes just need the server restarted. All miniset-side data
(settings, permissions, saved setlists, performance templates, clip caches) is
written automatically to the `miniset/` folder next to your `.als` the moment it
changes — nothing to save. Only the Live arrangement itself is saved by ⌘S in
Live (the Live API offers no save). Run the test suite anytime
with `npm test`. `npm start` runs the whole stack against a mock Live —
handy for UI fiddling without touching your set.
