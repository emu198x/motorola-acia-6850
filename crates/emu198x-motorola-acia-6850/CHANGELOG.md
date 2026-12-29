# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [0.1.2](https://github.com/emu198x/motorola-acia-6850/compare/emu198x-motorola-acia-6850-v0.1.1...emu198x-motorola-acia-6850-v0.1.2) - 2026-12-29

### Performance

- run an idle 6850 through many ticks at once

## [0.1.1] - 2026-12-02

### Changed

- Released from its own repository, [emu198x/motorola-acia-6850](https://github.com/emu198x/motorola-acia-6850), with its history. No change to the code since 0.1.0.

## 0.1.0

### Added

- The MC6850 ACIA: control and status registers, the clock divider and word
  formats, transmit and receive framing timed from the host's clock input,
  overrun, and the interrupt request.
- First release, at 0.1.0, under the `emu198x-motorola-acia-6850` name. Until now the crate was
  `motorola-acia-6850`, versioned with the Emu198x suite and unpublished.
