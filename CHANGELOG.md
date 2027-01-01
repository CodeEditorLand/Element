# Changelog - Element

`Land/Element/` is the umbrella for the fleet - the directory whose submodules
are the actual elements ([`Mountain`][Mountain] ⛰️, [`Cocoon`][Cocoon] 🦋,
[`Wind`][Wind] 🍃, [`Sky`][Sky] 🌌, [`Air`][Air] 🪁, [`Echo`][Echo] 📣,
[`Common`][Common] 🧑🏻‍🏭, [`Vine`][Vine] 🌿, [`Mist`][Mist] 🌫️, Output, [`Rest`][Rest] ⛱️,
[`SideCar`][SideCar] 🚃, [`Worker`][Worker] 🍩, [`Grove`][Grove] 🌳,
[`Maintain`][Maintain] 💪🏻). Each element keeps its own CHANGELOG; this file
records what we changed at the umbrella level - the cross-cutting submodule
syncs and structural moves that don't fit in any single element's history.
Format adapted from [Keep a Changelog](https://keepachangelog.com/).

## [v2.2] - Bundled-Electron Profile: Correctness Pass (April 2026)

We synced the Output and [`Sky`][Sky] 🌌 submodules together once the
bundled-electron correctness fixes had landed in their respective element
repositories.

### Changed

- **Output and [`Sky`][Sky] 🌌 submodules** synced as a pair alongside their
  CHANGELOG rewrites - their v2.2 entries describe the actual fixes; this commit
  is the umbrella-level pin update.

## [v2.1] - Full Workbench Lift (April 2026)

We rewrote each element's CHANGELOG in our own voice during this window. The
Element umbrella picked up the submodule pin updates that followed each rewrite:

- [**Common**][Common] 🧑🏻‍🏭 CHANGELOG revised with narrative formatting.
- [**Air**][Air] 🪁 CHANGELOG synced with improved formatting and structure.
- [**Wind**][Wind] 🍃 CHANGELOG restructured.
- [**Cocoon**][Cocoon] 🦋 CHANGELOG updated with v2.2 release and improved
  narrative.
- **Output** and [**Sky**][Sky] 🌌 synced together (see v2.2 entry above).

## [v0.0] - Project Inception

Initial empty umbrella scaffold. The substance lives in the per-element
CHANGELOGs under each subdirectory.

---

## Reference Links 🔗

[Air]: https://github.com/CodeEditorLand/Air
[Cache]: https://github.com/CodeEditorLand/Cache
[Cocoon]: https://github.com/CodeEditorLand/Cocoon
[Common]: https://github.com/CodeEditorLand/Common
[Echo]: https://github.com/CodeEditorLand/Echo
[Editor]: https://github.com/DependencyCodeEditorLand/Editor
[Exchange]: https://github.com/CodeEditorLand/Exchange
[Grove]: https://github.com/CodeEditorLand/Grove
[Land]: https://github.com/CodeEditorLand/Land
[Maintain]: https://github.com/CodeEditorLand/Maintain
[Mist]: https://github.com/CodeEditorLand/Mist
[Mountain]: https://github.com/CodeEditorLand/Mountain
[Rest]: https://github.com/CodeEditorLand/Rest
[SideCar]: https://github.com/CodeEditorLand/SideCar
[Sky]: https://github.com/CodeEditorLand/Sky
[Vine]: https://github.com/CodeEditorLand/Vine
[Water]: https://github.com/CodeEditorLand/Water
[Wind]: https://github.com/CodeEditorLand/Wind
[Worker]: https://github.com/CodeEditorLand/Worker
