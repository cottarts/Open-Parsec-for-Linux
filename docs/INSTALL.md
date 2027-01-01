# Installation and troubleshooting

Follow the [README](../README.md#install-on-ubuntu) to install the package.

To check the download first, put the [checksums](https://github.com/cottarts/Open-Parsec-for-Linux/releases/download/v0.6.7/OpenParsec-0.6.7-SHA256SUMS.txt) next to it:

```sh
sha256sum --ignore-missing -c OpenParsec-0.6.7-SHA256SUMS.txt
```

## What the package does

It installs the app under `/usr/lib/open-parsec` and the host under `/opt/open-parsec`, keeps the host configuration in `/etc/openparsec`, enables `open-parsecd.service`, and adds a session service and a sound service for the account that owns the desktop. The app starts with the session.

Keep your existing GPU drivers. Vulkan and hardware encoding must work on the host. GNOME display-mode integration relies on Mutter; custom EDID installation is outside this guide. Remote access still depends on the host being awake and network connectivity.

## Diagnose without changing configuration

```sh
systemctl status open-parsecd.service --no-pager
systemctl --user status open-parsec-session.service --no-pager
open-parsec doctor
```

For recent service messages:

```sh
journalctl -u open-parsecd.service -n 100 --no-pager
journalctl --user -u open-parsec-session.service -n 100 --no-pager
```

Inspect output locally before sharing: remove tokens, account details, hostnames, IP addresses and personal paths. Never upload `/etc/openparsec/session.env` or an unfiltered configuration directory.

If sign-in expired, sign out of the app and in again.

## Remove the application

```sh
sudo apt remove open-parsec
```

The host's account and settings stay in `/etc/openparsec`; `sudo apt purge open-parsec` removes them too. Your own settings stay in `~/.config/openparsec`. Removing the application does not revoke a session on Parsec's servers: sign out of the app first.

## Source builds

The host source is in the [0.6.6 host archive](https://github.com/cottarts/Open-Parsec-for-Linux/releases/tag/v0.6.6). Read its `README.lowlat.md`, `Cargo.toml`, `rust-toolchain.toml` and `scripts/build-openparsec.sh` before building. A source build needs Rust and native build dependencies; the bundled binary installation does not.
