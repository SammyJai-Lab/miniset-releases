# Changelog

Notable changes per release. Dates and entries derive from git history
(tag → tag); the release flow (`tools/release.sh`) tags each version.
Format loosely follows [Keep a Changelog](https://keepachangelog.com/).

## Unreleased

- `tools/make-pkg.sh`: the smoke test now curls `/api/sysstat` **before** killing the staged server. The old order raced a dying socket and could fail the build intermittently (it did on the 2.7.0 cut).

## 2.7.0 — 2026-11-26

- Settings → **App update** (macOS app build): a Check button that reads the
  newest GitHub release and an Install button that downloads
  `miniset-<version>.pkg`, verifies it is a xar archive of sane size, drops its
  quarantine flag, installs it through **one** admin prompt
  (`osascript … with administrator privileges`), and restarts miniset.app from
  a detached script (the server is a child of the app it replaces). Off-app
  installs — source checkouts, the Max device — can check but not install and
  offer the release download instead. The card is honest that the `.amxd`
  inside a Live set is not replaced. New commands `updateCheck` /
  `updateInstall` are host-admin only; `src/update.js` has no npm script and
  no CLI. Releases are published to the public, binaries-only
  `SammyJai-Lab/miniset-releases` repo, which is what the card reads.

- Settings → **Live mode** (macOS host): one-click Do Not Disturb for the set
  plus a keep-awake toggle. macOS has no API for a third-party app to switch a
  Focus (the DoNotDisturb assertion service XPC-fails unsigned callers, and the
  private WorkflowKit toggle crashes outside Apple-entitled processes), so
  `tools/make-live-shortcuts.js` authors and signs two shortcuts —
  `miniset Live Focus On/Off`, a single `SetFocusState` AppIntent action — that
  `src/live.js` hands to Shortcuts on Add and runs through `/usr/bin/shortcuts`
  afterwards. The Add button greys itself to **Added ✓** by itself once
  `shortcuts list` reports the shortcut, so the card never asks twice for the
  same import. `caffeinate -dimsu` backs the keep-awake toggle and is stopped
  when the server closes. New commands (`liveRefresh` / `liveAwake` / `liveAdd`
  / `liveRun`) are host-admin only.

- `src/control-main.js` no longer runs with OSC silently disabled: when all
  ten OSC ports are busy the retry loop used to fall through with no error
  or log (the web/TCP listener already threw). The retry is now
  `startOscWithRetry`, which errors on exhaustion like `listenWithRetry`.
  Both helpers and `envInt` are exported (and `main` is guarded behind
  `require.main`) so `test/test-control-main.js` can exercise the retry
  paths — including async `.ready` rejection — with fake apps.

- `test/test-shell-tools.js` closes the last unguarded executables: every
  `tools/*.sh` (discovered automatically) must now have a bash shebang, keep
  its executable bit, and pass `bash -n`. Their side effects stay attended,
  but a broken release script can no longer reach a release night unnoticed.

- README no longer advertises `+FS`: it is parsed but no code reads it.
  `test/test-docs.js` now pins the documented track flags to `TRACK_FLAGS`
  both ways — every live token documented, every documented token
  recognized — and the inert legacy tokens (`+CLIPCOLORS`/`+CC`,
  `+FOLLOWSCENE`/`+FS`) must stay out of the docs until implemented.

- `test/test-docs.js` now fails when `package.json`'s version has no matching
  `CHANGELOG.md` release heading. The pre-release step — bump the version
  **and** fold *Unreleased* into the new heading — was documented but
  unenforced, so a forgotten fold could ship a release whose notes describe
  the previous version.

- `test/test-notation.js` now pins every `TRACK_FLAGS` entry to a real
  consumer: a track flag that parses but is never read is a silent no-op, so
  a new token must be wired up (or explicitly recorded as legacy) before the
  suite passes. This surfaced two such no-ops today: `+CLIPCOLORS`/`+CC` and
  `+FOLLOWSCENE`/`+FS` are parsed but no engine or web code reads them —
  they are now recorded as legacy rather than left looking supported.

## 2.6.0 — 2026-11-05

- Printed setlists now use a stylized concert-program layout: masthead with
  set name, date, song count and total time; one line per song with a color
  chip, dot leaders and a right-aligned duration; notes (`{…}`), stop cues,
  flags and tags printed beneath each song; brand + page numbers in the page
  footer. Screen view is unchanged.
- OSC `/version/app` and the web UI settings footer now report the real app
  version from a single `APP_VERSION` constant, riding as `state.appVersion`
  in the WS snapshot (both previously showed a hardcoded "miniset 2.0"); the
  test suite pins the OSC answer to `package.json` so a version bump can't
  silently leave them stale.
- Bundler: `.json` files in the require graph are wrapped as export
  expressions instead of inlined raw JS, and `tools/bundle.js` gained
  `--entry`/`--out`/`--web` overrides plus its first-ever test coverage.
- Documented previously undocumented behavior in `docs/USAGE.md`: the `+OSC`
  track feature, `+JUMPGUIDE`, and four keyboard shortcuts (1-9 song jumps,
  undo/redo, print setlist, Esc closes dialogs / leaves mixer multi-select);
  README's summary and the in-app notation guide gained the `+NEVERMUTE` and
  `+GROUP:NAME` aliases.
- Added this changelog (seeded from git history); `PACKAGING.md` now
  documents the release flow and the changelog maintenance step.
- Test suite: hardened the sysstat "idle auto-stop" test against
  load-delayed in-flight ticks (eventual-quiescence assertion); the bundle,
  patcher, and amxd build tools all gained first-ever test coverage
  (path-override flags + fixtures + drift guards over the shipped
  `max/miniset.js` and `max/miniset.amxd`).
- Test harness: `test/run-all.js` now exports its manifest and is guarded
  against self-execution on require; `test/test-run-all.js` pins the manifest
  both ways (every `test-*.js` on disk is registered, every registered file
  exists), so a new test file can no longer be silently never run.
- Shipped-device freshness: `test-amxd.js` now always verifies that
  `max/miniset.amxd` embeds the current `max/patcher.json` (ptch chunk,
  parsed and re-stringified the way the tool writes it). The previous
  byte-level drift check needs Ableton's stock template and is skipped on
  machines without Live, so a stale device could ship green — the same
  forgotten-regeneration class as the 10-27 bundle miss.
- `docs/PACKAGING.md` gained a "Build tools" section: what `bundle.js`,
  `validate-patcher.js`, and `make-amxd.js` produce, every path override each
  accepts, and the honest gap that the release flow regenerates the bundle but
  never the `.amxd` (it needs the installed stock device) — regenerate the
  device by hand and commit it before tagging.
- Docs-drift guard: `test/test-docs.js` pins the PACKAGING.md build-tools
  table against the tools' actual flag surface in both directions, so a new
  override cannot land undocumented and the docs cannot document a flag the
  tool no longer parses. Registered in the suite manifest, which the harness
  self-check (`test-run-all.js`) enforces.
- The docs-drift guard now also checks the commands the docs tell people to
  run: every `npm run <script>` (and bare `npm test`/`npm start`) referenced
  in README/USAGE/PACKAGING must exist in `package.json`, and every `tools/…`
  path must exist on disk. Its first run caught an imprecise USAGE.md line
  (`tools/icon-art/icon.png|jpg|jpeg`), now written as the actual rule —
  `icon.png`/`.jpg`/`.jpeg` if present, else `nb-icon.jpeg`.
- Same guard, reverse direction: every script in `package.json` must be
  mentioned somewhere in the docs, so a script cannot exist only for people
  who read the JSON. Required documenting `npm run release` (the alias for
  `tools/release.sh`), which no doc mentioned.
- The docs-drift guard also pins the three port defaults and their env
  overrides (`MINISET_PORT` 8799, `MINISET_OSC_PORT` 39991,
  `MINISET_SCRIPT_PORT` 8798) to `src/control-main.js`, so changing a default
  without updating README/USAGE now fails the tests instead of sending users
  to a port nothing listens on.
- Reproducible release builds: `tools/bundle.js` gained `--build-id`/`--build-at`
  overrides for the otherwise random build stamp, and `tools/release.sh` now
  passes the commit SHA and commit date — so the bundle rebuilt at tag time is
  byte-identical to the one the tag describes. A plain `npm run bundle` keeps
  the volatile stamp (that's what makes a stale running server visible).

## 2.5.1 — 2026-10-14

- Licensed miniset under GPL-3.0-only.
- Fixed mixer fader grabs: relative drag, no press-jump, live echoes.
- README gained UI screenshots.

## 2.5.0 — 2026-10-12

- Mixer scenes, config backups, and standalone hidden-member groups.
- Fixed metronome sync, dead settings switches, and slow metronome pushes.
- Test teardown cancels pending save timers (fixes an ENOTEMPTY race).

## 2.4.0 — 2026-10-12

- Mixer dB readouts now match Live's exactly; UI redesign (Apple-style).

## 2.3.0 — 2026-10-08

- System view, branding, and mixer multi-select.

## 2.2.2 — 2026-10-03

- Never auto-mute tracks; M is the real track mute on every mixer view.

## 2.2.1 — 2026-10-02

- Phone selector's group chevron is a real fold button with a
  finger-sized tap zone.
- Hiding a group's strip no longer hides its members; orphans re-parent
  to the nearest visible group.

## 2.2.0 — 2026-10-02

- Phone mixer: one strip beside a hierarchy selector; held-fader
  ownership; metronome toggle.
- Menu-bar app: native web window, Dock icon, server-port preference.
- Script v2.2.0: tracks Live's time signature and metronome; toasts
  dropped actions when Live quits.
- Stopped fighting Live-side mixer/transport edits; deleted tracks'
  clips are dropped.
- Fixed `/unsubscribe "auto"` not removing OSC subscribers.
- New release flow: `tools/release.sh` (test, build, tag, gh release).

## 2.1.0 — 2026-09-28

Initial tagged release — bundles the project's earlier script-level
history:

- miniset v2: setlist controller for Live 12 with web UI and OSC.
- `.als` tempo-map durations, macOS installer, QA-battery hardening.
- Displayed durations frozen against BPM-automation tempo streams.
- Mixer hierarchy, personal monitoring, shared performance templates
  (script v2.0.3).
- Keyboard help, editor upgrades, `+OSC` external targets, Web MIDI
  learn.
- `+PATCHES` snapshots, `+PRESETS` performance presets, clip persistence
  (script 1.8.1).
- Control-surface pkg builds stamped with a build id.
