# MyExe VPN v1.2.3

**Experimental** - early software under active development. Expect rough edges
and breaking changes between releases. Use at your own risk.

## What's new in v1.2.3
- **Connects on more networks.** When a connection attempt fails, the app now
  tries a different connection strategy each time instead of repeating the same
  one, and it remembers what worked on each network.
- **Better carrier detection.** The app recognises more mobile operators and
  carrier home routers, and finds more of the operator's own hosts to connect
  through.
- **Full Power goes all in.** After a failed attempt in Full Power, every
  strategy setting is pushed to its maximum.

## Highlights
- One-click **AUTO** mode: automatic server discovery, testing and failover.
- **USER** mode: run your own servers or imported subscriptions (VLESS, VMess,
  Trojan, Shadowsocks, Hysteria2, TUIC, SSH, WireGuard, SSR, Snell, and more).
- **System-wide tunnel** (TUN) with automatic system-proxy fallback.
- **Stealth:** adaptive DPI evasion, TLS fragmentation and CDN domain-fronting
  (Cloudflare and CloudFront) to survive deep-packet inspection.
- **Wi-Fi hotspot** sharing with a captive-portal login and per-device access.
- **Leak protection:** kill-switch and fake-DNS, plus encrypted DNS and bridges.
- **Blocks ads and trackers** device-wide and for every hotspot client.

## Install
Download `MyExe-VPN-Setup-1.2.3.exe` below and run it. The installer is
code-signed, but because the publisher is independent, SmartScreen may still warn:
click **More info** then **Run anyway**. Launch as **Administrator** for the
system-wide tunnel and the hotspot.

## Notes
- Windows 10/11, 64-bit.
- Provided as-is, without warranty. See LICENSE.
