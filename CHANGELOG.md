# Changelog

## [0.2.0](https://github.com/trozzelle/sticky/compare/v0.1.0...v0.2.0) (2026-11-28)


### ⚠ BREAKING CHANGES

* requires omp 19.2 or later; @oh-my-pi/pi-tui/text/width does not exist in earlier releases.

### Bug Fixes

* support omp 19.2 text-width helpers ([1ff4c56](https://github.com/trozzelle/sticky/commit/1ff4c5622f6c5257198f3477d2f5b633a7dcf18b))

## 0.1.0 (2026-10-11)

### Features

* `/sticky <text>` pins steering context that is injected into every agent turn, across `/new`, until the omp process exits; never written to disk.
* `/unsticky` clears the pin; bare `/sticky` shows it.
* TUI widget above the editor, capped at a quarter of the terminal width (minimum 32 columns), collapsed to one row; `alt+s` expands/collapses.
