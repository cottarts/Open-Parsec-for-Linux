<img src="docs/images/0.6.7/banner.png" alt="Open Parsec 0.6.7: on Linux, the app and the host now come in a single file" width="100%">

# Open Parsec for Linux

Remote desktop for your own computers. One app, for Windows and Ubuntu, that connects to your computers and shares the one it runs on. Experimental.

## The app

<img src="docs/images/0.6.6/computers.png" alt="The Computers page with three computers" width="100%">

### Download 0.6.7

- **Windows:** [installer](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-setup.exe) or [zip, no installation](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-windows.zip). The files are not signed, so Windows may show a warning.
- **Ubuntu 24.04 to 26.04, x86_64:** [package](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-linux-amd64.deb), the app and the host together. See [how to install it](#install-on-ubuntu).
- [Checksums](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-SHA256SUMS.txt)

### What's new

**One install on Linux.** The app and the host come in one package. Sign in once in the app, and the computer is shared with your account.

From 0.6.6:

**Accept or refuse each guest.** Open Parsec asks before anyone else joins. Without an answer within 30 seconds, the guest is refused.

**No more echo on a call.** Enter `Discord` in **Applications guests do not hear**: guests stop hearing it, you still do.

**A guest's microphone on a Linux host.** Applications can pick **Open Parsec microphone** as their input. Off by default.

**The session button works with the mouse locked.** Click it or drag it anywhere on the picture, without unlocking the mouse first.

<img src="docs/images/0.6.6/session-button.png" alt="The session button with its menu open and the mouse lock on" width="100%">

**A locked mouse that feels natural.** The pointer moves at its normal speed and reaches the very edge of the screen, so a hidden dock appears.

**Host or client resolution, during the session.** Pick the host's own size or the size of the monitor in front of you.

<img src="docs/images/0.6.6/session-resolution.png" alt="The Resolution menu with Host resolution, Client resolution and the list of sizes" width="100%">

<sub>Screenshots of the 0.6.6 interface with demo computers and a drawn desktop.</sub>

### Good to know

- Hosting on Windows needs an NVIDIA graphics card.
- The Linux package is for Ubuntu. On other distributions, the [0.6.6 archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.6.6) of the app still connects to other computers.
- On Windows, leaving an application out of the sound needs Windows 10 version 2004 or later, one application at a time.
- Anyone who connects through your private relay comes in as the owner, without being asked about. The relay is not encrypted. Use it on a trusted network or through a VPN, and do not open its port to the internet.
- Signing in to a Parsec account uses their service through an unofficial app, so check their terms first.
- The app's source code is not in this repository.

## Linux host

An experimental Linux host for Parsec clients, based on [Lowlat](https://github.com/nomi-san/lowlat). Includes a native GTK control panel inspired by [OpenParsec for iPadOS](https://github.com/hugeBlack/OpenParsec).

**Guest approval is on by default**, also after an upgrade: if your computer takes guests with nobody at the desk, turn off **Ask me before a guest joins**. See the [changelog](CHANGELOG.md).

### Two screens

Dual streaming targets DP-1 and HDMI-A-1 (HDMI-1 in GNOME). Set each stream’s FPS, bitrate and codec in the English or French GTK panel, or choose a single-screen profile. See the [0.2.0 notes and limitations](RELEASE-0.2.0.md) for AltGr, custom modes and upgrade guidance.

### What it does

- Capture the desktop through DRM/Vulkan and encode with hardware H.264 or HEVC.
- Show the local host, live status and connected clients; disconnect sessions.
- Configure host name, encoder, codec, frame rate, bitrate and display settings.
- Keep a GNOME panel indicator available when the window closes.
- Switch resolution through GNOME Mutter and remember DING desktop file positions.

The host uses Parsec services and requires a Parsec account. PipeWire capture, AV1 and special DING icons are not supported.

### Install on Ubuntu

The package targets **Ubuntu 24.04 to 26.04 on x86_64**, with a graphical session. GPU drivers must already provide Vulkan and a supported hardware encoder. This is experimental: it does not establish compatibility with every GPU or desktop combination.

1. Download the [package](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-linux-amd64.deb).
2. Open it and choose **Install**, or run this in the download folder:

```sh
sudo apt install ./OpenParsec-0.6.7-linux-amd64.deb
```

3. Open **Open Parsec** from the menu and sign in. This computer is then shared with your account, and only with you until you turn guest access on.

The host starts with the computer, and the app with your session. Signing out of the app stops sharing. The package lets the account that owns the desktop apply settings, change display modes and control the host service without another password prompt, through Polkit. It does not replace GPU drivers or enable desktop auto-login.

Coming from the 0.6.6 host archive, install the package over it: your account and settings are kept. A host you customized through a systemd override is left as it is.

See [installation and troubleshooting](docs/INSTALL.md), and [security guidance](SECURITY.md) before sharing logs.

### Source

The host program is the same as in 0.6.6. Its source, tests and upstream documentation are in the [0.6.6 host archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-linux-host-x86_64.tar.gz); the scripts changed in 0.6.7 are readable in the package, under `/usr/lib/open-parsec/host`.

See [contributing](CONTRIBUTING.md) for safe reports and packaging changes.

See [changes and validation](CHANGELOG.md) and [Linux client decoder compatibility](docs/CLIENT-COMPATIBILITY.md).

## Thanks

- [Tanju42](https://github.com/Tanju42), for the AltGr diagnosis, patch and tests ([#1](https://github.com/cottarts/Open-Parsec-for-Linux/issues/1)) and the [guest microphone](https://github.com/Tanju42/open-parsec-mic-passthrough) ([#3](https://github.com/cottarts/Open-Parsec-for-Linux/issues/3)).
- [GabysDreemurr](https://github.com/GabysDreemurr), for the idea of guest requests and calls without an echo ([#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2)).
- [Lowlat](https://github.com/nomi-san/lowlat), which the host is based on, and [OpenParsec for iPadOS](https://github.com/hugeBlack/OpenParsec), which inspired the interface.

## Licenses

Linux host and its control panel: [MIT](LICENSE), with [upstream attribution and pinned commit](UPSTREAM.md). The unchanged iPadOS OpenParsec logo has a separate [GPL-3.0 notice](docs/LOGO-NOTICE.md) and [license](docs/LICENSE.GPL-3.0). The GTK interface contains no Swift source.

This project is independent of Parsec/Unity, Lowlat and the iPadOS client maintainers. Compatibility with Parsec services is not guaranteed.
