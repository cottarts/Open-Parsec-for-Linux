# 0.6.7 — 2027-01-01

- One Ubuntu package installs the app and the Linux host together, with their dependencies.
- Signing in to the app signs the Linux host in too; signing out stops sharing.
- Windows: same features as 0.6.6.

## Validation and limits

Installing is tested on clean Ubuntu 24.04 and 26.04 systems in containers; upgrading, removing and moving from the 0.6.6 host on one of the two, without a real account or screen. A complete remote session with a host installed by this package has not been verified.

# 0.6.6 — 2027-01-01

Linux host and desktop app. Thanks to @Tanju42 for the guest microphone and to @GabysDreemurr for the idea of guest requests and calls without an echo.

- Ask before a guest joins. Without an answer within 30 seconds, or when no interface is running, the guest is refused ([#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2)).
- Leave applications such as Discord out of the sound guests hear ([#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2)).
- Receive a guest's microphone on a Linux host, off by default ([#3](https://github.com/cottarts/Open-Parsec-for-Linux/issues/3)).
- Delete screen modes from the list on a Linux host, and keep the refresh rate when the resolution changes.
- The desktop app's Host page works with the Linux host.

## Validation and limits

Guest approval is tested with a simulated guest and a local signaling server. Linux sound features are tested against a live PipeWire session. The guest microphone and leaving Discord out on Windows have not been verified in a full remote session. The display limits of 0.2.0 still apply.

# 0.2.0 — 2026-12-17

## Dual displays and AltGr support

- Stream a second display with separate frame rate, bitrate and codec settings. HEVC on the second stream requires client support.
- Switch between profiles and monitor sessions in the English or French GTK interface.
- Apply settings and manage the service through Polkit from the active local installer account. Applying settings interrupts existing sessions.
- Fix AltGr input from Windows clients. Thanks to @Tanju42 for the diagnosis, patch and tests in [#1](https://github.com/cottarts/Open-Parsec-for-Linux/issues/1).

### Installation and limitations

Download **open-parsec-0.2.0-linux-x86_64.tar.gz** and **SHA256SUMS** together. Use the packaged archive instead of GitHub's automatic source snapshots. See the [installation guide](https://github.com/cottarts/Open-Parsec-for-Linux/blob/v0.2.0/README.md#install).

This experimental build targets Ubuntu x86_64 with GNOME. The two display controls assume DP-1 and HDMI-A-1 (HDMI-1 in Mutter). Use the single-screen profile on other layouts. Custom modes require driver support and reset on reboot. Intentional left Ctrl + right Alt can be interpreted as AltGr. The package combines the dual-display changes with the previous release's owner-only defaults. A complete remote session with this rebuilt package has not been independently verified.

For upgrades, keep local access available. Back up your settings, rerun the installer, then open Displays and apply your settings. Existing systemd overrides can take precedence over the installed service. The [previous release](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.1.1) remains available.

# 0.1.1 — 2026-10-13

This corrective release fixes empty/green video surfaces on older Intel GPUs and keeps the selected encoder when changing the host name.

- Query VAAPI surface-memory capabilities before importing converted frames. Use the legacy PRIME descriptor on drivers such as i965 that do not support PRIME_2; reject unsupported layouts rather than silently encoding an empty surface.
- Correct the DRM memory-type constants from libva's DRM headers.
- Add VAAPI to the encoder selector and configuration validation, preserve explicit encoder arguments, and default new configurations to automatic selection.
- Add regression tests for renaming a VAAPI host and automatic encoder selection.
- Allow the hardware capture test to select its conversion backend through LOWLAT_CONVERT. Log the first video header after encoder initialization for diagnosis.

## Validation and limits

Validated on Ubuntu 24.04 with Intel HD Graphics 4400 / i965: 30 encoder unit tests, 8 control-panel tests, and independent decoding of 400 real capture frames through each of Vulkan and OpenGL. A real Parsec client on Ubuntu 26.04 connected and the user confirmed working video after the fixes. Service restart was verified; a full machine reboot and a fresh-machine installation have not been validated for this release.

The Linux client needed FFmpeg 7 compatibility libraries. Its installed Parsec build required avcodec_close, which FFmpeg 8 removes. This is a client runtime issue; see CLIENT-COMPATIBILITY.md. The host archive does not install compatibility libraries on client computers.

The archive contains the Ubuntu 24.04 x86_64 host binaries and matching source, with existing license notices. EDID overrides, virtual-screen setup, credentials and user settings are excluded.
