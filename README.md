<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/brand-light.png">
  <img src="assets/brand.png" width="400" alt="NetwOS animated network globe and product logo">
</picture>

**Your network. One clear view.**

A self-hosted workspace for mixed-vendor networks,<br>
with device telemetry, traffic analysis and read-only AI investigation.

![Status: Controlled Beta](https://img.shields.io/badge/status-controlled%20beta-3983f6?style=flat-square)
![Desktop and Mobile](https://img.shields.io/badge/desktop%20%2B%20mobile-responsive-292d33?style=flat-square)
![Standalone Rust Backend](https://img.shields.io/badge/backend-standalone%20Rust-3983f6?style=flat-square)
![Kiosk Mode: Coming Soon](https://img.shields.io/badge/kiosk%20mode-coming%20soon-606974?style=flat-square)

<p>
  <a href="https://discord.gg/KB3egvEWQc">
    <img src="assets/discord.svg" width="164" alt="Discord">
  </a>
  <br>
  <a href="https://discord.gg/KB3egvEWQc"><strong>Join the NetwOS testing community</strong></a>
  <br>
  <sub>Complete verification to join the discussion.</sub>
</p>

<img src="assets/overview.png" width="1120" alt="Current NetwOS Overview with gateway health, application traffic, equipment artwork and aligned device traffic rows">

<sub>Screenshots updated November 30, 2026. Current Rust interface with fictional demonstration data. Addresses are hidden in every capture.</sub>

</div>

## See what matters

Gateway health, application traffic, equipment and internet activity share one workspace. Current, partial, stale and unavailable readings stay distinct, so missing data does not become a healthy status or a zero measurement.

| Traffic Identification | Internet Activity |
| --- | --- |
| <img src="assets/traffic-identification.png" width="540" alt="Application counters with a shaded donut, application icons and capture selection"> | <img src="assets/internet-activity.png" width="540" alt="Download and upload history with separate traces and a shared time range"> |
| Application counters for the selected capture, separate from observed sessions. | Separate download and upload traces, time ranges and measurement details. |

| Network Equipment | Traffic By Device |
| --- | --- |
| <img src="assets/network-equipment.png" width="540" alt="Device-specific equipment artwork beside source-aware status"> | <img src="assets/traffic-by-device.png" width="540" alt="Aligned traffic rows with computer artwork, a manually selected tablet icon and a generic WiFi fallback"> |
| Inventory identity, firmware or OS and the source of each device's readings. | Per-device rates, cautious identity hints and owner-saved display names and icons. |

Device-name and icon overrides are shared across browsers in **Traffic By Device**. Cached observations provide hints; uncertain clients keep a generic WiFi icon. Manufacturer information alone does not establish a device model. Saved client labels follow their source, interface and MAC rather than an IP address that DHCP can reassign.

## Investigate a device

Compact status panels sit beside one another, with aligned card edges and paired connection/memory histories. The selected interface remains part of its parent device. Recent issues, source timestamps and measurement details remain available without confusing a TCP check with complete device health.

<img src="assets/device-details.png" width="1120" alt="Gateway device details with aligned interface and firewall panels above matching connection and memory history charts">

| Equipment Inventory | WiFi Dashboard |
| --- | --- |
| <img src="assets/devices.png" width="540" alt="Current inventory with equipment artwork, firmware or OS and collection status"> | <img src="assets/wifi.png" width="540" alt="Current WiFi dashboard with paired radio, signal and wireless connection panels"> |
| Device profiles, connection details and dedicated health pages. | Supported AP radios, associated clients, signal and traffic history. |

Windows and Linux computer agents provide network telemetry. Other measurements depend on the enrolled device, firmware and supported adapter.

## Follow the connections

Topology separates the logical map from infrastructure documentation and keeps logical networks, snapshots and discovery in their own tabs. Observed neighbors, documented connections and verified physical evidence stay distinct. An observed address alone does not establish physical cabling.

| Logical Topology | WireGuard |
| --- | --- |
| <img src="assets/topology.png" width="540" alt="Tabbed topology workspace with observed interfaces and neighbor cards"> | <img src="assets/wireguard.png" width="540" alt="WireGuard connection and peer observations beside received and sent traffic history"> |
| Focus on an interface or neighbor and inspect its own evidence. | Handshake age, interface state and separate received/sent rates from supported gateway telemetry. |

## Keep events readable

**Device Incidents** and **Administrative Activity** have separate tabs. Filter retained activity by period, category and result, then inspect the selected record with its account and outcome.

<img src="assets/events.png" width="1120" alt="Administrative Activity showing readable Time, Activity, Account and Result columns and compact filters">

## An AI engineer with evidence

Choose the whole network or an enrolled device, select read-only troubleshooting checks, and inspect the sanitized evidence before explicitly sending it to your chosen provider. Setup sits beside the snapshot and report; findings retain their observations, interpretation, confidence and source references.

<img src="assets/ai-engineer.png" width="1120" alt="AI Engineer with review setup beside the evidence snapshot and a retained demonstration report">

- Multiple encrypted provider profiles and explicit model selection.
- Device credentials and provider keys stay separate.
- Local evidence preview before an outbound review request.
- Retained network and device reviews for later investigation.

AI Engineer is troubleshooting-only. It does not propose or execute device configuration changes, and no operational writer is connected.

## Desktop detail. Phone access.

Cards reflow into a single column on phones, with compact navigation, bounded controls and focused detail windows. Light, Dark and Dusk themes are available; the captures here use Dark.

<div align="center">
<img src="assets/mobile-overview.png" width="330" alt="Current phone Overview with compact network navigation">
&nbsp;&nbsp;
<img src="assets/mobile-device-details.png" width="330" alt="Gateway detail panels stacked for a phone screen">
</div>

<details>
<summary>See the WiFi phone view</summary>
<p align="center"><img src="assets/mobile-wifi.png" width="330" alt="Current phone WiFi dashboard with responsive radio and client controls"></p>
</details>

## Built for local networks

NetwOS runs on a standalone Rust backend, with a React/Astryx interface and SQLite history. The native Linux build runs without a Go fallback. Original Go and earlier Rust versions are retained privately for rollback.

The current build includes OPNsense, supported OpenWrt AP telemetry, SODOLA status, 8311 ONU observations, computer-agent telemetry and profile-based SNMPv3 collection. Capabilities depend on the exact device, firmware and adapter. The GitHub-backed profile catalog supports validated syncing and a local cache.

Local accounts with authenticators and recovery, encrypted backups, event history and administrative auditing are part of the workspace. General, Storage, Backups and Diagnostics settings group related controls into responsive panels. Devices continue operating independently of the dashboard.

## Coming next

- **Controlled beta:** access is coordinated individually. This preview does not provide an application download or self-service enrollment.
- **Kiosk mode:** a focused display for a touchscreen, wall panel or always-on network station. Coming soon.

This repository contains the README and preview media only. The screenshots were captured from an isolated copy of the current production image using fictional devices, counters, histories and observations. Visible addresses are hidden. They do not publish an operational network, benchmark the application or demonstrate universal device compatibility. Application source, binaries, deployment data and font files are not distributed here.

## For your environment

NetwOS is being built for home labs and small businesses that want a self-hosted workspace across their chosen equipment. Custom integrations, additional data points and dashboards for specific operational metrics can be discussed.

**Interested in controlled beta access or a custom integration? Contact netwos[@]fmhmx.com.**
