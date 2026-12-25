# Changelog

All notable changes in this fork. Based on [Rhythia/Client](https://github.com/Rhythia/Client).
Format: [Keep a Changelog](https://keepachangelog.com), versions: upstream version + fork suffix.

## [Unreleased]

## [0.2.0.1] - 2026-12-25

First Nothyia build, based on Rhythia 0.2.0.

### Changed
- The in-game updater now checks Nothyia's releases instead of Rhythia's, so it
  can't offer to replace this build with the official one.
- Version numbers are Rhythia's version plus a fork number (`0.2.0.1`).

### Fixed
- Creating a profile with a name Windows can't store as a file name (for example `800dpi?`)
  no longer writes that name to `current_profile.txt` and breaks every later launch.
- A bad name in `current_profile.txt` now falls back to `default` instead of failing to load settings.
- A failed settings or stats save can no longer stop the game from closing
  (window X, Alt+F4 and the Quit button all went dead after one failed save).

### Added
- Profile names are checked before saving, with a message listing the forbidden characters.