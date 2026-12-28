# Changelog

## [0.86.1.1] - 2026-12-28

### Changed
- Use the `app_config` map type instead of the legacy `addon_config` (same `/config` mount, same stored data) to clear the Home Assistant Supervisor deprecation warning

## [v0.86.1] - 2026-12-28

### Changed
- Updated to NetBird v0.86.1

### Fixed
- Correct the `nftables` apk pin to `1.1.7-r1` for base image v22 (Alpine 3.25). The previous `1.1.6-r1` pin does not exist in Alpine 3.25, so `apk add` failed and the image was never published (Home Assistant got a 404 on pull). Also point the Renovate apk-pin manager at `alpine_3_25` so the pins track the current base image.

### Upstream Release Notes
## What's Changed
* [client] add upload release secrets for selinux (backport #9113) by @mlsmaycon in https://github.com/netbirdio/netbird/pull/9116


**Full Changelog**: https://github.com/netbirdio/netbird/compare/v0.86.0...v0.86.1
