# Changelog

Format is [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Versions match the
backlog series in [docs/backlog/](docs/backlog/README.md). Batch mode: entries accumulate under
`[Unreleased]` and roll into a version section at release.

## [Unreleased]

### Added

- `tools/reslice` adds height ranges and a variable layer height profile to a sliced 3MF and slices
  it again, and `tools/profile-layers` tunes a profile so the last layer ends at the model's
  height. A project keeps each model's whole slice sequence in an optional `slice.sh`
  (`docs/reference/project-format.md`).
- The design-model skill checks how a print will look before hand-over: what holds each top
  surface up, the top's line pattern against the form, steps on gentle slopes, seams and
  regularity, each backed by a cited source. It slices through the project's `slice.sh`.
  Findings from twelve planter pots are in `docs/reference/bambu-x2d.md`.
- `just review <file>` (`tools/review-print`) fails a sliced file on mid-air starts, weak feet, small
  first-layer patches, missing priming, fused support and brim, long bridges and thin walls, and draws
  the first layers, the supports and each flagged place. The `review-print` skill has a fresh subagent
  judge every print file from it before hand-over.
- `just flow <file>` (`tools/print-flow`) reports what a sliced file does over time: preheating and
  priming at each hotend change, how old the plastic is when the next layer lands on it, travel over
  the piece, islands that stand alone, and small features by filament.

### Changed

- `just slice` writes the print file as `<stem>.gcode.3mf`, sliced a second time with
  `--min-save` so it holds the G-code and no model. Bambu Studio opens it in Preview with Print
  plate enabled and nothing to slice, where the old `-print.3mf` opened as a project that had to
  be sliced first. The same slice with the model is `<stem>.project.3mf`, which `tools/reslice`
  takes and writes both files from. A set may now be named `print` or end in `-print`.
- `tools/openscad` no longer passes `--hardwarnings` and lets OpenSCAD's "Node didn't fit into
  cache" warning through, so plates of millions of facets, such as a 48-piece plate,
  build and pass `just check`. Every other warning still fails the run.
