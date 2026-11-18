**English** · [Русский](%D0%AF%D0%B4%D1%80%D0%BE-Xray)

# Xray and sing-box: what they are and how they differ

Xray-core and sing-box are two open-source programs that implement VLESS and other modern protocols. They are called "cores": they run without windows or buttons, and dozens of VPN apps and server panels are built on them.

## What a "core" is

A VPN app usually has two parts. The shell is the window with the Connect button, the server list and the settings. The core is the program that does the real work: it sets up the connection to the server with the chosen protocol, encrypts the data and decides which traffic goes where.

The same core runs on the user's device and on the server; only the configuration differs. So "a server on Xray" or "a client on sing-box" refers to the core.

## Xray-core

Xray appeared in November 2020 as a fork of the V2Ray project. It is developed by the **Project X** (XTLS) community; the code is written in Go and open under the MPL 2.0 licence.

Xray is where the new technology of this family is created:

- the [VLESS](VLESS) protocol and the XTLS Vision flow;
- [REALITY](REALITY), connection security without a domain or certificate of your own;
- the [XHTTP](XHTTP) transport.

Besides VLESS, Xray supports VMess, Trojan, Shadowsocks, SOCKS, HTTP and WireGuard, routes traffic by rules and handles DNS. It is configured with a JSON file that describes incoming (`inbounds`) and outgoing (`outbounds`) connections.

## sing-box

sing-box is a younger project of the SagerNet community, also in Go, under the GPL 3.0 licence. Its author calls it "the universal proxy platform".

- It supports a very wide range of protocols: VLESS, VMess, Trojan, Shadowsocks, Hysteria2, TUIC, WireGuard and others.
- The virtual network interface (TUN) is built into the core, which makes it convenient for apps that behave like an ordinary VPN.
- It is designed to be embedded in apps for Android, iOS and desktop systems.

sing-box has its own configuration format: JSON as well, but not compatible with Xray's.

## How they differ

- **New VLESS features** appear in Xray first: sing-box supports VLESS, Vision and REALITY, but not every Xray transport.
- **The range of protocols** is wider in sing-box, especially for QUIC-based ones.
- **Servers** are more often set up on Xray, usually with a control panel such as 3x-ui or Marzban.
- **Clients** exist on both cores: v2rayN and v2rayNG work with Xray; Hiddify, NekoBox and many mobile apps work with sing-box.

The cores are compatible at the protocol level: a sing-box client connects to an Xray server and the other way round, as long as both sides support the chosen combination of protocol, transport and encryption.

## And what about V2Ray

V2Ray is the original project Xray grew out of; VMess and the first version of VLESS appeared there. It is still developed (by the v2fly community), but it has no REALITY, Vision or XHTTP. The words "V2Ray client" in app names often date from that time and mean compatibility with this family of protocols, not a particular core.

## Xray in StayReady

StayReady servers run Xray, and the main protocol of the apps is VLESS with REALITY. The user does not install a core, write a configuration file or import links: all of that is already built into the apps for Windows, macOS, Linux and Android. The service's protocols are listed on the [Why StayReady](Why-StayReady) page; the apps are on the [download page](Download).

## Common questions

**Is Xray a VPN?**

Xray is a core: a program that implements protocols such as VLESS. A VPN app or a VPN service is built on top of it by adding an interface, servers and management.

**How does Xray differ from V2Ray?**

Xray is a fork of V2Ray that appeared in 2020. It has XTLS Vision, REALITY and XHTTP, which V2Ray lacks; the basic protocols are shared.

**Which is better, Xray or sing-box?**

It depends on the task. New VLESS features reach Xray first, while sing-box supports more protocols and suits mobile apps better. The two are compatible with each other.

**Can a sing-box client connect to an Xray server?**

Yes, as long as both sides support the chosen protocol, transport and encryption, for example VLESS + REALITY over TCP.

**Do I need to install Xray to use StayReady?**

No. Everything needed is already built into the StayReady apps: [download the app](Download) and press Connect.

[**VLESS** The lightweight protocol of the Xray project: design, encryption, comparison with WireGuard and OpenVPN. *Read →*](VLESS) [**REALITY** The connection security layer of the XTLS project: TLS 1.3 without a domain or certificate of your own. *Read →*](REALITY) [**XHTTP** The Xray transport that carries data as ordinary HTTP requests: modes, HTTP/2 and HTTP/3, CDNs. *Read →*](XHTTP)

Updated: November 15, 2026

---

*This page is a copy of [https://stayready.space/protocols/xray/](https://stayready.space/protocols/xray/).*
