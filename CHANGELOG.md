# 0.6.6 — 2026-12-31

## Guest approval, application sound and guest microphone

- **Accept or refuse each guest.** When guest access is on, a notification and the Sessions page ask before anyone who is not the owner joins. Without an answer within 30 seconds, or when the interface is not running, the guest is refused. Your own devices are never asked about. Requested by @GabysDreemurr in [#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2).
- **Leave applications out of the streamed sound.** Name Discord, for example, and guests on the same call no longer hear themselves; you still hear it at the desk. Also from [#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2).
- **Receive a guest's microphone** as an "Open Parsec microphone" input that applications can select. Off by default. Based on the work and tests of @Tanju42 in [#3](https://github.com/cottarts/Open-Parsec-for-Linux/issues/3).
- **Delete screen modes from the list**, by resolution and refresh rate. The mode in use always stays, and the full list can be put back.
- Keep the refresh rate when the resolution changes, where the screen offers it.

### Installation and limitations

Download **open-parsec-0.6.6-linux-x86_64.tar.gz** and **SHA256SUMS** together. Use the packaged archive instead of GitHub's automatic source snapshots.

For upgrades, keep local access available, rerun the installer, then open the interface and apply your settings. **Guest approval is on after the upgrade**: a machine that takes guests with nobody at the desk must turn off "Ask me before a guest joins". Existing systemd overrides can take precedence over the installed service.

Sound exclusion and the microphone need PipeWire with its PulseAudio server, which Ubuntu 24.04 and later use by default. Excluding works per application: Discord in a browser counts as the browser. While an application is excluded, guests hear nothing if the user service `open-parsec-audio.service` is stopped.

The approval path is tested against a local signaling server, and both sound features against a live PipeWire session. The rebuilt package has not been tested end to end with a remote Parsec client. The display limits of 0.2.0 still apply: Ubuntu x86_64 with GNOME, DP-1 and HDMI-A-1 (HDMI-1 in Mutter).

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
