<p align="center"><img src="logo.svg" width="120" alt="INS logo"></p>

# INS - Monitor

**Internet Network Static - Monitor** — a lightweight native Rust network
speed monitor for Windows. Aplikasi pantau kecepatan jaringan yang ringan,
ditulis dengan Rust native.

Part of the **Internet Network Static (INS)** suite, together with
[INS - Manager](https://github.com/internet-network-static/ins-manager).

## Features

- Live download/upload speed in a compact always-on-top panel or a
  minimal bottom bar
- Automatic connection label: Wi-Fi (with SSID), LAN, cellular, or VPN
- Per-app traffic panel, with an accurate ETW mode
- Traffic history and settings, system tray, single instance
- Very light: targets under 0.5% idle CPU and under 40 MB RAM
- No telemetry and no cloud dependency; the only outbound traffic is an
  ICMP ping used for latency

## Download

Releases are published on the
[Releases page](https://github.com/internet-network-static/ins-monitor/releases).
The app is portable: unzip and run `INS-Monitor.exe`, no installer needed.

## Updates

Installed copies can update themselves from this repository. Update
manifests are signed (Ed25519) and every download is verified against its
SHA-256 hash before installation, with automatic rollback if anything
fails.

## Status

v0.1.0 is in first user testing. The self-updater arrives in v0.1.1.
