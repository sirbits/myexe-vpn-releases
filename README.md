<p align="center">
  <img src="docs/assets/logo.svg" width="96" alt="MyExe VPN logo">
</p>

<h1 align="center">MyExe VPN</h1>

<p align="center">
  <b>A free, stealth-focused VPN client for Windows.</b><br>
  One click to connect. It finds and tests working servers for you, routes your
  whole PC through an encrypted tunnel, and keeps working on networks that block
  or throttle VPN traffic.
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Latest release" src="https://img.shields.io/github/v/release/sirbits/myexe-vpn-releases?label=release&color=c15f3c"></a>
  <a href="../../releases"><img alt="Downloads" src="https://img.shields.io/github/downloads/sirbits/myexe-vpn-releases/total?label=downloads&color=4c7a9c"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%2010%20%7C%2011%20(64--bit)-0078d6">
  <img alt="Status" src="https://img.shields.io/badge/status-experimental-orange">
</p>

<p align="center">
  <a href="../../releases/latest"><b>Download</b></a> ·
  <a href="https://sirbits.github.io/myexe-vpn-releases/"><b>Website</b></a> ·
  <a href="RELEASE_NOTES.md"><b>Release notes</b></a> ·
  <a href="../../issues"><b>Report an issue</b></a>
</p>

---

> **Experimental software.** MyExe VPN is under active development. Expect rough
> edges and breaking changes between releases, and use it at your own risk.
>
> This repository distributes the Windows installer only. The source code is not
> part of it.

## Contents

- [Features](#features)
- [Download and install](#download-and-install)
- [Getting started](#getting-started)
- [System requirements](#system-requirements)
- [Verifying your download](#verifying-your-download)
- [Frequently asked questions](#frequently-asked-questions)
- [Privacy and responsible use](#privacy-and-responsible-use)
- [Support](#support)
- [License](#license)

## Features

### Connectivity

| | |
|---|---|
| **One-click connect (AUTO)** | No server list to manage. The app continuously discovers, tests and ranks working servers, picks the fastest, and switches automatically when one slows down or fails. |
| **Bring your own servers (USER)** | Import your own configs or subscription links. Supports VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, SSH, WireGuard, SSR, Snell and more. |
| **System-wide tunnel** | Routes all PC traffic through a TUN adapter, with no proxy to configure in each app. Falls back to a system proxy automatically. |
| **Keeps trying until it connects** | When an attempt fails, the app tries a different connection strategy each time instead of repeating the same one, and remembers what worked on each network. |
| **Knows your carrier** | Recognises mobile operators and carrier home routers and adapts the connection to the network you are on. |

### Privacy and security

| | |
|---|---|
| **Stealth built in** | Adaptive DPI evasion that learns per network, TLS fragmentation, CDN domain-fronting (Cloudflare and CloudFront), traffic shaping and fake-packet techniques help the connection survive deep-packet inspection. |
| **Leak protection** | A host-wide kill-switch holds the block the instant a connection drops, so your real IP stays hidden while the tunnel re-establishes. Fake-DNS stops DNS queries from leaking your browsing. |
| **Ad and tracker blocking** | A self-updating blocklist stops ad and tracker domains for your whole PC and for every device on the hotspot. |

### Sharing

| | |
|---|---|
| **Wi-Fi hotspot** | Turn your PC into a hotspot that shares the protected connection, with a built-in captive-portal login and per-device access control. |

## Download and install

1. Download `MyExe-VPN-Setup-<version>.exe` from the
   [latest release](../../releases/latest).
2. Run the installer. Windows SmartScreen may show a warning because the
   publisher is an independent developer. Click **More info**, then
   **Run anyway**.
3. Launch **MyExe VPN**. Approve the **Administrator** prompt if you want the
   system-wide tunnel or the hotspot; Windows needs it to create the network
   adapter.

To update, install the newer version over the existing one.

## Getting started

| Mode | What to do |
|---|---|
| **AUTO** | Press connect. Server discovery, testing and failover are handled for you. |
| **USER** | Add or import your own servers or a subscription link. The app runs only those. |
| **Hotspot** | Switch it on to share the connection. Devices join the Wi-Fi and sign in on the portal page. |

## System requirements

| | |
|---|---|
| **Operating system** | Windows 10 or Windows 11, 64-bit |
| **Privileges** | Administrator for the system-wide tunnel and the Wi-Fi hotspot. Proxy mode works without it. |
| **Hotspot** | A Wi-Fi adapter |

## Verifying your download

The installer and the application are code-signed. To check a download, right-click
the file, open **Properties**, then **Digital Signatures**. The signer name should
be **Team zeru**. If the tab is missing or the name is different, do not run the
file; download it again from this repository.

## Frequently asked questions

**Why does Windows SmartScreen warn about the installer?**
SmartScreen warns about files from publishers it has not seen often. The installer
is signed, but by an independent developer rather than a large vendor.

**Is it really free?**
Yes. It is free of charge for personal, non-commercial use.

**Do I have to run it as Administrator?**
Only for the system-wide tunnel and the hotspot. Ordinary proxy mode runs without
administrator rights.

**Where is the source code?**
It is not published. This repository hosts installer downloads and documentation.

## Privacy and responsible use

MyExe VPN is intended for lawful privacy and for access to an open internet. In
AUTO mode your traffic may be routed through community or public servers operated
by third parties; treat such connections as you would any public network. You are
responsible for complying with your local laws and with the terms of any service
you reach through it.

## Support

Found a bug or have a request? Open an issue on the [Issues](../../issues) page
and include your Windows version, the app version, and what you were doing when
the problem occurred.

## License

MyExe VPN is free for personal, non-commercial use and is distributed in binary
form only. It is provided **as-is, without warranty of any kind**. See
[LICENSE](LICENSE) for the full terms.

<!-- v1.2.3 -->
