# Changelog

## [1.3.3](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.3.2...v1.3.3) (2026-12-28)


### Bug Fixes

* Set the parent device through the DeviceInfo attribute ([d4fb37e](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/d4fb37ebccee3ec2a281dce622c65e70648cdc4d))

## [1.3.2](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.3.1...v1.3.2) (2026-11-28)


### Bug Fixes

* A stopped cover no longer fails to report its position ([f264e46](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/f264e46a5498b8571a771a8234436c6d7b7e3188))
* Keep the rolling-code database off the event loop ([112d862](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/112d86267dcbab049be7f1fc93501422e9a19d9b))
* Only administrators can download the rolling-code database ([81124e0](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/81124e06bdd9137b8a9c91ba290c219c6549b28a))
* Time RF pacing, reconnects and travel on the monotonic clock ([85272c5](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/85272c587f4cabd33978444aad57a060b2c8fa6f))

## [1.3.1](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.3.0...v1.3.1) (2026-11-04)


### Bug Fixes

* never suggest a channel a removed cover's motor may still answer to ([9c65032](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/9c65032fb710ebfc4e9ed182c8841736b1c88745))

## [1.3.0](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.2.2...v1.3.0) (2026-11-04)


### Features

* no channel numbers to figure out when adding a cover or learning a remote ([e986dfc](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/e986dfc2eb6fdff24321334d44a1625ffa25ec75))

## [1.2.2](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.2.1...v1.2.2) (2026-11-04)


### Bug Fixes

* say which channel the remote-learning screens mean ([cd8976d](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/cd8976da2909455c511b75631dc62030160137f4))

## [1.2.1](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.2.0...v1.2.1) (2026-11-04)


### Bug Fixes

* make learning a remote understandable without knowing its ID ([25a1902](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/25a1902b2df035c4344e7d2be6d1d21375228814))


### Documentation

* put the badges first, in one consistent style ([e3fcadf](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/e3fcadf804caeb136abf560bb708074d567ecb9f))

## [1.2.0](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.1.0...v1.2.0) (2026-11-04)


### Features

* learn a remote's ID by pressing a button on it ([8fdf340](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/8fdf340dac2cddc45a80d225b024d8a741f2d6d6))

## [1.1.0](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.6...v1.1.0) (2026-11-04)


### Features

* keep cover buttons usable by reporting an assumed state ([addf250](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/addf250fdbb729f35919eb1154e1898c360c9c97))


### Bug Fixes

* treat "1" and "1:1" as the same channel when adding a cover ([4343d9a](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/4343d9ac8f79de5c6dffe4c6c4828d03ce5789f1))

## [1.0.6](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.5...v1.0.6) (2026-11-04)


### Bug Fixes

* let the update listener reload after reconfigure ([f7c2d84](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/f7c2d844b0c751a4bcc7e077f6d02a65fec3f95d))

## [1.0.5](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.4...v1.0.5) (2026-11-02)


### Bug Fixes

* rely on Home Assistant's pyserial and require 2026.11 ([39a6fc9](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/39a6fc9f0e11a1c5c07dad0224e6e26b5a58e2ae))

## [1.0.4](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.3...v1.0.4) (2026-10-28)


### Code Refactoring

* share availability handling in a BeckerStickEntity base class ([dc742b6](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/dc742b657892a8daf9a5b54a80fc15430fae7ded))

## [1.0.3](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.2...v1.0.3) (2026-10-28)


### Bug Fixes

* **pybecker:** send RELEASE after each button command ([227ff6c](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/227ff6cea4d3dab9a93e658888fb2182232b4ca8))

## [1.0.2](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.1...v1.0.2) (2026-10-28)


### Documentation

* credit only the original authors in README ([89deefc](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/89deefc945fc45d1a05e5419182db69c8b4c3c1d))

## [1.0.1](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v1.0.0...v1.0.1) (2026-10-28)


### Documentation

* fix README badges, add HACS install button and credits ([ad0b299](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/ad0b299eb8432a46447033dd15009dce5c47dce3))

## [1.0.0](https://github.com/Gyang91/hass-becker-component-plus-pybecker/compare/v0.7.1...v1.0.0) (2026-10-27)


### Bug Fixes

* **cover:** cancel a pending partial-move stop when a new movement starts ([4363e75](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/4363e75fe7f9bb4987d9c9edd41e9fd706ac8592))
* declare file_upload dependency and platform-only config schema ([bab1019](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/bab1019d27faa31614a9e69e4dfc71554ca28cc8))
* **pybecker:** bound the receive buffer to a possible partial frame ([61e04f8](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/61e04f87b3f05e0dffbba61d5618498d1e31b7a1))
* **pybecker:** persist rolling-code counter before queueing packets ([f71db00](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/f71db00c7c66da3a3fa2c8d199a6da23262691c5))
* release the stick when setup fails and report real unit ids ([a39af0a](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/a39af0a011a5724d65de2ef955496bc588b13a57))


### Continuous Integration

* automate releases with release-please and add Dependabot ([f2866bf](https://github.com/Gyang91/hass-becker-component-plus-pybecker/commit/f2866bf8246048686f50509d4acc4f9ce0b51f6d))

## 0.6.1

A connectivity visibility and availability refresh release.

- Add a diagnostic connectivity binary sensor on the Centronic stick device
- Update the connectivity sensor immediately when the communicator goes offline or recovers
- Refresh cover, pair-button and remote-event availability immediately on connection changes
- Log one warning when the Becker connection becomes unavailable and one info message when it is restored
- Keep repeated low-level reconnect attempts at debug level to avoid warning-log spam
- Keep queue, retry and RF packet details in diagnostics instead of adding noisy entities

## 0.6.0

A Home Assistant UX and resilience milestone.

### Highlights

- Add config-entry reconfiguration for switching or updating serial and network connections
- Validate replacement connections before saving and reload the existing entry in place
- Preserve existing config-entry identity while changing connection details
- Add actionable Home Assistant Repair issues for unavailable connections and invalid database paths
- Automatically clear setup Repair issues after a successful setup
- Mark cover, pair-button and remote-event entities unavailable when the communicator cannot currently accept RF work
- Keep RF command generation, rolling-code handling and database state semantics unchanged

## 0.5.3

A diagnostics hardening release.

- Keep Home Assistant diagnostics downloadable when database inspection fails
- Keep diagnostics downloadable when communicator status inspection fails
- Report only exception types for failed diagnostics sections, not sensitive exception text
- Mark database and communication diagnostic sections explicitly as available or unavailable

## 0.5.2

A diagnostics and supportability release.

- Add native Home Assistant config-entry diagnostics
- Report privacy-safe connection, thread, RF queue and retry status
- Report configured cover/channel and database-unit counts without exposing rolling codes
- Keep device addresses, database paths, remote IDs and rolling-code state out of diagnostics
- Let Home Assistant fully control logging configuration

## 0.5.1

A small logging and diagnostics polish release.

- Use configured cover names in movement debug logs instead of Home Assistant's entity-name placeholder
- Make movement start/stop messages shorter and easier to scan
- Remove per-second Home Assistant state-refresh callback noise while preserving live position updates
- Keep RF communication and meaningful movement diagnostics available at debug level

## 0.5.0

A modernization and reliability milestone for the maintained Becker Home Assistant integration.

### Highlights

- Modern Home Assistant UI configuration with config entries and cover subentries
- Serial USB and serial-to-TCP connection setup
- In-UI pairing and re-pairing
- Remote-control button presses exposed as event entities
- Rolling-code-safe JSON and SQLite export/import with automatic backups
- Protection against stale rolling-code imports and configured-state rollback
- Serialized imports, RF commands and SQLite access
- Resilient USB/network reconnect behavior
- Strict setup-time connection validation
- RF queue backpressure and retry handling
- Blocking RF queue writes moved off Home Assistant's asyncio event loop
- Live cover position tracking improvements
- Automated CI and regression test coverage against current Home Assistant releases
- Explicit service targeting for installations with multiple Becker config entries
- Safer database-path validation
- Refreshed project documentation and branding

### Compatibility

The integration remains compatible with existing centronic-stick.db state. Because Becker uses rolling codes, always keep a current state backup before migrating or restoring an installation.

## 0.4.x

The 0.4.x series introduced the initial maintained-fork modernization work that is consolidated in 0.5.0, including UI configuration, database import/export, reconnect hardening, rolling-code protection, SQLite serialization and event-loop hardening.
