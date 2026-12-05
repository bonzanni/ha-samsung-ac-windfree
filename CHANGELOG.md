# Changelog

All notable changes to this project are documented in this file.

## [0.6.0] - 2026-12-05

### Changed

- Requires Home Assistant 2026.11.0. The climate entity now reports its
  temperatures through `native_temperature_unit`,
  `native_current_temperature`, and `native_target_temperature`, which Home
  Assistant introduced in 2026.11.0. Older versions do not read these names.
- The test harness moved from `pytest-homeassistant-custom-component`, which
  stopped at Home Assistant 2026.10.4, to Home Assistant's own
  `pytest-homeassistant` 2026.12.0, so the suite now runs against the version in
  production.

### Fixed

- Home Assistant 2026.11 and later no longer log three deprecation warnings at
  startup (`_attr_temperature_unit`, `current_temperature`,
  `target_temperature`). Those names stop working in Home Assistant 2027.11.
  Nothing else changes: still Celsius, still 16 to 30 °C in whole-degree
  steps, and a half degree such as 19.5 is still refused before it reaches the
  unit.

### Verification

- local automated tests: 725 passed
- coverage: 95.02%, passed
- local dependency contract: 3 passed

## [0.5.0] - 2026-11-01

### Added

- Heat now offers fan, swing, and preset control. A live run on the unit
  (platform firmware `ARA-KR-TP1-25-ARXX00_11260720`) showed that in Heat it
  accepts and keeps every fan speed, all four swing modes, and the presets
  `none`, `quiet`, `smart`, `boost`, and `sleep`. It refuses `windfree` and
  `windfree_sleep` ("unavailable func") and keeps its previous preset, so Heat
  does not offer them (#9).

### Changed

- `TESTED_PLATFORM_FIRMWARE` is now `ARA-KR-TP1-25-ARXX00_11260720`, the build
  the Heat matrix ran against.

### Verification

- direct live AC matrix in Heat, 2026-11-01: fan auto/low/medium/high/turbo,
  swing Fix/Up_And_Low/Left_And_Right/All, and presets Off/Quiet/Smart/Speed/Sleep
  accepted and read back after 2 s; Nano and NanoSleep refused with CoAP 2.04
  carrying `controlResponse.result: false`, read-back unchanged. Unit restored
  afterwards. Full record on #9.
- sound at the bed in Heat (phone meter, relative): fan auto -69.5 dB,
  fan low -80 dB, preset Quiet -81 dB, preset Sleep -68.5 dB.

## [0.4.1] - 2026-11-01

### Fixed

- The climate entity no longer offers controls that always fail. Its supported
  features were fixed, so in Heat Home Assistant showed fan, swing, and preset
  selectors that the mode contract rejects, and every write to them failed with
  "not compatible with the current operating mode", even a no-op such as
  setting `auto` while already on `auto`. Supported features now follow the
  current mode's allowed controls, so the selectors are hidden and Home
  Assistant refuses those services up front (#8).

## [0.4.0] - 2026-08-04

### Changed

- A Samsung platform-firmware update no longer breaks the integration. `mnfv`
  was an exact identity gate, so the routine OTA of 2026-07-28 (which changed
  it from `…_11260401` to `…_11260720` and nothing else) made every setup and
  every reconnect fail for days. No read or write path depends on that build
  string, so it is no longer gated: it is now recorded as
  `TESTED_PLATFORM_FIRMWARE` — the newest platform firmware the live capability
  matrix was actually run against — and reported in diagnostics as observed
  versus tested.
- The unit fingerprint now hashes the model-number discriminator instead of the
  whole model number. The old hash covered the firmware prefix too, so any
  firmware change invalidated the only per-unit anchor the integration had.
- The device model (`mnmc`) is now actually verified against the wire. It was
  previously assigned from a constant without ever being compared, so a wrong
  model was not detected.

### Fixed

- A prolonged outage is no longer invisible. Health flags that flip while the
  device is already unavailable (such as `port_range_exhausted`) now notify
  coordinator listeners, so the matching repair issue is raised and reauth can
  start mid-outage instead of only on an availability transition. The
  reconnect loop also logs a warning once the port range is exhausted, at most
  hourly within a single outage and re-armed by a successful recovery. A
  firmware change that lands while the device is disconnected is now reported
  as identity drift instead of a generic connection failure, so it no longer
  masquerades as an unreachable device. (#1)
- Diagnostics no longer report a hardcoded `0.1.0`: the integration version
  comes from the manifest and the dependency version from the installed
  `smartthings-local` distribution. (#2)

## [0.3.0] - 2026-07-28

### Changed

- **BREAKING:** the integration no longer creates its own client certificate.
  Setup and reauthentication now ask for a client key and certificate chain,
  uploaded as files, and validate them before anything is stored. Existing
  entries keep working with their stored credential and need no action until it
  expires.
- Setup, reconfiguration and reauthentication are now entirely local. The
  integration performs no network requests outside the local network at any
  point.

### Removed

- The certificate provisioning path, its pinned constants, and the scheduled
  pin canary. Obtaining a credential is outside the scope of this integration.
- The `bootstrap_pin_changed` and `bootstrap_unavailable` repair issues. Both
  were persistent, so entry setup deletes any that already exist. An entry that
  stays disabled never runs setup, so its issues persist until it is enabled.

### Fixed

- Removed a config-entry update listener that, combined with the reload helper,
  is deprecated since Home Assistant 2026.6 and becomes an error in 2026.12.

## [0.2.0] - 2026-07-28

### Added

- Brand images shipped inside the integration
  (`custom_components/samsung_ac_windfree/brand/`), so Home Assistant shows the
  integration's own icon instead of a placeholder. Home Assistant 2026.3.0 and
  later serve local brand images through the brands proxy and prefer them over
  the CDN; the previous route, a pull request against `home-assistant/brands`
  under `custom_integrations/`, is no longer accepted. The existing 2026.7.3
  minimum already satisfies this, so no version floor change was needed.
- Icons carry no Samsung wordmark or logo. See
  `docs/superpowers/specs/2026-07-28-brand-icons-design.md`.

## [0.1.0] - 2026-07-24

### Supported

- One release-pinned physical Samsung WindFree unit carrying consumer label
  `AR60F12C1AWNEU`, verified with exact firmware
  `TP1X_DA-AC-RAC-01001_0000` on TizenRT 4.0.
- Host-only setup with a one-time pinned certificate bootstrap and fully local
  authenticated runtime; SmartThings is not required.
- Climate power, auto/cool/dry/fan/heat modes, current and target temperature,
  humidity, fan, swing, and all verified presets.
- Local filter, energy, alarm, current-limit, auto-clean, and display-light
  entities.
- Hybrid push/poll updates, command confirmation, reconnect, diagnostics,
  reconfiguration, reauthentication, certificate-expiry warnings, and repairs
  for identity, capability, authentication, and local-port failures.

### Explicitly excluded

- Every other physical unit, including another unit sold as
  `AR60F12C1AWNEU`. Older models and firmware are also excluded.
- cloud control, SmartThings account integration, remote access, schedules,
  firmware updates, and owner-account management.
- Automatic discovery and multi-device entries.
- Undocumented command combinations. Temperature is verified in Cool and Heat;
  fan/swing and general presets in Cool; DryComfort in Dry; auto-clean while
  operating. Other combinations are rejected before local I/O.

### Verification

- local automated tests: 789 passed
- coverage: 95.36%, passed
- local dependency contract: 3 passed
- architecture import smoke: 2 of 2 passed
- hassfest: 1 integration checked, 0 invalid
- HACS: pending CI
- direct live AC identity/read/write/restoration matrix: passed
- Home Assistant production-console smoke: pending configuration
