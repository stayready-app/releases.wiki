**English** · [Русский](%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-Android)

# StayReady for Android

Installing, connecting, choosing a server, rules for sites and apps, your license and diagnostics.

[Download for Android](Download) [All help topics](Help)

## Requirements

- **Android** — 8.0 or later
- **Device** — A 64-bit (arm64) phone or tablet; for a TV see "Android TV" below
- **Language** — Russian or English, following the system language

## Installing

1. Download the APK file on the [Download](Download) page and open it.
2. If Android asks, allow installing apps from this source (your browser or file manager).
3. Press **Install**.

If you installed StayReady from Google Play, updates come through Google Play. Both are the same app: one installs over the other.

The app needs internet access, notifications and starting after a restart. It does not ask for access to your contacts, messages, files or location.

## First start

First the screen **Before you connect** opens: what the app sends to StayReady, what StayReady servers can see and why the VPN permission is needed. Press **Agree and continue**.

[![The first screen, Before you connect.](https://stayready-app.github.io/site-media/help/android/consent-en.webp)](https://stayready-app.github.io/site-media/help/android/consent-en.webp)
*The first screen, Before you connect.*

[![After it, the main screen: press Connect.](https://stayready-app.github.io/site-media/help/android/main-ready-en.webp)](https://stayready-app.github.io/site-media/help/android/main-ready-en.webp)
*After it, the main screen: press Connect.*

On the first **Connect** Android asks for permission to show notifications (Android 13 and later) and to create a VPN connection. Allow the VPN, otherwise the app cannot connect. Notifications can be refused: the VPN works without them.

[![The VPN permission as a Samsung phone asks it: press OK.](https://stayready-app.github.io/site-media/help/android/vpn-permission-en.webp)](https://stayready-app.github.io/site-media/help/android/vpn-permission-en.webp)
*The VPN permission as a Samsung phone asks it: press OK.*

No account is needed. A new phone starts with a 7-day trial from its first connection, 1 GB a day with no time limit, and then has the FREE plan (see [Plans and limits](Help)).

## Main screen

At the top is the settings button (the gear). In the middle is the round **Connect** / **Disconnect** button; its colour shows the state:

- grey, **Ready to connect**: the VPN is off;
- blue, **Connecting…** or **Restoring connection…**: the app is connecting, an indicator spins around the button;
- green, **Connected** with the flag of the server's country: the VPN works;
- red: there is a problem: **No network**, **Connection error**, **Limit reached**, or **Connected** with an explanation in red (**No internet**, **Unstable connection**, **The channel is not passing data**).

[![The main screen on ADVANCED: the VPN is connected, the server is in Finland.](https://stayready-app.github.io/site-media/help/android/main-en.webp)](https://stayready-app.github.io/site-media/help/android/main-en.webp)
*The main screen on ADVANCED: the VPN is connected, the server is in Finland.*

Once connected, the **Access time** to the server in milliseconds is shown under the button. Below is one card: the **Server** field and the license line with the plan badge (FREE, BASIC or ADVANCED).

- On FREE the line shows how much of today's limit is used and when it renews, during the trial its dates (no minute limit then); once the limit is used up, **Reset — price**.
- On BASIC and ADVANCED it shows until when the license is valid and how many days are left, with the button **Renew**.
- A tap on the plan badge opens the License screen.

When the trial or a paid license is about to end, a message appears on the main screen. On a tablet there is also a VPN traffic card.

## Choosing a server

On ADVANCED tap the **Server** field: the list shows the flag, country and city of each server. On the right are signal bars, how well the server is answering right now: 3–4 green is good, 2 orange is fair, 1 red is weak, grey means it does not answer from this network. The first line is **Automatic selection**: the app picks a fast server that is not overloaded by itself, and you can return to it at any time.

[![The server list on ADVANCED with signal bars.](https://stayready-app.github.io/site-media/help/android/server-list-en.webp)](https://stayready-app.github.io/site-media/help/android/server-list-en.webp)
*The server list on ADVANCED with signal bars.*

If you choose another server while the VPN is on, the app reconnects to it at once. Your choice is remembered; if the chosen server is no longer in the list, the app picks another one and tells you so.

On FREE and BASIC the server is chosen automatically, and the Server field cannot be changed.

## Settings

- **Manage license** — The current license, its terms and actions (the same screen as the plan badge).
- **Connection** — The connection protocol (see below) and "Reconnect after restart": if the VPN was on, it turns on again after the phone restarts and is unlocked; on by default.
- **Routing** — Which traffic goes through the VPN and which goes directly: sites, apps and addresses in one list (see below).
- **Diagnostics** — The technical state for support, the connection log and how much mobile data the app uses.
- **Report a problem** — A report to the StayReady team with screenshots of the app and its logs (BASIC and ADVANCED).
- **Documents** — Privacy and data (the notice shown at the first start), the Privacy Policy, the Terms and open-source licenses.
- **Delete account and data** — How to delete your StayReady account or the data of this device.

[![Settings: tap a line to open it; Documents and Delete account and data are further down.](https://stayready-app.github.io/site-media/help/android/settings-en.webp)](https://stayready-app.github.io/site-media/help/android/settings-en.webp)
*Settings: tap a line to open it; Documents and Delete account and data are further down.*

On Xiaomi, Huawei, Samsung and some other phones allow StayReady to start automatically in the system settings, otherwise the VPN cannot turn on again after a restart.

## Routing

**Settings** → **Routing** is one list of rules: every connection is checked from the top, and the first rule that fits is used. Change the order by dragging a rule by ⠿ or with its menu: **Move to the top**, **Move up**, **Move down**. The last line, **Everything else**, sends all remaining traffic through the VPN.

[![The top of Routing: the Add rule button; your rules follow below it.](https://stayready-app.github.io/site-media/help/android/routing-top-en.webp)](https://stayready-app.github.io/site-media/help/android/routing-top-en.webp)
*The top of Routing: the Add rule button; your rules follow below it.*

1. Press **Add rule** and choose what it routes: **Site**, **Application** or **IP address or subnet**, or one of the ready-made rules: **Services of their own country**, **Sites of the country you are in**, **All UDP traffic**.

   [![The first step of a new rule: what it is for.](https://stayready-app.github.io/site-media/help/android/add-rule-en.webp)](https://stayready-app.github.io/site-media/help/android/add-rule-en.webp)
   *The first step of a new rule: what it is for.*
2. For a site enter its address without https://, for example example.com, and tick **Include subdomains** if needed. Then choose where to send it: **Directly** (past the VPN, from your own address), **Through VPN**, or on ADVANCED **Through a country's server**: the site sees an address of that country, and while you are in it the site goes directly, unless you tick **Through the server even when I am in this country**. Press **Add**.

   [![A rule for a site.](https://stayready-app.github.io/site-media/help/android/site-rule-en.webp)](https://stayready-app.github.io/site-media/help/android/site-rule-en.webp)
   *A rule for a site.*
3. An IP address or a subnet, for example 192.168.1.0/24 for your home network, can go directly or through the VPN.
4. Back in the list, press **Apply** on the **Unsaved changes** bar: the changes take effect, and the VPN reconnects if it is on.

- Apps are a pinned line at the top, in one of two modes: **Apps that bypass the VPN** or **Only these apps through the VPN**. Android separates apps before any rule, so this line always comes first.
- **Services of their own country**: StayReady's list of banks, public services and shops, which open directly in their own country and through a StayReady server in that country abroad. **Show** opens it with a search; tap a site to give it a rule of your own above the list.
- **Sites of the country you are in**: the national zone of the country you are in (.ru in Russia, .kz in Kazakhstan) goes directly while you are there.
- Under the list is the **DNS requests directly** switch. On BASIC and ADVANCED a site rule's menu also has **Suggest for everyone**: it sends the site for review for StayReady's shared list.

[![The end of the list: a ready-made rule, Everything else and the DNS switch.](https://stayready-app.github.io/site-media/help/android/routing-bottom-en.webp)](https://stayready-app.github.io/site-media/help/android/routing-bottom-en.webp)
*The end of the list: a ready-made rule, Everything else and the DNS switch.*

Site rules are synced with your account on BASIC and ADVANCED and kept on the phone on FREE. App and IP address rules always stay on the phone.

## Connection protocol

In **Settings** → **Connection** → **Connection protocol** you choose how the app connects. With **Automatic** StayReady picks the settings itself, and most networks need nothing else.

[![Settings → Connection.](https://stayready-app.github.io/site-media/help/android/connection-en.webp)](https://stayready-app.github.io/site-media/help/android/connection-en.webp)
*Settings → Connection.*

If the connection is unstable on your network, choose **Manual**, then the protocol and its transport: for VLESS **HTTPS (TLS)**, **SSH tunnel**, **DNS tunnel** or **RTSP tunnel**; for StayReady Data Transport **WebSocket** or **UDP**. Press **Apply**: the VPN reconnects, and open connections are interrupted. The choice is available on every plan; the DNS tunnel is much slower than the others.

## License

### Connecting the phone to a license

1. Tap the plan badge on the main screen (or open **Settings** → **Manage license**), then **License actions** → **I already have a license**.
2. The StayReady website opens: sign in with the code from your email and press **Connect this device**.
3. Go back to the app: the plan updates within about a minute.

The **License** screen shows the status and the date until which the license is valid, with a copy button in the corner of the card (useful when you write to support). Below are **License actions**, **I was invited...**, **Owner and license** and **Unbind license...**, and the green **Invite a friend...** card.

[![The License screen with an ADVANCED license; the copy button is at the top right of the card.](https://stayready-app.github.io/site-media/help/android/license-en.webp)](https://stayready-app.github.io/site-media/help/android/license-en.webp)
*The License screen with an ADVANCED license; the copy button is at the top right of the card.*

- **Unbind license...** frees the phone's place in the license: the phone moves to Free, and the place can be given to another device.
- **Invite a friend...** shows your code and a ready message for a friend: **Share the invitation...** opens the phone's share menu, **Copy the message** puts the message on the clipboard. **I was invited...** takes a friend's code; when it cannot be entered, the line is off and says why. How the promotion works: [Invite a friend](https://stayready.space/invite-a-friend/).

**License actions** has buying BASIC or ADVANCED, renewal and resetting the FREE daily limit. These actions open the website; after payment the plan reaches the app by itself. In the app from Google Play, depending on the country, payment may go through Google Play; you sign in to your StayReady account first.

When a plan ends, the phone moves to FREE. If the VPN was on, it turns off: press **Connect** to continue on FREE. The server chosen on ADVANCED is remembered.

If the app says that the license is suspended or revoked, write to [support@stayready.space](mailto:support@stayready.space). If it was suspended for a violation of the rules, this is also how you appeal (see [Common questions](Help)).

## Notifications

While the VPN is on, the notification shade has the **StayReady VPN** notification with the server and a **Disconnect** button. If the VPN turned off by itself (the limit ran out, a license ended, the plan changed) while the app is not open, an alert tells you why.

The app also warns you in advance: seven days and one day before a paid license ends and before the end of the trial, with a **Renew** button, and when the VPN did not turn on after a restart. These come in the **License and limits** channel: keep it on in the system notification settings.

The system "Always-on VPN" mode is not supported; to have the VPN turn on by itself, keep **Reconnect after restart** enabled.

## Updates

The app from Google Play is updated by Google Play. To update the app from the website, download the new APK on the [Download](Download) page and install it over the old one: settings and license are kept. The installed version is shown in **Diagnostics** → **App version**.

If the **Before you connect** screen appears again after an update, confirm it and the VPN turns on again.

## Diagnostics and support

On BASIC and ADVANCED the best way to report a problem is **Settings** → **Report a problem**: describe what went wrong and press **Send report**. The app attaches its logs and diagnostics and the snapshots of its screens you made with the snapshot button; you can add a picture too. The answer comes to the email of your account; **My reports** shows the state of each report. If StayReady servers do not answer, the report waits on the phone and goes by itself, and **Send by email…** opens a letter to support with everything attached. More in [Support](Help).

**Settings** → **Diagnostics** shows the state of the connection, the network and the routing, and the connection checks of the last 24 hours. **Copy diagnostics** and **Copy connection log** copy them to the clipboard: paste them into an email to [support@stayready.space](mailto:support@stayready.space) and describe what happens.

To delete your data: **Settings** → **Delete account and data**. Uninstalling the app erases its data on the phone; see also [Delete your account](https://stayready.space/account-deletion/).

## Android TV

StayReady also works on TVs and set-top boxes with Android. On a TV the app has a screen of its own, like the Windows window: a menu on the left and the big connect button, all driven by the remote.

### Which TVs

- TVs and set-top boxes with Android TV, Google TV or another system built on Android 8.0 or later, such as Salute TV (Салют ТВ) or YaOS.
- Not suitable: TVs with Tizen (Samsung), webOS (LG), Apple TV and other systems not based on Android.
- Tested on: Xiaomi Mi TV MiTV-MOOQ0 (Android TV 10), CHiQ AI PONT (Google TV, Android 14), ASANO with Salute TV (Android 11).

### Installing on Salute TV

Everything is done with the remote; no computer or USB drive is needed: the TV's own browser, САЛЮТБРАУЗЕР (Salute browser), downloads and installs the app. Salute TV shows its menus in Russian only, so the labels below are given as they appear on the screen, with a translation. The pictures were taken on an ASANO TV.

[![▶](https://stayready-app.github.io/site-media/help/tv/salute-video-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-video-en.mp4)
*Video, 3 minutes: the same steps on the TV, then connecting.*

1. Open the browser. On the home screen press the down arrow on the remote: the row of apps gets selected. Press the right arrow until the last button of the row, the one with four squares: the **Установленные** (Installed) list opens. Press the down arrow to get into the list, choose the blue tile with a globe, **САЛЮТБРАУЗЕР**, and press OK.

   [![The Установленные (Installed) list, САЛЮТБРАУЗЕР selected. Your list may hold other apps.](https://stayready-app.github.io/site-media/help/tv/salute-apps-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-apps-en.webp)
   *The Установленные (Installed) list, САЛЮТБРАУЗЕР selected. Your list may hold other apps.*
2. Type the address **stayready.space/tv**. The browser opens with the **Поиск или адрес сайта** (Search or site address) line selected: press OK and a keyboard appears at the bottom. It opens with Russian letters, so first go to the **EN** key and press OK. Type stayready.space: the dot is in the bottom row of letters. For the slash press **=/#**: symbols appear instead of letters; choose **/**, then press **abc** to get the letters back and type tv. Check the line and press the **OK** key to the right of the keyboard.

   [![The symbols after (=/#): the slash is in the second row.](https://stayready-app.github.io/site-media/help/tv/salute-slash-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-slash-en.webp)
   *The symbols after [=/#]: the slash is in the second row.*

   [![The address is typed; the OK key to the right of the keyboard opens it.](https://stayready-app.github.io/site-media/help/tv/salute-address-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-address-en.webp)
   *The address is typed; the OK key to the right of the keyboard opens it.*
3. Confirm. The browser asks **Скачать и установить приложение?** (Download and install the app?) and warns that an app from the internet may be unsafe: this is how it greets any app downloaded from the internet. The **Всё равно скачать и установить** (Download and install anyway) button is already selected: press OK.

   [![The browser's question before the download.](https://stayready-app.github.io/site-media/help/tv/salute-confirm-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-confirm-en.webp)
   *The browser's question before the download.*
4. Wait. The **Загружаем приложение** (Downloading the app) screen counts up to 100%: the file is about 19 MB. Then the TV installs StayReady by itself, with no more questions, and **Приложение StayReady VPN установлено** (StayReady VPN app installed) appears at the top right. Press **Запустить** (Launch). If the message has already gone, StayReady is in the **Установленные** list, at the same place as the browser.

   [![The message after the installation.](https://stayready-app.github.io/site-media/help/tv/salute-installed-en.webp)](https://stayready-app.github.io/site-media/help/tv/salute-installed-en.webp)
   *The message after the installation.*

A new version is installed the same way: type **stayready.space/tv** again; your license and settings stay.

### Installing on Google TV and Android TV

[![▶](https://stayready-app.github.io/site-media/help/tv/google-video-en.webp)](https://stayready-app.github.io/site-media/help/tv/google-video-en.mp4)
*Video, 3 minutes: installing on Google TV with the free Downloader app, then connecting.*

#### From a file

For a TV without Google Play (YaOS and others) or if you prefer, install the TV file from this site. It differs from the phones' file: the phones' APK does not install on most TVs.

1. Allow installing apps from unknown sources. In the TV's settings find **Unknown sources** or **Install unknown apps** (usually Settings → Apps → Security & restrictions) and allow it for the file manager or browser you will open the file with. On Google TV this item appears after you turn on developer mode: Settings → System → About → press **Android TV OS build** seven times.
2. Bring the file to the TV. The easiest way is a USB flash drive: on a computer download [the file for TVs](https://github.com/stayready-app/releases/releases/download/android-v0.14.8/StayReady-0.14.8-armv7.apk), copy it to the drive and plug the drive into the TV. If the TV has a browser (YaOS has Yandex Browser, for example), type **stayready.space/tv** in it: the file downloads at once.
3. Open the file in the TV's file manager and press **Install**. If the TV has no file manager, install any from its app store.

### The first start and the remote

[![StayReady on the TV: the menu on the left, the connect button in the middle, the server and the plan on the right.](https://stayready-app.github.io/site-media/help/tv/app-main-en.webp)](https://stayready-app.github.io/site-media/help/tv/app-main-en.webp)
*StayReady on the TV: the menu on the left, the connect button in the middle, the server and the plan on the right.*

- StayReady appears among the TV's apps. On the first start confirm the **Before you connect** screen with OK.
- The menu on the left: **Home**, **Routing**, **License**, **Diagnostics**, **Settings**, **Support**. The arrows move between the menu and the page, OK presses, Back returns to the main screen. The focused control has a frame.
- On the first connection the TV asks for permission to create a VPN connection: confirm it with OK.
- To change the order of routing rules, press OK on a rule and choose **Move to the top**, **Move up** or **Move down**.

### Signing in and buying on a TV

On a TV, signing in, buying, the license's web pages and the documents open as a QR code: point your phone's camera at it, continue on the phone and press **Done** on the TV. After signing in or paying the TV reads the license again and gets it at once. A letter to support opens the same way.

[![A page opens on the phone: the QR code, the address to type and Done.](https://stayready-app.github.io/site-media/help/tv/app-qr-en.webp)](https://stayready-app.github.io/site-media/help/tv/app-qr-en.webp)
*A page opens on the phone: the QR code, the address to type and Done.*

The sign-in QR code is a one-time link into your account: do not show it to anyone else.

---

*This page is a copy of [https://stayready.space/help/android/](https://stayready.space/help/android/).*
