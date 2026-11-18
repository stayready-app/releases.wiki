**English** · [Русский](%D0%98%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D1%8F-%D0%B4%D0%BB%D1%8F-Linux)

# StayReady for Linux

How to install StayReady on a Linux computer, connect and set it up the way you like, step by step. It takes about five minutes, and one command does the installing.

[Download for Linux](Download) [All help topics](Help)

## What you need

- Ubuntu 22.04 or later, Linux Mint 21 or later, or Fedora. The computer must be 64-bit with an ordinary Intel or AMD processor (x86_64): StayReady is not built for ARM computers such as the Raspberry Pi yet.
- Your password: the installation asks for it, as for installing any program. If you are the only user of the computer, it is the password you sign in with.
- Nothing else: no account, email or card. The app speaks English and Russian; the language is switched at the bottom of its menu.

## Installing

### Step 1. Open a terminal

A terminal is a window where commands are typed. In Ubuntu, Linux Mint and Kubuntu press Ctrl+Alt+T. In Fedora and elsewhere press the Super key (most keyboards have the Windows logo on it), type Terminal and open it.

### Step 2. Paste the command

Select the whole line below with the mouse and copy it (Ctrl+C):

`wget -qO- https://stayready.space/install.sh | sudo sh`

Paste it into the terminal with Ctrl+Shift+V: in a terminal the usual Ctrl+V does not paste. Or click the terminal with the right mouse button and choose **Paste**. Press Enter.

### Step 3. Enter your password

The terminal asks [sudo] password for … (the name is yours). Type your password and press Enter. The characters are not shown as you type, not even as dots: that is normal, the password is being typed.

### Step 4. Wait for the line "is installed"

The command finds the newest version, downloads the package for your system (.deb where programs are installed with apt, .rpm where with dnf or zypper), checks it against the checksum this site publishes and installs it with the system's package manager, together with what StayReady needs. You see the lines Looking for the latest StayReady for Linux..., Downloading..., Installing StayReady..., then many lines of the package manager. It ends with:

`StayReady 0.1.4 is installed; its service runs in the background and starts with the system.`

The number is the version and may be newer. That is all: the terminal can be closed. The service keeps the VPN on while the window is closed and starts together with the computer.

Right after the system is installed, it updates itself in the background for a while, and the package manager is busy. Then the installation waits for it (up to 10 minutes), and the terminal may say that apt is waiting for a lock: just wait.

**Installing from a package instead of the command**

Download the .deb or .rpm package on the [Download](Download) page. In a terminal go to the folder with the file (usually `cd ~/Downloads`) and install it: `sudo apt install ./stayready_…_amd64.deb` on Ubuntu and Mint, `sudo dnf install ./stayready-…x86_64.rpm` on Fedora. The result is the same as with the command.

**A server or a computer without a desktop**

Add `-s -- --no-window` to the end of the command: `wget -qO- https://stayready.space/install.sh | sudo sh -s -- --no-window`. The window and its libraries are then not installed, and StayReady is used with the stayready command (see [In a terminal](Linux-guide)).

## First start

1. Press the Super key and type StayReady: the app's icon appears. Click it. (In Ubuntu the same is the **Show Apps** button at the bottom of the dock; in Linux Mint, the menu at the bottom left.)

   [![Ubuntu: StayReady found by its name.](https://stayready-app.github.io/site-media/help/linux/apps-en.webp)](https://stayready-app.github.io/site-media/help/linux/apps-en.webp)
   *Ubuntu: StayReady found by its name.*
2. First you see **Before you connect**: what the app sends to StayReady and what StayReady servers can see. Read it and press **Agree and continue**. Until then the app sends nothing and does not connect.
3. Press the big round button. In a few seconds the line under it says **Connected**: the VPN works.

[![The StayReady window on Ubuntu: connected, an ADVANCED license.](https://stayready-app.github.io/site-media/help/linux/window-en.webp)](https://stayready-app.github.io/site-media/help/linux/window-en.webp)
*The StayReady window on Ubuntu: connected, an ADVANCED license.*

No account is needed. A new computer starts with a 7-day trial from its first connection, 1 GB a day with no time limit; then the FREE plan gives 256 MB and 90 minutes a day. The window shows how much is left (see [Plans and limits](Help)).

Without a desktop run `stayready consent`: it shows the same notice and asks for your consent; then `stayready connect` connects.

## Tray icon

While StayReady runs, its icon is in the tray: in Ubuntu at the top right of the screen, next to the network and sound icons; in Linux Mint and KDE Plasma at the bottom right, next to the clock. The icon shows the state of the VPN. Click it to open its menu:

[![The icon's menu in Ubuntu while the VPN is connected.](https://stayready-app.github.io/site-media/help/linux/tray-menu-en.webp)](https://stayready-app.github.io/site-media/help/linux/tray-menu-en.webp)
*The icon's menu in Ubuntu while the VPN is connected.*

- the first line says whether the VPN is connected;
- **Open StayReady**: the window;
- **Connect VPN** or **Disconnect VPN**;
- **Run at login**: StayReady appears in the tray when you sign in (on by default);
- **About StayReady...**: the version of the app and of the service;
- **Close app**: closes the app, while the VPN keeps working.

Closing the window or the app does not turn the VPN off: the service keeps it on in the background. To turn the VPN off, choose **Disconnect VPN** in the icon's menu or press the round button in the window.

GNOME outside Ubuntu (in Fedora, for example) shows tray icons only with the **AppIndicator and KStatusNotifierItem Support** extension. Without it there is no icon: closing the window then closes the app while the VPN keeps working, StayReady opens again with Super and its name, and **About StayReady...** is in the menu of its icon in the dock.

## A paid license

BASIC and ADVANCED are bought on the website. If you bought a license there, connect this computer to it:

1. In the window open **Account** in the menu on the left and press **Sign in / activate**. The StayReady website opens in your browser.
2. Sign in with the email the license was bought for: the site sends a six-digit code to it.
3. Press **Connect this device** next to the license.
4. Go back to the app: within about a minute it shows the new plan.

Buying from the app is shorter: **Account** → **Buy BASIC** or **Buy ADVANCED** opens the website for this very computer, and after payment the plan reaches the app by itself, with nothing to connect. With an activation link from your account, open the link on this computer and press **Open StayReady**; if the browser asks whether to open StayReady, allow it.

[![The Account page: managing the account, renewing, unbinding the license from this computer. On Linux it looks the same.](https://stayready-app.github.io/site-media/help/windows/account-en.webp)](https://stayready-app.github.io/site-media/help/windows/account-en.webp)
*The Account page: managing the account, renewing, unbinding the license from this computer. On Linux it looks the same.*

On a computer without a desktop StayReady works on FREE: a paid license cannot be connected from the terminal yet. More about the Account page, unbinding and inviting friends is in the [Windows guide](Windows-guide).

## The app window

The StayReady window on Linux is the same as on Windows: the same sections and the same buttons. Each of them is described with pictures in the Windows guide:

- [the main screen](Windows-guide): the button, the state, the license and the traffic;
- [choosing a location](Windows-guide) on ADVANCED;
- [routing](Windows-guide): which sites and addresses go through the VPN and which go directly;
- [the connection protocol](Windows-guide), for networks where the connection is unstable.

[![The Smart routing section: one list of rules, checked from the top.](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)](https://stayready-app.github.io/site-media/help/windows/routing-en.webp)
*The Smart routing section: one list of rules, checked from the top.*

What is different on Linux: there are no rules for applications yet (rules for sites and addresses work); the **Support** section does not send reports yet, write to [support@stayready.space](mailto:support@stayready.space) instead; the window is zoomed with Ctrl+Plus, Ctrl+Minus or Ctrl and the mouse wheel, and Ctrl+0 returns the usual size.

## In a terminal

The stayready command shows the state and turns the VPN on and off, with or without a desktop:

- `stayready status`: the state of the service, the VPN and the internet (`stayready status --json` gives the same for scripts);
- `stayready connect` and `stayready disconnect`: connect and disconnect;
- `stayready consent`: the privacy notice and your consent (`stayready consent --yes` agrees without asking, for scripts);
- `stayready help`: all commands; more in `man stayready`.

The location, the connection protocol, the routing rules and the license are changed in the window.

## Updates

To update StayReady, run the installation command from [step 2](Linux-guide) again. If a newer version is out, it installs it; if not, it says StayReady … is already installed. Your settings, license and rules are kept.

The app does not tell you about new versions by itself, and the system's updates do not update it. The newest version is on the [Download](Download) page; yours is in **About StayReady...** and in the first line of `stayready status`.

## If something goes wrong

**Ctrl+V does not paste the command into the terminal**

In a terminal it is Ctrl+Shift+V, or the right mouse button and **Paste**.

**wget: command not found**

The same with curl: `curl -fsSL https://stayready.space/install.sh | sudo sh`.

**"built for x86_64 only so far" or "none of apt, dnf and zypper"**

The first means an ARM computer; the second, a system other than Ubuntu, Linux Mint or Fedora and their relatives. StayReady cannot be installed there yet; nothing was changed on the computer.

**No icon in the tray**

Open StayReady with Super and its name: the window shows everything. In GNOME outside Ubuntu, add the extension named in [Tray icon](Linux-guide).

**It says Connected, but sites do not open, or it does not connect**

See [common questions](Help): there is what each message means and what to do. If the connection is unstable only on this network, choose another transport in **Settings** → **Connection protocol**.

**How to write to support**

In the window open **Diagnostics** and press **Copy diagnostics**, or run `stayready status` in a terminal. Paste the result into an email to [support@stayready.space](mailto:support@stayready.space), name your distribution and describe what happens. Support may also ask for the logs: `/var/log/stayready/service.log` and `~/.local/state/StayReady/logs/client.log`.

## Uninstalling

Open a terminal, paste the command for your system, press Enter and enter your password. Ubuntu and Linux Mint:

`sudo apt remove stayready`

Fedora:

`sudo dnf remove stayready`

The service stops and the network works as it did before StayReady. The service's data and logs stay in /var/lib/stayready and /var/log/stayready, and after a new installation the computer is the same device; on Ubuntu and Mint `sudo apt purge stayready` deletes them too.

A paid license stays in your account. After a new installation the app recognizes the computer and brings the license back by itself. If it still shows FREE, connect the computer to the license again.

---

*This page is a copy of [https://stayready.space/help/linux/](https://stayready.space/help/linux/).*
