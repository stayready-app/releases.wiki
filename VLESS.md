**English** · [Русский](%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB-VLESS)

# VLESS: what the protocol is and how it works

VLESS is a lightweight protocol for carrying traffic between a device and a server. It appeared in 2020 in the V2Ray project, is developed today in Xray, and has become one of the most widely used protocols in modern VPN apps. This page explains how it is built, what it can do and how it differs from the others.

## What VLESS is

VLESS is an application-layer protocol: it defines how a client tells a server where the data should go, and how the server recognises a client it knows. The name is usually read as "VMess less": VLESS was designed as a simpler replacement for VMess, the earlier protocol of V2Ray.

Strictly speaking, VLESS is a proxy protocol, not a VPN in the classic sense. But an app that creates a virtual network interface and sends all of the device's traffic through VLESS behaves like any VPN: the browser, messengers and every other program go through it. Hence "VLESS VPN" or "a VPN with VLESS".

The protocol is open: its specification and source code are published. The main implementation is **Xray-core** by the XTLS project; the second most common is **sing-box**; both are covered in [Xray and sing-box](Xray).

## How VLESS works

The main idea is to do nothing unnecessary. At the start of a connection the client sends a short header:

- the protocol version;
- a **UUID**, the user's identifier, by which the server decides whether to accept the connection;
- the command (TCP or UDP) and the destination address.

The server answers with an even shorter header, and from then on data flows both ways with no further wrapping. The protocol has no state to negotiate in advance and does not depend on the system clock; VMess, by contrast, needs the client's and the server's clocks to agree.

The result is the defining property of VLESS, low overhead: almost nothing is added to the data, and the processor spends no time encrypting it a second time.

## Encryption: TLS and REALITY

VLESS itself does not encrypt data, and that is deliberate. Encryption is left to an outer layer, and the protocol is meant to be used only together with one:

- **TLS**, the standard that protects websites over HTTPS. The server needs a domain and a certificate.
- **[REALITY](REALITY)**, developed by the XTLS project and added to Xray in 2023. The connection is established as TLS 1.3, but the server needs no domain or certificate of its own, and the client verifies the server by a key it knows in advance.

Most of a user's traffic is HTTPS, which is already TLS, so the encrypted tunnel carries data that is encrypted once more. To avoid encrypting such data twice, Xray has a flow-control mode called **XTLS Vision** (`xtls-rprx-vision` in configuration).

VLESS must not be used without TLS or REALITY: the data would travel in plain text.

## Transports: TCP, XHTTP, WebSocket, gRPC

VLESS separates the protocol from the transport, the way the data reaches the server. The same VLESS can travel:

- directly over TCP, the simplest and fastest option;
- over **[XHTTP](XHTTP)**, a transport of Xray that carries data as ordinary HTTP requests (HTTP/1.1, HTTP/2 or HTTP/3);
- over WebSocket or gRPC, earlier transports that Xray is gradually replacing with XHTTP.

The transport affects speed and latency, and which intermediaries (a CDN, for example) the connection can pass through.

## How VLESS differs from other protocols

- **VMess**: the predecessor from the same project. It has its own encryption and a time-based check; VLESS is simpler and lighter.
- **Trojan**: a similar idea, a simple protocol over TLS with a password instead of a UUID. VLESS has more transports, and REALITY.
- **WireGuard**: a classic network-layer VPN. It runs over UDP only, is very fast and easy to set up, but expects a network where UDP passes freely. VLESS runs over TCP and TLS on port 443.
- **OpenVPN**: a mature protocol with its own packet format over UDP or TCP. Dependable, but noticeably heavier and usually slower.
- **Shadowsocks**: a lightweight proxy protocol with its own encryption and no TLS.

No protocol is the best everywhere: WireGuard is a good fit for a stable network with no limits on UDP, VLESS for places where ordinary TLS on port 443 is what works. More in the [comparison of VLESS, WireGuard and OpenVPN](VLESS-vs-WireGuard).

## Strengths and weaknesses

### Strengths

- Low overhead and high speed.
- Runs over TCP and TLS on port 443, like secure websites.
- Flexible: several transports and two kinds of encryption.
- Open source, with several independent implementations.

### Weaknesses

- Without TLS or REALITY the protocol does not protect the data.
- Manual setup is harder than WireGuard's: there are many parameters, and a mistake is easy to make.
- Operating systems do not support it natively; a separate app is needed.
- Over TCP, UDP traffic (calls, games) gets more delay than with UDP-based protocols.

## Where VLESS is used

On servers VLESS is usually served by Xray-core or sing-box. There are many clients: v2rayN for Windows, v2rayNG for Android, Hiddify, NekoBox and others. In these a server is added with a `vless://…` link, a QR code or a subscription, a list of servers issued by a provider.

The other approach is the app of a VPN service with VLESS built in: the user imports nothing, and the app obtains the server and its parameters by itself.

## VLESS in StayReady

In StayReady, VLESS with REALITY is the main protocol of the Windows, macOS, Linux and Android apps; the servers run Xray. Besides the ordinary TLS connection, the same VLESS can travel over an SSH tunnel, over a DNS tunnel and over an RTSP tunnel. The XHTTP and HTTP/2 transports are in development.

There are no keys, links or configuration files to import: with **Automatic** the app connects the main way and picks the server itself, and the protocol and transport can be chosen by hand in the settings, under **Connection protocol**. The full list of protocols is on the [Why StayReady](Why-StayReady) page, the apps on the [download page](Download).

## Common questions

**Is VLESS a VPN or a proxy?**

Formally it is a proxy protocol. But an app that sends all of a device's traffic through it works as a VPN, which is why people say "VLESS VPN".

**Does VLESS encrypt traffic?**

The protocol itself does not. Encryption comes from the outer layer, TLS or REALITY. With either of them the data is protected the same way as when you open a website over HTTPS.

**What is VLESS + REALITY?**

VLESS whose outer layer is REALITY: the connection is established as TLS 1.3, but the server needs no domain or certificate of its own, and the client verifies the server by a key it already knows.

**Which is faster, VLESS or WireGuard?**

On a network where UDP passes freely, WireGuard usually has lower latency. VLESS runs over TCP and adds almost no overhead, so in practice speed depends on the server and the network more than on the protocol.

**Which app do I need for VLESS?**

Any client based on Xray or sing-box if you have your own server or a subscription, or the app of a VPN service with VLESS built in, where nothing has to be set up.

**Does StayReady support VLESS?**

Yes, VLESS with REALITY is the main protocol of the StayReady apps for Windows, macOS, Linux and Android. The app cannot be pointed at someone else's server: it works with StayReady servers. [Download StayReady](Download).

[**REALITY** The connection security layer of the XTLS project: TLS 1.3 without a domain or certificate of your own. *Read →*](REALITY) [**XHTTP** The Xray transport that carries data as ordinary HTTP requests: modes, HTTP/2 and HTTP/3, CDNs. *Read →*](XHTTP) [**VLESS vs WireGuard vs OpenVPN** A comparison by design, transport, speed and ease of setup. *Read →*](VLESS-vs-WireGuard)

Updated: November 15, 2026

---

*This page is a copy of [https://stayready.space/protocols/vless/](https://stayready.space/protocols/vless/).*
