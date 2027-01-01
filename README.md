<img src="docs/images/0.6.6/banner.png" alt="Open Parsec 0.6.6: what’s new" width="100%">

# Open Parsec for Linux

Remote desktop for your own computers, in two parts. Both are experimental.

| | What it is | Version |
|---|---|---|
| **[Desktop app](#desktop-app)** | Connects to your computers, from Windows or Linux. On Windows it can also host. | [0.6.6](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.6.6) |
| **[Linux host](#linux-host)** | Shares an Ubuntu computer with Parsec clients. | [0.6.6](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.6.6) |

## Desktop app

<img src="docs/images/0.6.6/computers.png" alt="The Computers page with three computers" width="100%">

### Download 0.6.6

- **Windows:** [installer](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-setup.exe) or [zip, no installation](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-windows.zip). The files are not signed, so Windows may show a warning.
- **Linux x86_64:** [archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-linux-x86_64.tar.gz). Run the [`chrome-sandbox` commands](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.6.6) before the first start.
- [Checksums](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-SHA256SUMS.txt)

### What's new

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
- On Linux, the app connects to other computers. Its Host page needs the 0.6.6 Linux host.
- On Windows, leaving an application out of the sound needs Windows 10 version 2004 or later, one application at a time.
- Anyone who connects through your private relay comes in as the owner, without being asked about. The relay is not encrypted. Use it on a trusted network or through a VPN, and do not open its port to the internet.
- Signing in to a Parsec account uses their service through an unofficial app, so check their terms first.
- The app's source code is not in this repository.

## Linux host

An experimental Linux host for Parsec clients, based on [Lowlat](https://github.com/nomi-san/lowlat). Includes a native GTK control panel inspired by [OpenParsec for iPadOS](https://github.com/hugeBlack/OpenParsec).

### New in 0.6.6

Guest approval, applications left out of the sound, the guest microphone, and screen modes you can delete from the list. **Guest approval is on after an upgrade**: if your computer takes guests with nobody at the desk, turn off **Ask me before a guest joins**. See the [changelog](CHANGELOG.md).

### Two screens

Dual streaming targets DP-1 and HDMI-A-1 (HDMI-1 in GNOME). Set each stream’s FPS, bitrate and codec in the English or French GTK panel, or choose a single-screen profile. See the [0.2.0 notes and limitations](RELEASE-0.2.0.md) for AltGr, custom modes and upgrade guidance.

### What it does

- Capture the desktop through DRM/Vulkan and encode with hardware H.264 or HEVC.
- Show the local host, live status and connected clients; disconnect sessions.
- Configure host name, encoder, codec, frame rate, bitrate and display settings.
- Keep a GNOME panel indicator available when the window closes.
- Switch resolution through GNOME Mutter and remember DING desktop file positions.

The host uses Parsec services and requires a Parsec account. It only receives connections: to reach other computers, use the desktop app above or the official client. PipeWire capture, AV1 and special DING icons are not supported.

### Install

The guided installer targets **Ubuntu 24.04–26.x on x86_64**, with a graphical session and systemd. GPU drivers must already provide Vulkan and a supported hardware encoder. This is experimental: the installer accepts these Ubuntu versions, but that does not establish compatibility with every GPU or desktop combination.

1. Download the [0.6.6 host archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-linux-host-x86_64.tar.gz) and [checksums](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.6/OpenParsec-0.6.6-SHA256SUMS.txt) into the same directory.
2. Verify, extract and check the platform:

```sh
sha256sum --ignore-missing -c OpenParsec-0.6.6-SHA256SUMS.txt
tar -xzf OpenParsec-0.6.6-linux-host-x86_64.tar.gz
cd open-parsec-0.6.6
./install.sh --check
```

3. The installer authorizes the active local installer account to apply settings, change display modes and control the host service without another password prompt through Polkit. Applying settings disconnects clients. From a terminal in your desktop session, run `./install.sh` as your normal user. It asks for sudo when needed, installs dependencies, guides Parsec sign-in and enables the host service and session interface. Binaries are included; a Rust compiler is not required for this archive.

The checksum detects changes or download corruption; it is not an independent proof of publisher identity. The installer does not replace GPU drivers or enable desktop auto-login.

See [installation and troubleshooting](docs/INSTALL.md) before installation, and [security guidance](SECURITY.md) before sharing logs.

### Use and develop

Closing the interface keeps its indicator active. Quitting the interface leaves the host service running. Use the launcher or the indicator's **Show Open Parsec** action to reopen the window.

**This repository distributes the host as an archive.** The host source, bundled binaries and upstream documentation are inside it; cloning this repository alone does not create an application source checkout. After extracting, run these commands from `open-parsec-0.6.6`:

```sh
python3 apps/control/desktop_app.py
python3 -m unittest discover -s tests/openparsec
```

For a panel-only launch, add `--background`. The optional local web panel starts with `./open-parsec web --port 47990` and requires its terminal PIN. Read the archive's `README.lowlat.md` and `docs/` for architecture and source-build details.

Repository packaging checks, requiring only Python 3:

```sh
python3 scripts/verify_archive.py
python3 -m unittest discover -s tests
```

See [contributing](CONTRIBUTING.md) for safe reports and packaging changes.

See [changes and validation](CHANGELOG.md) and [Linux client decoder compatibility](docs/CLIENT-COMPATIBILITY.md).

## Licenses

Linux host and its control panel: [MIT](LICENSE), with [upstream attribution and pinned commit](UPSTREAM.md). The unchanged iPadOS OpenParsec logo has a separate [GPL-3.0 notice](docs/LOGO-NOTICE.md) and [license](docs/LICENSE.GPL-3.0). The GTK interface contains no Swift source.

This project is independent of Parsec/Unity, Lowlat and the iPadOS client maintainers. Compatibility with Parsec services is not guaranteed.
