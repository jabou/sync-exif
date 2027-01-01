# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.4.1] - 2027-01-01

### Fixed
- The time left no longer jumps up and down as files finish; after the
  first parallel batch it counts down smoothly.
- The time left no longer runs out while files are still waiting to start.
- The live list no longer flickers.

## [0.4.0] - 2027-01-01

### Changed
- The live timer now counts down the estimated time left instead of counting up.
  The total time is still shown when the sync is done.

## [0.3.0] - 2026-12-30

### Fixed
- GPS hemisphere (N/S, E/W) was dropped, so Lightroom showed no location and
  southern/western coordinates pointed to the wrong place.
- GPS date and time are now copied from the sidecar.
- Flash info (fired, mode, red-eye) is now copied from the sidecar.
- Syncing an already synced image no longer replaces the scanner name in
  `EXIF:Software` with the camera model.

## [0.2.0] - 2026-12-30

### Fixed
- Live progress timer showed a large negative number instead of elapsed time.

## [0.1.0] - 2026-07-19

Initial standalone CLI release.

### Added
- Copy camera metadata from an XMP/XML sidecar into the image's real EXIF
  (make, model, exposure, lens, GPS, `DateTimeOriginal`) so every photo app,
  not just XMP-aware ones, shows it as the primary camera data.
- Preserve the scanner as secondary metadata: scanner model in `EXIF:Software`,
  scan date in `CreateDate`/`ModifyDate`, and the scanner's own scan-settings
  (e.g. the `NikonScan` block) and scan resolution left untouched.
- Rename numeric sidecars (e.g. `01.xmp`) to match the frame-numbered image
  (`..._01-...`), comparing frame numbers numerically (leading zeros ignored).
- Strip any embedded XMP block from the image after writing EXIF.
- Delete each synced image's sidecar on success (`--keep-xmp` to retain).
- Parallel processing (`-j`/`--jobs`) with a live terminal UI.
- `--dry-run`, `--quiet`, `--positives`, `--version`, `--help`.

[Unreleased]: https://github.com/jabou/sync-exif/compare/v0.3.0...HEAD
[0.3.0]: https://github.com/jabou/sync-exif/compare/v0.2.0...v0.3.0
[0.2.0]: https://github.com/jabou/sync-exif/compare/v0.1.0...v0.2.0
[0.1.0]: https://github.com/jabou/sync-exif/releases/tag/v0.1.0
