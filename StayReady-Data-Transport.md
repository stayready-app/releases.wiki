**English** · [Русский](%D0%9F%D1%80%D0%BE%D1%82%D0%BE%D0%BA%D0%BE%D0%BB-SRDT)

# StayReady Data Transport: StayReady's own protocol

StayReady Data Transport (SRDT) is a protocol the StayReady team designed and wrote itself. It is not based on WireGuard, OpenVPN or IKEv2, and it works in the apps for Windows, macOS, Linux and Android alongside VLESS.

## Why one more protocol

Classic VPN protocols, WireGuard, OpenVPN over UDP and IKEv2, expect a network where UDP passes freely and without loss. A home network is like that. Mobile, hotel and corporate networks often are not: UDP is slowed down or lost, and the connection becomes unstable.

[VLESS](VLESS) deals with this by running over TCP and TLS. But it has one way of delivery, a stream inside a TLS connection, and on networks with good UDP it gives no gain in latency. SRDT was designed so that one and the same protocol can travel over different transports: an ordinary secure web connection as well as UDP.

## How it is built

- **One shared stream.** All the connections of your apps, the browser, messengers, email, travel inside a single connection to the server instead of each opening its own.
- **The protocol is separate from the transport.** SRDT defines how the apps' data is carried; how it reaches the server is up to the chosen transport.
- **Nothing redundant.** Where the transport already provides encryption and reliable delivery, the protocol does not repeat them; where it does not, the protocol provides them itself.

## Transports: WebSocket and UDP

### Over WebSocket

SRDT runs on a standard secure web connection: WebSocket over TLS on port 443. Encryption comes from TLS, the same standard that protects banking websites. The protocol does not duplicate what TLS already does, so its overhead is small.

### Over UDP

In this variant SRDT has its own encryption and its own delivery control. Latency is lower than over TCP, which shows in calls, video and games, but only where the network passes UDP well.

### What comes next

A variant over HTTP/2 is in development; variants over QUIC and WebRTC are planned. Which of them already work in the apps is shown in the list on the [Why StayReady](Why-StayReady) page.

## How SRDT differs from the others

- **From WireGuard:** SRDT is not tied to UDP; the same protocol also runs over TLS on port 443. It is not a modification of WireGuard.
- **From VLESS:** SRDT combines connections into a shared stream and has a variant over UDP with its own encryption.
- **From OpenVPN and IKEv2:** it is not a network-layer VPN with its own packet format but a protocol that carries the apps' connections over standard transports.

A detailed comparison of the classic protocols and VLESS is on the [VLESS vs WireGuard vs OpenVPN](VLESS-vs-WireGuard) page.

## How to use it

StayReady Data Transport works only in the StayReady apps and only with StayReady servers: third-party clients do not have it. In the apps for Windows, macOS, Linux and Android it is chosen in the settings, under **Connection protocol**: the protocol is **StayReady Data Transport**, the transport **WebSocket** or **UDP**. The VPN reconnects after the choice.

You do not have to understand any of this: with **Automatic** the app connects the main way and picks the server itself. The apps are on the [download page](Download).

## Common questions

**What is SRDT?**

StayReady Data Transport is the StayReady VPN service's own protocol. It carries the apps' connections as a shared stream and works over WebSocket with TLS or over UDP.

**Is SRDT based on WireGuard?**

No. It is an original protocol: it is not based on WireGuard, OpenVPN or IKEv2 and is not a modification of any of them.

**Which should I choose, VLESS or StayReady Data Transport?**

Leave Automatic on. If you want to choose yourself: on a network with good UDP, try StayReady Data Transport over UDP for lower latency; elsewhere, VLESS or the WebSocket variant.

**Can SRDT be used in another app?**

No. The protocol works only in the StayReady apps for Windows, macOS, Linux and Android.

**Is there anything to set up?**

No. The app obtains keys, server addresses and the other parameters itself. [Download StayReady](Download).

[**VLESS vs WireGuard vs OpenVPN** A comparison by design, transport, speed and ease of setup. *Read →*](VLESS-vs-WireGuard) [**VLESS** The lightweight protocol of the Xray project: design, encryption, comparison with WireGuard and OpenVPN. *Read →*](VLESS) [**VPN protocols** An overview of the families: classic VPNs, protocols over TLS, QUIC and tunnels. *Read →*](Protocols)

Updated: November 15, 2026

---

*This page is a copy of [https://stayready.space/protocols/stayready-data-transport/](https://stayready.space/protocols/stayready-data-transport/).*
