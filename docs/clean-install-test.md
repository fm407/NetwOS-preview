# Public beta clean-install test

Tested November 30, 2026 against public prerelease [v0.1.0-beta.20261130.1](https://github.com/fm407/NetwOS-preview/releases/tag/v0.1.0-beta.20261130.1).

**Result: the Windows x64, Linux x64 and Docker packages passed the first-setup path in [HOWTO.md](../HOWTO.md), using empty application data.** No application code or release assets changed during this test. The online HOWTO now spells out Docker image loading, copying `.env.example`, starting Compose and retaining its data volume. The released Docker package also contains these steps in `START.txt`.

## Downloads and environments

All five release assets were downloaded through public URLs without authentication. Their SHA256 digests matched GitHub's asset metadata; all three packages also matched the public `SHA256SUMS.txt`. The tested package hashes are in [clean-install-downloads.json](clean-install-downloads.json).

| Package | Test environment | Result |
| --- | --- | --- |
| Windows x64 ZIP | Fresh writable folder, native Windows executable and fresh Edge browser context. The app received only Windows system directories on PATH, with no database or frontend overrides. | Pass |
| Linux x64 TAR.GZ | Fresh install/data folder in Alpine 3.24.4, no Rust, Go, Node.js or Python in the application container. Static executable, embedded dashboard and default data location. | Pass |
| Docker ZIP | Image loaded from the public archive, new Compose project and empty named volume, shipped `.env.example` and Compose file. Every referenced archive layer was present. | Pass |

Windows was tested on the existing Windows host, not a newly installed Windows VM. Docker used a shared daemon with a separate new project and data volume, not an empty independent daemon. Linux used a clean minimal runtime container. These tests do not certify every Windows/Linux distribution or CPU architecture.

## Setup steps exercised through the interface

| HOWTO step | Windows | Linux | Docker |
| --- | --- | --- | --- |
| Start the downloaded app and open its embedded dashboard | Pass | Pass | Pass |
| Sign in as `admin / admin` and encounter the required password change | Pass | Pass | Pass |
| Set a unique password and use the dashboard without mandatory 2FA | Pass | Pass | Pass |
| Find optional 2FA in Account Security | Pass | Pass | Pass |
| Enable an authenticator, confirm a code and save ten recovery codes | Pass | Pass | Pass |
| Require the enabled factor at the next sign-in | Pass | Pass | Pass |
| Add the first Inventory Only device and reopen it | Pass | Pass | Pass |
| Enter an API pair and issuing CA, then use Test Connection | Pass | Pass | Pass |
| Save the verified device and display firmware and memory observations | Pass | Pass | Pass |
| Restart and retain password, factor, device, encrypted credentials and CA | Pass | Pass | Pass |
| Sign in with an unused recovery code | Pass | Pass | Pass |

The telemetry connection used a dedicated HTTPS firewall simulator with a valid issuing CA and synthetic credentials. It exercised certificate verification, authenticated fixed read endpoints, device saving and subsequent collection. Reported example firmware was 26.7.3 and memory use was 12.5%. Unsupported simulator resources correctly remained partial/unavailable.

This is an installation and first-device workflow test, not certification of a physical firewall, all adapters or optional traffic services. No real device credentials, network configuration changes, operational writers, notification destinations or AI providers were used.

## Notes and preservation

No blocking application defect was found. The first optional 2FA enrollment still uses replacement-oriented wording such as “Connect The New Authenticator”; enrollment, sign-in and recovery work. This is a copy issue rather than an installation failure.

Test-only account data and runnable installations are retained privately for reproduction. Passwords, authenticator secrets, recovery codes and encryption keys are excluded from this report. The production application, its data and all previously retained versions were untouched. Published release assets remain unchanged; the expanded HOWTO is available online.
