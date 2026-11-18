**English** · [Русский](%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-Windows)

# StayReady for Windows

Installing, connecting, choosing a location, routing rules, your license and updates.

[Download for Windows](Download) [All help topics](Help)

## Requirements

- **System** — Windows 10 or Windows 11, 64-bit
- **Rights** — An administrator account to install
- **Installer** — StayReady-Setup-…-x64.exe
- **Languages** — English and Russian

## Installing

[![▶](https://stayready-app.github.io/site-media/help/windows/install-video-en.webp)](https://stayready-app.github.io/site-media/help/windows/install-video-en.mp4)
*Video, 2 minutes: download, install and connect.*

1. Download the installer on the [Download](Download) page.
2. Run it and confirm the Windows User Account Control prompt.
3. Follow the installer. On its last page leave **Run StayReady** ticked.

Together with the app the StayReady VPN Service is installed: it keeps the connection while the app window is closed. If the computer has no Microsoft Edge WebView2 component, the installer downloads it: the app window needs it.

StayReady starts together with Windows, minimised to the notification area. This can be turned off in the menu of its icon.

## First start

The first time, the window **Before you connect** opens: what the app sends to StayReady and what StayReady servers can see. Press **Agree and continue**. **Decline** closes the app: without your consent it sends nothing and does not connect.

After that you can connect right away: no account, email or license key is needed. A new computer starts with a 7-day trial from its first connection, 1 GB a day with no time limit, and then has the FREE plan (see [Plans and limits](Help)).

You can read the notice again later: **Account** → **Read the privacy notice**.

## Main screen

On the left are the sections **Home**, **Smart routing**, **Account**, **Diagnostics** and **Settings**, at the bottom **Support**, the EN / RU language switch and the state of the service. At the top right is your plan: Free, Basic or Advanced.

[![The main screen on ADVANCED: the VPN is connected, the server is in the Netherlands.](https://stayready-app.github.io/site-media/help/windows/main-en.webp)](https://stayready-app.github.io/site-media/help/windows/main-en.webp)
*The main screen on ADVANCED: the VPN is connected, the server is in the Netherlands.*

On the left of the card is the big round button: press **Connect** to connect and **Disconnect** to disconnect. The title under it shows the state:

- **Connected**: the VPN works and the connection has been checked.
- **Connecting**, **Reconnecting**, **Checking connection**: the app is setting up or restoring the connection by itself, the button pulses. Nothing needs to be done.
- **Waiting for network**: the computer has no network; the VPN connects when it comes back.
- **Limit reached**: the FREE traffic or time for today has run out (see [Account and license](Windows-guide)).
- **Access unavailable**: the license is suspended or revoked, or the device is not active (see [Account and license](Windows-guide)).
- **Connection problem**: the connection could not be set up (see [common questions](Help)).
- **Disconnected**: the VPN is off.

On the right of the card:

- **Location**: the country and city of the server;
- on FREE **Usage**: traffic and time used today and when the limit is renewed; during the trial its dates; once the limit is used up, the button **Reset — price**;
- on BASIC and ADVANCED **License** instead: until when it is valid, how many days are left and the button **Renew**;
- **VPN traffic**: received and sent over the current connection and in total, and the speed right now.

When the trial or a paid license is about to end, a message appears at the top of the screen; it closes by itself.

Closing the window does not turn the VPN off: the connection keeps working in the background. The window can be zoomed with Ctrl+Plus and Ctrl+Minus or Ctrl and the mouse wheel; Ctrl+0 returns the usual size.

## Choosing a location

On ADVANCED click the **Location** card: the list **Choose location** opens with the flag, country and city of each server. On the right of each server are signal bars: how well it is answering right now.

[![Choosing a location on ADVANCED. Signal bars on the right of each server.](https://stayready-app.github.io/site-media/help/windows/locations-en.webp)](https://stayready-app.github.io/site-media/help/windows/locations-en.webp)
*Choosing a location on ADVANCED. Signal bars on the right of each server.*

- 3–4 green bars: good;
- 2 orange bars: fair;
- 1 red bar: weak;
- grey with a cross: the server is not answering right now.

The first line of the list is **Automatic selection**: the app picks a fast server that is not overloaded by itself. You can return to it at any time.

If you choose a server while the VPN is on, the app switches to it at once; otherwise it is used the next time you connect. The choice is kept after a restart.

On FREE and BASIC the server is chosen automatically and the card says **Automatic selection**.

## Routing

The **Smart routing** section decides what goes through the VPN and what goes directly. It is one list of rules: every connection is checked from the top, and the first rule that fits is used; the rest are not looked at. The last line, **Everything else**, decides about all remaining traffic: **Through VPN** (the default) or **Directly**, and then only what the rules above name goes through the VPN.

A new installation already has ready-made rules in the list: **BitTorrent**, **Services of their own country** and **Sites of the country you are in**; everything else goes through the VPN.

[![The Smart routing section: one list of rules, checked from the top.](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)
*The Smart routing section: one list of rules, checked from the top.*

### Adding a rule

1. Press **Add rule** and choose what it routes. Your own rule: **Site**, **Application** or **IP address or subnet**. Or one of the ready-made rules, if it is not in the list: **Services of their own country**, **Sites of the country you are in**, **BitTorrent**, **All UDP traffic**.

   [![The first step of a new rule: what it is for. Ready-made rules already in the list are pale and marked Already in the list.](https://stayready-app.github.io/site-media/help/windows/add-rule-en.webp)](https://stayready-app.github.io/site-media/help/windows/add-rule-en.webp)
   *The first step of a new rule: what it is for. Ready-made rules already in the list are pale and marked Already in the list.*
2. Fill in what the rule is for: the **site address** without https:// and a path, for example market.example.com, and tick **Include subdomains** if needed; the program's .exe (button **Browse…**); or an IPv4 address or a subnet such as 192.168.1.0/24 for the home network.
3. Choose where to send it: **Directly** (past the VPN, from your own address) or **Through VPN**. For a site on ADVANCED there is also **Through a country's server**: the site sees an address of that country, and while you are in it yourself the site goes directly, unless you tick **Through the server even when I am in this country**.
4. Check the **Result** line at the bottom and press **Add rule**: the new rule goes to the top of the list. When you edit a rule that is already there, the button is **Save**.

[![A rule for a site: the address, where to send it, and the result at the bottom.](https://stayready-app.github.io/site-media/help/windows/site-rule-en.webp)](https://stayready-app.github.io/site-media/help/windows/site-rule-en.webp)
*A rule for a site: the address, where to send it, and the result at the bottom.*

### Order, changes and checks

- Drag a rule with the mouse to change the order, or use the rule's menu: **Move up**, **Move down**, **Move to the top**, **Edit…**, **Remove**.
- A rule that a rule above it always answers first is marked **Never used: rule N fits first**, with the button **Move above it**.
- Changes take effect when you press **Apply** on the **Unsaved changes** bar; it also says whether the VPN reconnects (then the button is **Apply and reconnect**).
- **Check an address…** under the list: type a site or an IP address, and the app shows which rule is used for it. **Restore the default set** brings the list of a new installation back.

### The ready-made rules

- **Services of their own country**: StayReady's list of banks, public services and shops. In their own country these sites open directly, abroad through a StayReady server in that country. **Show** opens the list with a search; click a site to give it a rule of your own, which goes above the list.
- **Sites of the country you are in**: while you are in a country, the sites of its national zone go directly (.ru, .рф and .su in Russia, .kz and .қаз in Kazakhstan). To send one of them through the VPN, add a site rule above.
- **BitTorrent**: torrent clients (qBittorrent, uTorrent, Transmission and others) and the BitTorrent protocol go directly, past the VPN. The rule stays first in the list.
- **All UDP traffic**: calls, games, QUIC and HTTP/3 go directly; ordinary site connections (TCP) follow the other rules.

Under the list is **DNS requests**: how StayReady looks up site addresses; it can go directly, and the order of the rules does not affect it.

Site rules are synced with your account on BASIC and ADVANCED and kept on this computer on FREE. Application and IP address rules always stay on this computer.

## Connection protocol

In **Settings** → **Connection protocol** you choose how the app connects. With **Automatic** StayReady picks the settings itself, and most networks need nothing else.

[![Settings → Connection protocol, chosen by hand: VLESS over the RTSP tunnel.](https://stayready-app.github.io/site-media/help/windows/settings-en.webp)](https://stayready-app.github.io/site-media/help/windows/settings-en.webp)
*Settings → Connection protocol, chosen by hand: VLESS over the RTSP tunnel.*

If the connection is unstable on your network, choose **Manual**, then the protocol and its transport: for VLESS **HTTPS (TLS)**, **SSH tunnel**, **DNS tunnel** or **RTSP tunnel**; for StayReady Data Transport **WebSocket** or **UDP**. Press **Apply**: the VPN reconnects, and open connections are interrupted. If you leave the page without applying, the app asks whether to apply the change.

The choice is available on every plan. The DNS tunnel is much slower than the others: keep it for networks where nothing else works. What the protocols and transports are: [Why StayReady](Why-StayReady).

## Account and license

The **Account** section shows the current plan, its validity, the account email and the limits.

[![The Account section: managing the account, renewing, unbinding the license from this computer.](https://stayready-app.github.io/site-media/help/windows/account-en.webp)](https://stayready-app.github.io/site-media/help/windows/account-en.webp)
*The Account section: managing the account, renewing, unbinding the license from this computer.*

### Connecting this computer to a license

1. Press **Sign in / activate** (with a paid license it is called **Manage account**): the StayReady website opens in your browser.
2. Sign in with the code from your email.
3. Press **Connect this device** next to the license.
4. Go back to the app: the plan updates within about a minute.

Without signing in on this computer: create a one-time activation link for the license in your account and open it here. **Open StayReady** on the link's page starts the app, and it says **License activated** or why it could not (for example, the license has no free place).

**Unbind license...** frees this computer's place in the license: the computer moves to Free, and the place can be given to another device.

**Invite a friend...** shows a ready message for a friend with your link and code (**Copy the message**); **I was invited...** takes a friend's code. When a code cannot be entered, the button is off and the reason is written under it. How the promotion works: [Invite a friend](https://stayready.space/invite-a-friend/).

The buttons **Buy BASIC**, **Buy ADVANCED**, **Renew for one month** and **Reset Free quota** open the website; after payment the plan reaches the app by itself.

When a plan ends, the VPN keeps working on FREE. On ADVANCED the chosen server is remembered and comes back after renewal.

If the app says that the license is suspended or revoked or that the device is not active, write to [support@stayready.space](mailto:support@stayready.space). If it was suspended for a violation of the rules, this is also how you appeal (see [Common questions](Help)).

## The icon in the notification area

When the window is closed with the cross, StayReady stays in the notification area next to the clock. A click on the icon opens the window; the tooltip and the first line of its menu show the state and the server.

The state is shown by the mark in the corner of the icon:

- a green check with no mark: connected;
- a blue disc with three dots: connecting, checking or reconnecting;
- a red disc with a cross: an error;
- a grey disc with a bar: disconnected;
- an amber disc with a slash: the computer has no internet access (the VPN state stays as it is).

The right-click menu:

- **Open StayReady**
- **Connect VPN** / **Disconnect VPN**
- **Run when Windows starts**: start together with Windows (on by default);
- **Close app**: closes the window; the VPN keeps working. To turn the VPN off, use **Disconnect VPN**.

If the VPN was on when the computer was shut down, it connects again after the computer starts.

While StayReady is running, also minimised to the notification area, Windows shows its notices: seven days and one day before a paid license ends, when it has ended and the computer has moved to FREE, before and after the end of the trial, and when the FREE limit for the day is used up. A click on a notice opens the main screen.

## Updates

StayReady checks for a new version by itself. When one is out, the button **Update available: …** appears in the side panel. Press it and choose **Install and restart**: the update installs by itself, the VPN is off for a few seconds and the app opens again. Nothing is installed without your confirmation.

You can also download the new installer on the [Download](Download) page and install it over the old version: your settings are kept.

## Diagnostics and support

On BASIC and ADVANCED the best way to report a problem is the **Support** section at the bottom of the side panel: describe what went wrong and press **Send report**. The app attaches its logs and diagnostics, and with the **Snapshot** button (or Ctrl+Shift+S) snapshots of its window. The answer comes to the email of your account; **My reports** shows the state of each report. If StayReady servers do not answer, the report waits on the computer and goes by itself, and **Send by email…** saves it as a ZIP file in Downloads and opens a letter for it. More in [Support](Help).

If something does not work as it should, open **Diagnostics** and press **Copy diagnostics**: the technical state is copied to the clipboard. Paste it into an email to [support@stayready.space](mailto:support@stayready.space) and describe what happens.

In **Diagnostics**, **Routing rule usage** shows for which hosts the rules were used and how many times: handy when you set up routing. The app version is in **About StayReady...** in the window menu (right-click the title bar).

Support may ask for the log files: `C:\ProgramData\StayReady\logs\service.log` and `%LOCALAPPDATA%\StayReady\logs\client.log`.

## Uninstalling

Use **Uninstall StayReady** in the Start menu or Windows Settings → Apps. The uninstaller asks whether to delete the settings, including your routing rules; by default they are kept.

A paid license stays in your account. After a new installation the app usually recognizes the computer, and the license comes back by itself; if it shows FREE, connect the computer to the license once more.

---

*This page is a copy of [https://stayready.space/help/windows/](https://stayready.space/help/windows/).*
