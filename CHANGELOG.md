# Changelog

## 1.0.4 - 2026-12-14
Maintenance release (Debian package fix).

### Fixed
- Debian: `debian/rules` now defines `DEB_VERSION_UPSTREAM`; before, the .deb was built
  with an empty version (blank release in the GUI, `--version` printed no number).
- Build: refuses to build with an empty `VERSION`; `make install` verifies and prints what it
  installed (and hints at `hash -r`); new `make uninstall`.

## 1.0.3 - 2026-12-14
Maintenance release.

### Changed
- Build: the version can no longer be changed by an exported `VERSION` environment variable
  or lost with `make CFLAGS=...` (it previously could be blank or missing in the program).
- GUI: `sonora-rip-gui --version`; the log pane starts with "sonora-rip-gui X.Y.Z (GTK ...)";
  an empty version is shown as "unknown" instead of blank.
- GUI: the track list is about 2/3 taller (window 900x840, list at least 300 px; shrinks
  automatically on small screens).
- GUI: Help > About shows the release in the window title, the header and the text
  (plus the GTK version in use).

## 1.0.2 - 2026-12-13
Maintenance release.

### Added
- GUI: menu bar with File > Quit (Ctrl+Q) and Help > About (F1): version, licence, project
  page and the libraries used.
- CLI: `sonora-rip --version` / `-V`, `--help` / `-h`.

## 1.0.1 - 2026-12-13
Maintenance release.

### Changed
- GUI: track titles are easier to edit: double-click or Enter on a track, or F2;
  Enter saves and continues with the next track, Esc cancels; data tracks are not
  editable; new "Reset titles" button restores the CDDB values.

## 1.0.0 - 2026-11-21
First stable release.

### Added
- Audio CD ripping (libcdio-paranoia) to WAV or FLAC (libFLAC, verified, tagged).
- Red Book pre-emphasis detection and 50/15 us de-emphasis filter.
  - Automatic for flagged tracks (default); can be disabled globally or per track.
  - Manual per-track enable for discs that are pre-emphasised but not flagged:
    GUI checkboxes, `--deemph-tracks` / `--no-deemph-tracks`.
- CDDB lookup through gnudb.org (CDDBP or HTTP): ARTIST, ALBUM, ALBUMARTIST, TITLE,
  DATE, GENRE, TRACKTOTAL tags; `<Artist - Album>/NN-Title.ext` layout.
- SACD extraction front-end (`sacd_extract`, optional ffmpeg PCM/FLAC conversion).
- GTK 3 interface: drive/disc Refresh, editable metadata, track selection,
  progress, cancel, log.
- Debian 13 packaging, portable Makefile (native or cross: arm64, amd64).

### Known limitations
- SACD extraction cannot be cancelled; the layer is only readable with ISO images,
  a PS3 network ripper or a supported drive.
- Only the first CDDB candidate is used unless `--cddb-match N` is given (no picker).
- GUI settings are not persisted between runs.
- De-emphasis is a first-order bilinear filter: within 0.5 dB of the analog curve up
  to 8 kHz, about 1 dB at 16-20 kHz.
