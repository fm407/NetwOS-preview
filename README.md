<div align="center">

<picture>
  <source media="(prefers-color-scheme: light)" srcset="assets/brand-light.png">
  <img src="assets/brand.png" width="400" alt="NetwOS animated network globe and product logo">
</picture>

**Your network. One clear view.**

A self-hosted network workspace for mixed-vendor equipment,<br>
with device telemetry, traffic analysis and read-only AI investigation.

![Status: Controlled Beta](https://img.shields.io/badge/status-controlled%20beta-3983f6?style=flat-square)
![Desktop and Mobile](https://img.shields.io/badge/desktop%20%2B%20mobile-dark%20interface-292d33?style=flat-square)
![Standalone Rust Backend](https://img.shields.io/badge/backend-standalone%20Rust-3983f6?style=flat-square)
![Kiosk Mode: Coming Soon](https://img.shields.io/badge/kiosk%20mode-coming%20soon-606974?style=flat-square)

<p>
  <a href="https://discord.gg/KB3egvEWQc">
    <img src="assets/discord.svg" width="164" alt="Discord">
  </a>
  <br>
  <a href="https://discord.gg/KB3egvEWQc"><strong>Join the NetwOS testing community</strong></a>
  <br>
  <sub>Complete verification to join the discussion. Beta access is provided individually by @SeHou.</sub>
</p>

<img src="assets/overview.png" width="1120" alt="Dark NetwOS Overview with gateway health, traffic identification, device artwork and measured activity charts">

<sub>Updated November 29, 2026. Current interface, fictional demonstration network. Addresses are hidden in every capture.</sub>

</div>

## See what matters

Internet health, traffic, equipment and VPN activity share a compact workspace. Select a device or observation to investigate its own evidence, with clear handling of stale, partial and unavailable measurements.

| Traffic Identification | Internet Activity |
| --- | --- |
| <img src="assets/traffic-identification.png" width="540" alt="Application traffic breakdown with a shaded donut and application icons"> | <img src="assets/internet-activity.png" width="540" alt="Shaded download chart and separate dashed upload trace"> |
| Application counters for the selected capture, kept separate from current sessions. | Distinct download and upload traces, shared time ranges and measurement details. |

<img src="assets/network-equipment.png" width="540" alt="Network equipment illustrated with device-specific artwork">

## Follow the connections

Topology keeps observed neighbors, documented connections and verified physical evidence distinct. Select a device to inspect its observations and history. An observed address alone does not establish physical cabling.


| Equipment Inventory | WiFi Dashboard |
| --- | --- |
| <img src="assets/devices.png" width="540" alt="Compact device inventory with device artwork, management address and source-specific status"> | <img src="assets/wifi.png" width="540" alt="WiFi radio, client signal and wireless traffic dashboard"> |
| Device profiles, editable connection details, firmware or OS, and dedicated health pages. | Supported AP radios, client associations, signal and traffic history. |

## Watch your VPN

WireGuard interface and peer observations, handshake age and separate received/sent traffic are available through supported gateway telemetry.


## An AI engineer with evidence

Choose the whole network or an enrolled device, select read-only troubleshooting checks, and inspect the sanitized evidence before explicitly sending a review to your chosen provider. Reviews explain observed health, separate hypotheses from facts, and retain source records and timestamps.

- Multiple encrypted provider profiles and explicit model selection.
- Device credentials and AI-provider keys stay separate.
- Local evidence preview before an outbound review request.
- Retained network and device reviews for later investigation.

AI Engineer is troubleshooting-only. It does not propose or execute device configuration changes, and no operational writer is connected.

## Desktop detail. Phone access.

The responsive interface brings the same network observations to desktop and mobile, with compact navigation, bounded lists and focused information windows.

<div align="center">
<img src="assets/mobile-overview.png" width="360" alt="NetwOS Overview on a phone in Dark theme">
&nbsp;&nbsp;
<img src="assets/mobile-wifi.png" width="360" alt="NetwOS WiFi dashboard on a phone in Dark theme">
</div>

## Built for local networks

The current application runs on a standalone Rust backend, with a React/Astryx interface and SQLite history. The native Linux build runs without a Go fallback. Original Go and earlier Rust versions are retained privately for rollback. This showcase does not distribute application source, binaries or deployment data.

The current build includes OPNsense, supported OpenWrt AP telemetry, SODOLA status, 8311 ONU observations, computer-agent telemetry and profile-based SNMPv3 collection. Capabilities depend on the exact device, firmware and adapter. The GitHub-backed profile catalog supports validated syncing and a local cache.

Local accounts with authenticator setup and recovery, encrypted application backups, event history and administrative auditing are part of the workspace. Devices continue operating independently of the dashboard.

## Coming next

- **Controlled beta:** access is coordinated individually. This preview repository does not provide an application download or self-service enrollment.
- **Kiosk mode:** a focused display for a touchscreen, wall panel or always-on network station. Coming soon.

This repository contains preview media and this README only. The current screenshots show fictional devices, application counters, traffic history and WiFi associations served by an isolated copy of the current interface. Visible addresses are hidden. They do not publish an operational network or demonstrate universal device compatibility.

## For your environment

NetwOS is being built for home labs and small businesses that want a self-hosted workspace across their chosen equipment. Custom integrations, additional data points and dashboards for specific operational metrics can be discussed.

**Interested in controlled beta access or a custom integration? Contact netwos[@]fmhmx.com.**
