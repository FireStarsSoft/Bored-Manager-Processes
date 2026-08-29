# Changelog

All notable changes to the Processes module. Versions are independent of the app's.

## 2.0.8

- **Declares the storage it uses.** Bored Manager 0.5.0 lets a module say in its
  manifest what it needs kept for it, and grants that rather than applying one
  fixed cap to everything. This module asks for what it already used: the same
  512 KB for its settings and for what it remembers per machine.
  It writes no history of its own - it reads the app's own streams - so it
  declares none rather than reserving a share it would never use.
- **Nothing else changed**, and nothing about it needs a newer app. `minAppVersion`
  is untouched: an app that has never heard of a `storage` block ignores it, so
  this release installs on 0.4.3 exactly as the previous one did. On 0.5.0 and
  later it also shows up in Settings → Data & storage with its own figures.

## 2.0.7

- **The module now lives in its own repository** and is installed rather than
  shipped: [FireStarsSoft/Bored-Manager-Processes](https://github.com/FireStarsSoft/Bored-Manager-Processes).
  Bored Manager 0.4.3 is the first release that does not bundle it - get it
  from Settings → Modules (the official list, `FireStarsSoft/Bored-Manager-Processes`, or the
  release zip). An install that already has the bundled version keeps working
  untouched across the app update, and there is nothing to carry over when it
  updates to 2.0.7 - this module keeps no state of its own, and nothing about
  its behaviour, manifest ids or page specs changed here.
- README: an Installing section, since the module is no longer in the app
  download, and a link back to the repository.
- `minAppVersion` raised from `0.0.1` to **0.4.0**. Nothing in the module needs
  the newer app - `0.0.1` was simply never true (a v2 manifest needs 0.3.0) and
  had never been revisited. 0.4.0 is the oldest release this module is built
  and tested against: the vendored SDK is pinned at the app's v0.4.2, and CI
  has no older app to run it on.

## 2.0.6

- Sub services: the empty-state text claimed the page shows what runs "there"
  (on the target machine) and only mentioned connecting. The report is
  measured on the server's own host - the sweep runs through a local executor
  since 0.4.0 - and the same text also showed while connected but before the
  first tick. It now says both things.
- README rewritten to match the v2 spec: the System strip is CPU/memory/load
  (plus swap when present) - the per-core/file-systems/sensors panels were the
  v1 renderer - the Sub services page is documented, and the Files list names
  the ui/ specs instead of renderer/ files that no longer exist.

## 2.0.5

- **Fixed: no process was listed at all on a machine whose locale writes
  decimals with a comma.** `ps` prints `%CPU` and `%MEM` in the locale it is
  given, and the parser accepted only a dot, so on a `de_DE`/`fr_FR` target
  every row failed to match and the table came up empty. Both columns are now
  read either way. The commands themselves also go out under `LC_ALL=C` from
  this release of the app, so the comma should no longer arrive in the first
  place.

## 2.0.4

- **Fixed: a process whose kernel name contains a space had its command line
  shown shifted along by a word or two** (Firefox's "Isolated Web Co" content
  processes, most visibly). `ps` was asked for `comm` as well as `args` with
  nothing between them to say where one ended and the other began; `comm` was
  displayed nowhere, so it is no longer asked for and the command line is
  parsed as the whole rest of the line.

## 2.0.3

- Docs: the fast interval doc note now says it also drives the app's Overview
  top-consumers card, which is why that Settings row stays listed even with
  this module switched off (Settings no longer hides it either).

## 2.0.2

- **Renice refuses an empty or non-numeric value** instead of quietly running
  `renice -n 0`, which is a real change to the process rather than a no-op.

## 2.0.1

- Kill only accepts `TERM` or `KILL`. Any other signal is refused before a command is built.

## 2.0.0

- Moved to API v2: the UI is declared in `ui/pages/*.json` (Processes + Sub services). The app renders the pages; this module no longer ships React. Install, update and reload no longer rebuild or restart the app.
- Sub services lists every process and stream Bored Manager itself is running, with measured CPU/RAM where a pid exists and an estimated tick cost for pollers.

## 1.0.0

- First version as a Bored Manager module. The table, the detail strip, kill and renice are unchanged.
- The File systems and Sensors panels of the detail strip are now optional: they appear when the Disk and Sensors modules are enabled and are left out otherwise, instead of rendering empty.
- The whole module can be disabled or uninstalled in Settings → Modules. The Overview's Top processes card is unaffected - it belongs to the app.
