## Guest approval, application sound and guest microphone

- **Accept or refuse each guest.** When guest access is on, a notification and the Sessions page ask before anyone who is not the owner joins. Without an answer within 30 seconds, or when the interface is not running, the guest is refused. Your own devices are never asked about. Requested by @GabysDreemurr in [#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2).
- **Leave applications out of the streamed sound.** Name Discord, for example, and guests on the same call no longer hear themselves; you still hear it at the desk. Also from [#2](https://github.com/cottarts/Open-Parsec-for-Linux/issues/2).
- **Receive a guest's microphone** as an "Open Parsec microphone" input that applications can select. Off by default. Based on the work and tests of @Tanju42 in [#3](https://github.com/cottarts/Open-Parsec-for-Linux/issues/3).
- **Delete screen modes from the list**, by resolution and refresh rate. The mode in use always stays, and the full list can be put back.
- Keep the refresh rate when the resolution changes, where the screen offers it.

The version number goes from 0.2.0 straight to 0.6.6. No Linux host release was published in between.

### Installation and limitations

Download **open-parsec-0.6.6-linux-x86_64.tar.gz** and **SHA256SUMS** together. Use the packaged archive instead of GitHub's automatic source snapshots.

For upgrades, keep local access available, rerun the installer, then open the interface and apply your settings. **Guest approval is on after the upgrade**: a machine that takes guests with nobody at the desk must turn off "Ask me before a guest joins". Existing systemd overrides can take precedence over the installed service.

Sound exclusion and the microphone need PipeWire with its PulseAudio server, which Ubuntu 24.04 and later use by default. Excluding works per application: Discord in a browser counts as the browser. While an application is excluded, guests hear nothing if the user service `open-parsec-audio.service` is stopped.

The approval path is tested against a local signaling server, and both sound features against a live PipeWire session. The rebuilt package has not been tested end to end with a remote Parsec client. The display limits of 0.2.0 still apply: Ubuntu x86_64 with GNOME, DP-1 and HDMI-A-1 (HDMI-1 in Mutter).
