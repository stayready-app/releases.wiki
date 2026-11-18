**English** · [Русский](RTSP-%D1%82%D1%83%D0%BD%D0%BD%D0%B5%D0%BB%D1%8C)

# RTSP tunnel: what it is and how a VPN over RTSP works

RTSP is the protocol IP cameras, video recorders and media servers use to stream video. It is open, standardized long ago and found wherever there is video surveillance. Carry VPN data inside such a session instead of video, and you have an RTSP tunnel.

## What RTSP is

RTSP (Real Time Streaming Protocol) controls streaming video. Its first version is RFC 2326 from 1998, the second is RFC 7826 from 2016. The standard port is 554.

RTSP works like a remote control for a player: the client asks for a description of the stream (DESCRIBE), agrees on how it is delivered (SETUP), starts and pauses playback (PLAY, PAUSE) and ends the session (TEARDOWN). The frames themselves usually travel over a separate protocol, RTP.

RTSP is used by IP cameras and video recorders, surveillance systems and media servers, and by players such as VLC, ffmpeg and many others.

## How the video travels

There are two ways to deliver the RTP stream:

- **Over UDP**, on separate ports for video and sound. The delay is lower, but UDP does not pass on every network.
- **Inside the same TCP connection** as the RTSP commands (interleaved mode). Commands and data share one connection, and to the network it is a single ordinary session.

The second way passes home routers and corporate networks more reliably, which is why cameras and players often choose it.

## How an RTSP tunnel works

The app opens an RTSP session with the server the way a video player opens one with a camera, and instead of frames it sends encrypted VPN data inside it. The server receives the data and passes it on to the internet, and the answers come back the same way.

RTSP itself encrypts nothing, so the protection comes from the VPN protocol inside: its data is encrypted all the way from the device to the server.

## Strengths

- **A common protocol.** RTSP runs on home and corporate networks wherever there are cameras or media servers.
- **One connection.** Commands and data share one TCP connection, with no extra ports.
- **Faster than a DNS tunnel.** There is enough bandwidth for websites, messengers and video.

## Limits

- **TCP inside TCP.** As with an SSH tunnel, two layers of retransmission get in each other's way when packets are lost, and the delay grows.
- **Overhead.** The RTSP wrapping adds bytes to every piece, so the speed is usually below that of the main way to connect.
- **A server of its own.** An ordinary RTSP server or camera cannot serve such a tunnel: the other side must be a server that understands this transport.

## The RTSP tunnel in StayReady

In StayReady the RTSP tunnel is one of the transports for [VLESS](VLESS): the same VLESS travels inside an RTSP session. It is a reserve for networks where the main way to connect is unstable. The transport is in the apps for Windows, macOS, Linux and Android and is chosen by hand in the settings, under **Connection protocol**; there is no server or key to set up. The apps are on the [download page](Download).

## Common questions

**What is RTSP?**

A protocol that controls streaming video. IP cameras, video recorders and media servers use it, and so do players such as VLC. The standard port is 554.

**How is an RTSP tunnel different from an ordinary VPN?**

The VPN data does not travel on its own but inside an RTSP session, like a video stream. That adds overhead, so such a tunnel is a reserve way to connect, not the main one.

**Is an RTSP tunnel slow?**

It is usually slower than the main way to connect, but much faster than a DNS tunnel: enough for websites, messengers and video.

**Does StayReady have an RTSP tunnel?**

Yes, as one of the transports for VLESS in the apps for Windows, macOS, Linux and Android. It is chosen by hand, and there is no server to set up. [Download StayReady](Download).

[**SSH tunnel** Port forwarding over SSH: how it works, how it differs from a VPN and where its limits are. *Read →*](SSH-tunnel) [**DNS tunnel** Carrying data inside DNS queries: how it works, why it is slow and when it helps. *Read →*](DNS-tunnel) [**VLESS** The lightweight protocol of the Xray project: design, encryption, comparison with WireGuard and OpenVPN. *Read →*](VLESS)

Updated: November 15, 2026

---

*This page is a copy of [https://stayready.space/protocols/rtsp-tunnel/](https://stayready.space/protocols/rtsp-tunnel/).*
