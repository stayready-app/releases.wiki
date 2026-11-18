**English** · [Русский](%D0%9F%D0%BE%D1%87%D0%B5%D0%BC%D1%83-StayReady)

# Several protocols. One VPN that stays connected.

StayReady is a VPN for Windows, macOS, Linux, Android and Android TV for people who need a connection that simply works: at home, at work, on the road and on public Wi-Fi. Most VPN services rely on a single protocol. StayReady connects in several ways: VLESS, an SSH tunnel, a DNS tunnel, an RTSP tunnel and its own protocol, StayReady Data Transport.

[Download for free](Download) [See pricing](Pricing)

## Protocols and transports

In StayReady the protocol (what is carried) and the transport (how it reaches the server) are two separate choices. Networks treat traffic differently: home internet, a mobile network, Wi-Fi in a hotel or an office. With several ways to connect, the VPN keeps working where a single protocol would be unstable.

**VLESS + REALITY** over HTTPS (TLS)

The main way to connect: VLESS with REALITY, served by Xray on our servers. VLESS is a modern lightweight protocol with very little overhead, carried over TLS on port 443, like any secure website. Fast, and suited to everyday use.

In the apps

**VLESS** over an SSH tunnel

The same VLESS inside an SSH connection, the standard protocol administrators use to reach servers. An alternative for networks where the main way is unstable.

In the apps

**VLESS** over a DNS tunnel

The data travels as DNS queries, through the same service that turns site names into addresses. It is noticeably slower than the other ways, but DNS is available on almost every network. Few VPN services offer such a transport.

In the apps

**VLESS** over an RTSP tunnel

The same VLESS inside RTSP, the video streaming protocol that IP cameras and media servers use. One more reserve way for networks where the main one is unstable; you choose it by hand in the app's settings.

In the apps

**StayReady Data Transport** over WebSocket

Our own protocol over a standard secure web connection (WebSocket over TLS). More about it below.

In the apps

**StayReady Data Transport** over UDP

A variant of our protocol for networks where UDP works well: less delay for calls, video and games.

In the apps

**VLESS** over XHTTP

XHTTP is a transport of Xray that carries data as ordinary HTTP requests. We are building it in as one more way to connect.

In development

**VLESS** over HTTP/2

VLESS inside HTTP/2, the protocol most websites use today.

In development

**StayReady Data Transport** over HTTP/2

Our protocol inside HTTP/2, the protocol most websites use today.

In development

**StayReady Data Transport** over QUIC

Our protocol over QUIC, the fast transport underneath HTTP/3.

Planned

**StayReady Data Transport** over WebRTC

Our protocol over WebRTC, the technology behind video calls in the browser.

Planned

You do not have to understand any of this: with **Automatic** the app connects the main way and picks the server itself. If the connection is unstable on your network, choose the protocol and the transport by hand in the app's settings, under **Connection protocol**.

What these protocols are and how they work is explained in separate articles: [VLESS](VLESS), [REALITY](REALITY), [XHTTP](XHTTP), [the SSH tunnel](SSH-tunnel), [the DNS tunnel](DNS-tunnel), [the RTSP tunnel](RTSP-tunnel) and the [overview of VPN protocols](Protocols).

## StayReady Data Transport: our own protocol

StayReady Data Transport (SRDT) is a protocol we designed and wrote ourselves, from scratch. It is completely original: it is not based on WireGuard, OpenVPN or IKEv2 and is not a modification of any of them.

Why not simply take WireGuard? It is a good protocol, but like other classic VPN protocols it expects a network where UDP passes freely and without loss. On mobile, hotel and corporate networks that is often not the case: UDP is slowed down or lost, and the connection becomes unstable. SRDT was designed for exactly such conditions.

- All the connections of your apps travel as one shared stream.
- Over WebSocket it runs on a standard secure web connection on port 443, encrypted by TLS, the same standard that protects banking websites. There the protocol does not repeat what TLS already provides, so its overhead is small.
- Over UDP it has its own encryption and delivery control and gives less delay where the network passes UDP well.

StayReady Data Transport already works in every StayReady app, for Windows, macOS, Linux, Android and Android TV, over WebSocket and over UDP. HTTP/2 is in development; QUIC and WebRTC come next.

## Smart routing: one of the most flexible among VPN apps

Most VPN apps know two states: everything through the VPN or nothing. StayReady decides for each site, app and address separately, and it works sensibly right after installation.

### Works out of the box

The apps come with a ready list of popular sites that need a local address: banks, government services, marketplaces. While you are in the country of such a service it opens directly, past the VPN, as if it were off; when you are abroad it goes through a StayReady server in that country. You do not switch the VPN off to pay a bill and do not forget to switch it back on.

A second ready rule covers the sites of the country you are in: their national domains (.ru, .рф and .su in Russia, .kz in Kazakhstan, and so on) open directly while you are there.

### And you can tune everything

- One list of rules that you put in order yourself: the rules are checked from the top and the first one that matches decides, so a rule moved higher wins. The last line, "Everything else", takes all the remaining traffic.
- Site rules: a site goes directly, through the VPN or, on ADVANCED, through a server in the country you choose, even while you are in that country yourself. A rule can cover the subdomains too.
- App rules (Windows and Android): a particular program or app goes directly or only through the VPN.
- Address rules: your home network, a printer or a network drive stay reachable directly, and a chosen address or subnet can be sent through the VPN instead.
- All UDP traffic (calls, games) is one more rule in the list, and DNS queries can go directly with one switch.
- The ready rules are yours to change: move them, remove them or put your own rule above any of them.
- On BASIC and ADVANCED your site rules are saved to your account and follow you to every device.

How to set the rules is shown step by step in the guides for [Windows](Windows-guide) (the same in macOS and Linux) and [Android](Android-guide).

## Keeps working when the network does not

Unstable Wi-Fi, mobile internet on the move, switching from one network to another: the app checks the connection itself and restores it without manual reconfiguration. With automatic server selection StayReady moves to another available server if the current one stops answering.

## Protection on public networks

In a café, hotel, airport or train the traffic between your device and the StayReady server is encrypted: neither the owner of the network nor other people on the same Wi-Fi can read or alter it.

## A free start without registration

Install the app and connect: FREE gives you 1 GB a day for the first 7 days, then 256 MB and 90 minutes every day, without an account, email or bank card. You need an account only when you decide to buy a plan.

## One account for all devices

You sign in with a one-time code from your email: there is no password to invent or keep. Licenses bought for your email appear in your account by themselves, and all devices, plans and purchases are there.

## Clear limits and fair payment

The traffic and time you have left are shown right in the app. The price and currency are shown before you pay, and a plan is paid for a month or a year. When a plan ends, the VPN does not disappear: the device moves to FREE.

## You decide what goes through the VPN

Rules for sites, apps and IP addresses: for example, local services and your home network go directly, everything else through the VPN. On paid plans site rules are saved to your account.

## Choose a server and see how well it works

On ADVANCED you choose the country and city yourself, and each server in the list shows how well it is working right now.

## No ads and no trackers

The apps show no ads and contain no third-party advertising or analytics services. They do not ask for access to your files, contacts, messages or location.

## A real company and support

StayReady is run by a company registered in the Republic of Kazakhstan; its details are published on the Payment and Refund page. Payments are processed by banks and payment providers, so your card details never reach us. On paid plans you report a problem right from the Windows or Android app, with snapshots of its window and its logs attached, and follow the report's state there.

## Honest about data

We do not promise "complete anonymity". Instead we say plainly what the apps send to StayReady and what our servers see: your IP address, how much traffic you use and for how long (to apply the limits of your plan), and the addresses of the sites your traffic goes to, as with any VPN.

All of it is described in the [Privacy Policy](https://stayready.space/privacy-policy/). Before the first connection the app shows the same notice and sends nothing until you agree.

## What StayReady is for

StayReady is a tool for protecting your data and keeping a stable connection:

- working and studying from cafés, hotels, airports and co-working spaces;
- protecting your messages, sign-ins and payments on public Wi-Fi;
- a steady connection on the road and when your device switches between Wi-Fi and mobile data.

Use the service lawfully. You are responsible for making sure that your use of a VPN is permitted by the laws that apply to you. StayReady must not be used for unlawful purposes, to infringe the rights of others, to send spam or to attack other networks: see [Acceptable use](https://stayready.space/terms-of-service/#use) in the Terms of Service.

P2P and torrent traffic, port scanners and mass-mailing bots are not allowed through StayReady servers. For a violation we may warn you, suspend paid licenses (the devices then work as on FREE) or, in serious cases, block access. We tell you the reason, and every measure can be appealed: see [Violations, suspension and appeals](https://stayready.space/terms-of-service/#termination).

## Common questions

**Which protocols does StayReady support?**

Two protocols. VLESS with REALITY travels over HTTPS (TLS), over an SSH tunnel, over a DNS tunnel or over an RTSP tunnel. StayReady Data Transport, our own protocol, travels over WebSocket or over UDP. XHTTP and HTTP/2 are in development; QUIC and WebRTC are planned.

**What is an RTSP tunnel?**

RTSP is the protocol that streams video from IP cameras and media servers. In an RTSP tunnel the VPN data travels inside such a stream. It is a reserve way to connect for networks where the main one is unstable, and you choose it by hand under Connection protocol in the app's settings.

**Is StayReady based on WireGuard?**

No. StayReady does not use WireGuard, AmneziaWG, OpenVPN or IKEv2. The apps work with VLESS and with StayReady Data Transport, our own protocol, which is completely original and is not built on WireGuard.

**Does StayReady support VLESS and REALITY?**

Yes, VLESS with REALITY is the main protocol of the apps, and our servers run Xray. You do not need to import keys, links or configuration files: install the app, press Connect, and it sets everything up itself.

**Does StayReady have XHTTP?**

It is in development: XHTTP, a transport of Xray, will be one more way to carry VLESS. This page will say so when it reaches the apps.

**What is a DNS tunnel and when is it useful?**

With a DNS tunnel the VPN data travels inside DNS queries. It is the slowest transport: a reserve for staying in touch, not a way to watch video. It helps on networks where the other ways to connect are unstable, because DNS is available almost everywhere.

**Will my bank and government services work with the VPN on?**

Yes. The apps come with a list of popular services that need a local address, and each opens directly, past the VPN, while you are in its country. If a site you need is not on the list, add a "Direct" rule for it in a few seconds.

**Which protocol should I choose?**

Leave **Automatic**: the app connects the main way and picks the server itself, and for most networks nothing else is needed. If the connection is unstable on a particular network, try another transport by hand in the app's settings, under **Connection protocol**, and press Apply; the VPN reconnects with the new choice.

## Try it for free

Install StayReady and connect in a minute. You can move to BASIC or ADVANCED later without reinstalling.

[Download StayReady](Download) [How to use it](Help)

---

*This page is a copy of [https://stayready.space/why-stayready/](https://stayready.space/why-stayready/).*
