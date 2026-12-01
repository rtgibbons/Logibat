# Changelog

All notable changes to Logibat are documented here. The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/).

## [Unreleased]

### Added

- Live updates: the menu bar updates within about two seconds when a device switches on or off, starts or stops charging, or reports a new battery level. Logibat listens for HID++ events from the receiver and devices instead of relying on polling. See [docs/LIVE-UPDATES.md](docs/LIVE-UPDATES.md).
- "Hide disconnected devices" menu option. Icons for devices without battery data are hidden; when no device reports data, a dashed mouse icon stays visible so the menu remains reachable.
- `--trace` output now includes monitor events and scan results, flushed line by line.
- The menu lists devices that dropped off with their last reading and time, such as "MX Master 4 · last seen 80% at 14:02". The status icon stays dashed, so an old value is never shown as current. Readings are kept in memory only, since launch.
- Device details submenu: each device row opens a submenu with battery and charging, plus external power, fast charging, and removable battery read from Unified Battery (`0x1004`) status bytes 3 to 5. The values are undocumented, so zero shows as "no" and anything else as "yes" with the raw byte.

### Changed

- Devices without battery data show a dashed outline of their icon instead of a dash.
- The periodic check runs every 10 minutes as a safety net when live updates are available, and stays at every two minutes when they are not. The menu shows which mode is active.
- A change that arrives during a scan now triggers another scan when it finishes, instead of being dropped.
- Live updates also recognize HID++ battery events sent as short reports, as older Battery Status (`0x1000`) devices may do.

Tested with an MX Master 4 over a Logi Bolt USB receiver on an Apple silicon Mac running macOS 27.2.1, both before these changes (1.0.1 baseline) and after.

## [1.0.1] - 2026-10-20

### Added

- Custom outline keyboard and mouse icons matching the project illustration.

### Changed

- Menus, tooltips, access instructions, and diagnostic labels are now English only.
- Initial menu bar order is keyboard first, mouse second (left to right).

## [1.0] - 2026-10-20

### Added

- Native macOS menu bar app for Logitech MX keyboard and mouse batteries, including devices connected through a USB receiver.
- Separate keyboard and mouse battery percentages.
- Automatic checks every two minutes and after wake.
- Charging indicator and orange low-battery status at 15% or below.
- Manual refresh and optional launch at login.
- Direct HID++ battery queries, with no Logitech software required.
- No network activity, telemetry, subscription, or third-party runtime packages.

Tested with MX Keys S and MX Master 3S over a Logi Bolt USB receiver on macOS 15.7.9. Menus were in Dutch in this release.

[Unreleased]: https://github.com/rtgibbons/Logibat/compare/7b4e8a1...main
[1.0.1]: https://github.com/Numixo/Logibat/releases/tag/v1.0.1
[1.0]: https://github.com/Numixo/Logibat/releases/tag/v1.0
