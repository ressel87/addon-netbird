# Changelog

## [0.84.1.1] - 2026-12-04

### Fixed
- Stop passing the removed `--admin-url` flag to `netbird up`. NetBird removed it in v0.84.0, so the client exited and the add-on restarted in a loop once the binary reached 0.84.

### Changed
- Dropped the `admin_url` option (no longer supported by NetBird)
- Added the `preshared_key` option
- Redact the setup key and preshared key (and secret-named `env_vars`) in the add-on log
- Stop passing the deprecated `--enable-rosenpass=false` on every start

### Fork notes
- Kept `hostname` as free text (`str?`) instead of upstream's strict hostname pattern

## [v0.84.1] - 2026-12-01

### Changed
- Updated to NetBird v0.84.1

### Upstream Release Notes
## Changelog
* c3cbccca7ec0cf3bfc0326f45d33a7684e70a07f [management] Make synthesised proxy-access policy IDs unique per target (#8796) (#8803)
* a055f4fb3f89e50bea5937bc65ee951adf3ab7f7 [management] Fix group conversion on account fallback path for nmap components (#8792) (#8802)
