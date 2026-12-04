# Changelog

All notable changes to this card are recorded here. Releases are tagged
`vX.Y.Z`; the tag workflow publishes the GitHub Release.

## [1.5.7] - 2026-12-05

### Added

- **Player memory.** The player you last picked is restored on reload, scoped
  to the card's configured entity set. Disable with `remember_player: false`.
- **Card keyboard shortcuts.** With focus on the card, `Space` or `K` toggles
  play/pause. Inputs, buttons, modifier keys, held keys and normal page
  scrolling are left alone.
- **First-load skeleton.** While the first lyrics lookup is in flight, the
  stage shows a lightweight three-bar shimmer with a screen-reader-only
  "Fetching lyrics..." label.

### Changed

- `_fitActiveLine()` now reads the available width once and caches the fitted
  font size by text, width, font settings and alignment. Resizes and config
  edits still re-measure; ordinary updates no longer force layout.
- The README screenshot was retaken with the current controls, equaliser and
  sync toolbar.
- README feature list, options table and size badge updated for this release.

### Fixed

- Resetting the active line only touches the outgoing line instead of every
  lyric row on every highlight change.

## [1.5.6] - 2026-12-05

### Added

- Accent-filled play/pause button, gradient seek bar and soft thumb halo.
- Playing equaliser beside the track name, visible only while playing.
- Tap the header to open the player's more-info dialog.
- Intro animation for the track title, suppressed by reduced-motion.

### Changed

- Active lyric line gets a subtle accent gradient and the card scrims,
  shadows and spacing were softened.
- Container query keeps the transport row usable in narrow dashboard columns.
- Volume controls now expose their state to assistive technology.
- Reduced-motion handling applies to animations, not just scrolling.

### Fixed

- Fixed-height cards with `show_previous: false` or `show_upcoming: false`
  now centre the lyrics stage correctly.

## [1.5.5] - 2026-12-05

### Fixed

- The unsynced-lyrics marquee only runs while the player is playing and the
  card is visible, instead of burning frames in the background.
- Album lookups now read Home Assistant's `media_album_name` attribute.
- A fixed card height bounds and centres the lyrics stage instead of letting
  the stage grow with the song.
- A near-zero position report is carried forward when a song is discovered.
- The enlarged active line no longer wraps onto extra rows.

## [1.5.4] - 2026-10-25

### Fixed

- Crossfaded lyrics no longer drift ahead of the player. A stale position
  timestamp cannot add its age to the clock, while a fresh report can still
  pull the highlight back into sync.

## [1.5.3] - 2026-10-25

### Fixed

- Lyrics stay in sync across seeks, crossfades and dashboards opened mid-song.
- Seeking from the card moves the highlight immediately and ignores the
  reports that still describe the pre-seek position.
- A new song on the same player starts at `0:00` instead of inheriting the
  outgoing track's progress.

[1.5.7]: https://github.com/Kedharnadh/ha-lyrics-card/releases/tag/v1.5.7
[1.5.6]: https://github.com/Kedharnadh/ha-lyrics-card/releases/tag/v1.5.6
[1.5.5]: https://github.com/Kedharnadh/ha-lyrics-card/releases/tag/v1.5.5
[1.5.4]: https://github.com/Kedharnadh/ha-lyrics-card/releases/tag/v1.5.4
[1.5.3]: https://github.com/Kedharnadh/ha-lyrics-card/releases/tag/v1.5.3
