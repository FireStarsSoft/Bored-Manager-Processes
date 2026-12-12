# Changelog

All notable changes to the Processes module. Versions are independent of the app's.

## 2.0.8

- **Declares the storage it uses.** Bored Manager 0.5.0 lets a module say in its
  manifest what it needs kept for it, and grants that rather than applying one
  fixed cap to everything. This module asks for what it already used: the same
  512 KB for its settings and for what it remembers per machine.
  It writes no history of its own, so it declares no history streams and
  asks for the 1 MB minimum instead of the 64 MB default.
- **Nothing else changed**, and nothing about it needs a newer app. `minAppVersion`
  is untouched: an app that has never heard of a `storage` block ignores it, so
  this release installs on 0.4.3 exactly as the previous one did. On 0.5.0 and
  later it also shows up in Settings → Data & storage with its own figures.

## Earlier releases

Notes for 2.0.7 and earlier are in [this file as tagged at v2.0.8](https://github.com/FireStarsSoft/Bored-Manager-Processes/blob/v2.0.8/processes/CHANGELOG.md).
Release archives from 2.0.7 on are on [GitHub Releases](https://github.com/FireStarsSoft/Bored-Manager-Processes/releases).
