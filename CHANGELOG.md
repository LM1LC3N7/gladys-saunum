# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-09

### Changed

- Cover: the official logo of Saunum (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

## [0.1.1] - 2026-10-24

### Added

- Saunum Leil sauna control panel over local Modbus TCP: session, state,
  temperature, humidity, door, heater elements, alarm, setpoint, time left,
  light. Never tested with a real device.
- Turn off button, independent of the heating option; turn on button and setpoint behind "Allow
  heating from Gladys" (off by default), refused while the door is open, an
  alarm is on or the panel reports a reason not to start; setpoint capped by
  the configuration (90 °C by default, 100 °C at most), session duration of
  the configuration (60 min by default, 720 at most).
- One Modbus connection at a time, 1 s between reads and 0.5 s before a
  command, turn off before every queued read and command.
- A start from Gladys is checked on the reads (setpoint within the highest
  one, duration not 0 nor longer than written) and turned off otherwise, or
  when the panel did not start it; a turn off is verified by the reads
  and sent again when the sauna still heats, with a warning in the status.
- The strict fingerprint of a Saunum panel is required before turning on,
  changing the setpoint or switching the light.

[Unreleased]: https://github.com/LM1LC3N7/gladys-saunum/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-saunum/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-saunum/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-saunum/releases/tag/v0.1.1
