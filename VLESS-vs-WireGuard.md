**English** · [Русский](VLESS-%D0%B8%D0%BB%D0%B8-WireGuard)

# VLESS vs WireGuard vs OpenVPN: how VPN protocols differ

WireGuard, OpenVPN and IKEv2 are classic VPN protocols; VLESS belongs to a newer family. They are built differently and are good at different things, so "which is best" only makes sense together with "for what".

## Each one in brief

- **OpenVPN** (2001) is the oldest of the four. Its own protocol built on TLS and the OpenSSL library, over UDP or TCP. Mature, flexible, supported by almost any equipment.
- **IKEv2/IPsec** (2005) is a standard built into Windows, macOS, iOS and Android. It runs over UDP and copes well with a change of network (MOBIKE).
- **WireGuard** (2016, in the Linux kernel since 2020) is deliberately minimal: a few thousand lines of code, one set of modern algorithms, UDP only.
- **[VLESS](VLESS)** (2020) is the lightweight protocol of the Xray project. It does not encrypt by itself: it runs inside TLS or REALITY, as a rule over TCP on port 443.

## Design

WireGuard, OpenVPN and IKEv2 are network-layer VPNs: they create a virtual network interface and carry whole IP packets through it. To the system it is one more network card.

VLESS is a proxy protocol by origin: it carries connections, not packets. The app it is built into creates the virtual interface itself, assembles connections from the packets and sends them through VLESS. The user sees no difference, all of the device's traffic goes through the server, but it explains the other differences.

## Transport and ports

- **WireGuard**: UDP only, any port (51820 by default). Its packets have their own recognisable format.
- **IKEv2/IPsec**: UDP, ports 500 and 4500.
- **OpenVPN**: UDP or TCP, port 1194 by default; in TCP mode it can run on port 443.
- **VLESS**: TLS over TCP on port 443, the same transport secure websites use; there are also variants over HTTP ([XHTTP](XHTTP)).

This decides on which networks a protocol works without surprises. On hotel, corporate and some mobile networks UDP is rate-limited or allowed only on certain ports; TCP on port 443 is available almost everywhere, because the whole web runs on it.

## Speed and latency

- On a network where UDP passes freely, **WireGuard** is usually the fastest: little code, it runs in the system kernel, and latency is minimal. For games and calls that is noticeable.
- **VLESS** adds almost nothing to the data and does not encrypt it a second time, so its throughput is close to that of an ordinary TLS connection. But TCP adds delay when packets are lost, especially for UDP traffic inside the tunnel.
- **OpenVPN** is noticeably heavier than both: more overhead, and it runs outside the kernel.
- **IKEv2** is close to WireGuard in speed and recovers quickly when a device moves from Wi-Fi to mobile data.

In practice speed is limited by the server and the path to it more often than by the protocol.

## Setup and apps

- **IKEv2** needs no app: the system's own settings are enough.
- **WireGuard** is set up with a short file or a QR code; there are official apps for every platform.
- **OpenVPN** uses an `.ovpn` file and OpenVPN Connect or a similar app.
- **VLESS** needs an app based on [Xray or sing-box](Xray) and a `vless://` link or a subscription. It has more parameters than the others; the apps of VPN services hide them from the user.

## Which to choose

- A home or office network with no limits on UDP, games, calls: **WireGuard**.
- No apps may be installed, managed devices: **IKEv2**.
- Old equipment, routers, corporate infrastructure: **OpenVPN**.
- Networks where only ordinary HTTPS on port 443 works reliably: **VLESS**.

A separate line of development is WireGuard variants with a changed packet format (AmneziaWG, for example) and QUIC-based protocols (Hysteria2, TUIC). All the families are covered on the [VPN protocols](Protocols) page.

## What StayReady uses

StayReady does not use WireGuard, OpenVPN or IKEv2. The apps for Windows, macOS, Linux and Android work with VLESS with REALITY and with our own protocol, [StayReady Data Transport](StayReady-Data-Transport), which has a variant over UDP for networks where UDP works well. You do not have to choose: with **Automatic** the app connects the main way and picks the server itself. The apps are on the [download page](Download).

## Common questions

**Which is faster, VLESS or WireGuard?**

On a network with no limits on UDP it is usually WireGuard, especially in latency. Where UDP is slowed down or lost, VLESS over TCP is more stable.

**Which is more secure: VLESS, WireGuard or OpenVPN?**

Set up correctly, all three use modern strong cryptography. WireGuard and OpenVPN encrypt by themselves; VLESS relies on TLS 1.3 or REALITY and must not be used without one of them.

**Why does VLESS run on port 443?**

Because its outer layer is ordinary TLS, the same as websites use over HTTPS, and the standard HTTPS port is 443.

**Can VLESS be set up without an app, with the system alone?**

No. Windows, Android, iOS and macOS have IKEv2 and other classic protocols built in; VLESS needs a separate app.

**Which protocol does StayReady use?**

VLESS with REALITY and our own protocol, StayReady Data Transport. The apps do not use WireGuard, OpenVPN or IKEv2. [Download StayReady](Download).

[**VLESS** The lightweight protocol of the Xray project: design, encryption, comparison with WireGuard and OpenVPN. *Read →*](VLESS) [**VPN protocols** An overview of the families: classic VPNs, protocols over TLS, QUIC and tunnels. *Read →*](Protocols) [**StayReady Data Transport** StayReady's own protocol: why it exists and how it works over WebSocket and UDP. *Read →*](StayReady-Data-Transport)

Updated: November 15, 2026

---

*This page is a copy of [https://stayready.space/protocols/vless-vs-wireguard/](https://stayready.space/protocols/vless-vs-wireguard/).*
