**English** · [Русский](%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-macOS)

# StayReady for macOS

How to install StayReady on a Mac, connect and set it up the way you like, step by step. It takes about five minutes.

[Download for macOS](Download) [All help topics](Help)

## What you need

- A Mac with macOS 12 Monterey or later, with an Apple chip (M1, M2, M3, M4) or an Intel processor. There is one installer for both. To see your version, open the Apple menu → **About This Mac**.
- The password of an administrator of this Mac: macOS asks for it while installing. If you are the only user, it is the password you sign in with.
- Nothing else: no account, email or card. The app speaks English and Russian, following the language you choose in it.

## Installing

### Step 1. Download the installer

On the [Download](Download) page press **Download macOS**. The file StayReady-….dmg (a disk image) appears in **Downloads**. Double-click it: a window opens with the installer, StayReady-….pkg.

### Step 2. Open the installer

Our installer does not carry Apple's signature yet. Because of that, an ordinary double-click shows a warning that macOS cannot check the developer, and the installer does not open. That is expected: open it in the way that fits your macOS.

**macOS 12, 13 and 14 (Monterey, Ventura, Sonoma):**

1. Hold down the Control key and click StayReady-….pkg (or click it with the right mouse button, or with two fingers on the trackpad).
2. Choose **Open** in the menu.
3. macOS asks whether you are sure: this time the question has an **Open** button. Press it.

**macOS 15 Sequoia and later:**

1. Double-click StayReady-….pkg. A warning appears that the file was not opened: press **Done** (not **Move to Trash**).
2. Open the Apple menu → **System Settings** → **Privacy & Security**.
3. Scroll down to **Security**. There is a line saying that StayReady-….pkg was blocked, with the **Open Anyway** button. Press it and enter your password.
4. In the question that follows press **Open**.

### Step 3. Install

1. The installer opens with a welcome screen. Press **Continue**, then **Install**.
2. macOS asks for the administrator's password: enter it and press **Install Software**.
3. In a few seconds you see that the installation was successful. Press **Close**. If the installer offers to move itself to the Trash, you may agree: it is no longer needed.

What is installed: the StayReady app in **Applications**, a background service that keeps the VPN on while the window is closed and starts together with the Mac, and the stayready command for Terminal. macOS may show a notice that background items were added: that is the StayReady service and the app's start at login, as it should be.

A Mac used from Terminal only, without the window: on the installer's **Installation Type** step press **Customize** and clear **StayReady app**. Then only the service and the stayready command are installed.

## First start

1. The StayReady window opens by itself when the installer finishes. Later you open it from **Applications**, from Launchpad, or with Spotlight: press ⌘ and Space and type StayReady.
2. First you see **Before you connect**: what the app sends to StayReady and what StayReady servers can see. Read it and press **Agree and continue**. Until then the app sends nothing and does not connect.
3. Press the big round **Connect** button. In a few seconds the line under it says **Connected**: the VPN works. If macOS asks whether StayReady may show notifications, allow it: that is how you learn that a license or a limit is about to end.

[![The StayReady window after connecting, during the trial. On a Mac it looks the same.](https://stayready-app.github.io/site-media/help/windows/main-free-en.webp)](https://stayready-app.github.io/site-media/help/windows/main-free-en.webp)
*The StayReady window after connecting, during the trial. On a Mac it looks the same.*

No account is needed. A new Mac starts with a 7-day trial from its first connection, 1 GB a day with no time limit; then the FREE plan gives 256 MB and 90 minutes a day. The window shows how much is left (see [Plans and limits](Help)).

Without the window (a Mac used from Terminal only) run `stayready consent`: it shows the same notice and asks for your consent; then `stayready connect` connects.

## Menu bar icon

While StayReady runs, its icon is at the top right of the screen, in the menu bar next to the clock. The icon shows the state of the VPN. Click it to open its menu:

- **Open StayReady**: the window;
- **Connect VPN** or **Disconnect VPN**;
- **Run at login**: StayReady starts in the menu bar when you log in (on by default);
- **About StayReady...**: the version of the app and of the service;
- **Close app**: closes the app, while the VPN keeps working.

Closing the window or the app does not turn the VPN off: the service keeps it on in the background. To turn the VPN off, choose **Disconnect VPN** in the icon's menu or press the round button in the window. No icon in the menu bar? On a MacBook with a notch the menu bar may be too full, and the icon hides behind the notch: close the apps whose icons you do not need, or open StayReady from **Applications**.

## A paid license

BASIC and ADVANCED are bought on the website. If you bought a license there, connect this Mac to it:

1. In the window open **Account** in the menu on the left and press **Sign in / activate**. The StayReady website opens in your browser.
2. Sign in with the email the license was bought for: the site sends a six-digit code to it.
3. Press **Connect this device** next to the license.
4. Go back to the app: within about a minute it shows the new plan.

Buying from the app is shorter: **Account** → **Buy BASIC** or **Buy ADVANCED** opens the website for this very Mac, and after payment the plan reaches the app by itself, with nothing to connect. With an activation link from your account, open the link on this Mac and press **Open StayReady**; if the browser asks whether to open StayReady, allow it.

[![The Account page: managing the account, renewing, unbinding the license from this computer.](https://stayready-app.github.io/site-media/help/windows/account-en.webp)](https://stayready-app.github.io/site-media/help/windows/account-en.webp)
*The Account page: managing the account, renewing, unbinding the license from this computer.*

More about the Account page, unbinding and inviting friends is in the [Windows guide](Windows-guide).

## The app window

The StayReady window on a Mac is the same as on Windows: the same sections and the same buttons. Each of them is described with pictures in the Windows guide:

- [the main screen](Windows-guide): the button, the state, the license and the traffic;
- [choosing a location](Windows-guide) on ADVANCED;
- [routing](Windows-guide): which sites and addresses go through the VPN and which go directly;
- [the connection protocol](Windows-guide), for networks where the connection is unstable.

[![The Smart routing section: one list of rules, checked from the top.](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)
*The Smart routing section: one list of rules, checked from the top.*

What is different on a Mac: there are no rules for applications yet (rules for sites and addresses work); the **Support** section does not send reports yet, write to [support@stayready.space](mailto:support@stayready.space) instead; the window is zoomed with ⌘ +, ⌘ − and ⌘ 0.

## In Terminal

If you prefer Terminal (Applications → Utilities → Terminal), the stayready command shows the state and turns the VPN on and off:

- `stayready status`: the state of the service, the VPN and the internet (`stayready status --json` gives the same for scripts);
- `stayready connect` and `stayready disconnect`: connect and disconnect;
- `stayready consent`: the privacy notice and your consent (`stayready consent --yes` agrees without asking);
- `stayready help`: all commands.

The location, the connection protocol, the routing rules and the license are changed in the window.

## Updates

The app does not tell you about new versions by itself yet. Compare the version on the [Download](Download) page with yours in **About StayReady...** in the menu bar menu. To update, download the new disk image and install it over the old version exactly as the first time, step 2 included. Your settings, license and rules are kept.

## If something goes wrong

**The installer does not open: "cannot verify the developer"**

That is expected for an installer not signed by Apple yet. Open it as in [step 2](macOS-guide): with Control-click and **Open** on macOS 12–14, or with **Open Anyway** in **Privacy & Security** on macOS 15 and later.

**The installer says the Mac is not supported**

StayReady needs macOS 12 Monterey or later. Check the version in the Apple menu → **About This Mac**; if it is older, update macOS in **System Preferences** → **Software Update**, if your Mac supports it.

**The installation finished, but there is no window**

Open StayReady from **Applications** or with Spotlight (⌘ and Space, then type StayReady). If the window still does not appear, look for the icon in the menu bar and choose **Open StayReady**.

**It says Connected, but sites do not open, or it does not connect**

See [common questions](Help): there is what each message means and what to do. If the connection is unstable only on this network, choose another transport in **Settings** → **Connection protocol**.

**How to write to support**

In the window open **Diagnostics** and press **Copy diagnostics**: the technical state is copied. Paste it into an email to [support@stayready.space](mailto:support@stayready.space), name your macOS version and describe what happens. Support may also ask for the logs: `/Library/Logs/StayReady/service.log` and `~/Library/Logs/StayReady/client.log`.

## Uninstalling

Open Terminal, paste the command below, press Return and enter your password (the characters are not shown as you type: that is normal):

`sudo "/Library/Application Support/StayReady/bin/uninstall.sh"`

The service stops, the app, the stayready command and the service's files are removed, and the network works as it did before StayReady. The service's data stays, and after a new installation the Mac is the same device; to remove the data and the logs too, add `--purge` to the end of the command.

A paid license stays in your account. After a new installation the app recognizes the Mac, and the license usually comes back by itself; if it shows FREE, connect the Mac to the license again.

---

*This page is a copy of [https://stayready.space/help/macos/](https://stayready.space/help/macos/).*
