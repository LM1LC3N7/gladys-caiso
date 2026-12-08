# Changelog

All notable changes to this integration are documented in this file. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/).

Describe each change under `## [Unreleased]` as you make it. The Release
workflow moves that section under the version it ships, and the section becomes
the notes of the version's GitHub Release.

## [Unreleased]

## [0.1.3] - 2026-12-08

### Changed

- Cover: the official logo of the California ISO (with its trademark notice)

## [0.1.2] - 2026-12-03

### Security

- `ws` 8.23.1 in the lock (GHSA-37g9-w4hg-h9qr, memory exhaustion from unbounded pong replies; dependency of the integration SDK).

### Changed

- Declared for the United States only (`countries: ["US"]`): the Gladys catalog of an
  instance located elsewhere no longer lists it in its browse views (the
  search still finds it). Requires Gladys 5.3.0 or later.

## [0.1.1] - 2026-10-31

### Added

- First version: the California grid from the public files of the California
  ISO, without account nor key. A grid device (demand, net demand, renewables
  share, carbon intensity, CO2 emissions, alert level, grid conditions, data
  status) from Today's Outlook, and one device per trading hub (NP15, SP15,
  ZP26: real-time 5-minute wholesale price in $/MWh, data status) from OASIS.
  Each source read only while a device needs it, at its own pace (5 to 60
  minutes, kept across restarts), one request at a time, bounded; ETag and
  Last-Modified for the Outlook; 429/5xx pause per source. Each reading
  published once, only while fresh (Outlook ≤ 20 min, price interval ended
  ≤ 10 min ago), never a missing value as 0; the texts and the status turn
  stale on time. Pacific times turned into UTC exactly, the repeated hour of
  November told apart with the Last-Modified. Scene triggers "Low wholesale
  price" (threshold of the form, started / ended) and "Grid conditions
  changed" (Normal, Restricted Maintenance Operations, Flex Alert, EEA Watch,
  EEA 1-3; the highest entry recognized, Transmission Emergency shown without
  a level, 0 only when every entry is recognized), once per change, never
  after a restart. The age of a reading counts
  the `Age` of a cache. The alert level comes from a field the ISO's page no
  longer shows: said in the docs and the status. Read-only. Wholesale
  prices are not a retail rate: said in the docs, the texts and the status.

[Unreleased]: https://github.com/LM1LC3N7/gladys-caiso/compare/v0.1.3...HEAD
[0.1.3]: https://github.com/LM1LC3N7/gladys-caiso/compare/v0.1.2...v0.1.3
[0.1.2]: https://github.com/LM1LC3N7/gladys-caiso/compare/v0.1.1...v0.1.2
[0.1.1]: https://github.com/LM1LC3N7/gladys-caiso/releases/tag/v0.1.1
