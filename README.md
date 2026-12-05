<div align="center">

```
    __          __                   __       __  __
   / /_  ____  / /__________  ____  / /______/ /_/ /
  / __ \/ __ \/ __/ ___/ __ \/ __ \/ __/ ___/ __/ /
 / / / / /_/ / /_(__  ) /_/ / /_/ / /_/ /__/ /_/ /
/_/ /_/\____/\__/____/ .___/\____/\__/\___/\__/_/
                    /_/
```

**A lightweight WiFi hotspot manager for Linux, written in C.**

Share your wired connection over WiFi with one command, then get your system back exactly as it was.

[![License: MIT](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)
[![Language: C](https://img.shields.io/badge/language-C-555555.svg)](src)
[![AUR](https://img.shields.io/aur/version/hotspotctl-git)](https://aur.archlinux.org/packages/hotspotctl-git)
[![Platform: Linux](https://img.shields.io/badge/platform-Linux-informational.svg)](#requirements)

</div>

---

## Overview

`hotspotctl` turns a Linux machine into a WiFi access point. It orchestrates [hostapd](https://w1.fi/hostapd/), [dnsmasq](https://thekelleys.org.uk/dnsmasq/doc.html) and [nftables](https://wiki.nftables.org/) for you, generates all configuration at runtime, and undoes every change when it stops.

It is built for people who live in the terminal: no GUI, no desktop environment, no D-Bus session required.

```
 Internet ──── enp7s0 ───[ your machine ]─── wlp8s0 ))) ))) phone, tablet, laptop
              (uplink)    NAT + DHCP + AP     (access point)
```

## Features

- **One-command setup.** `sudo hotspotctl start -a` detects your interfaces, band, and region.
- **2.4 GHz and 5 GHz.** Picks 5 GHz automatically when your card supports it, and falls back to 2.4 GHz otherwise.
- **Runs in the background.** `start` daemonizes, so your terminal stays free. `stop` shuts everything down.
- **Clean teardown.** Removes only its own nftables tables, flushes the interface address, hands the interface back to NetworkManager, and deletes its runtime files.
- **Non-invasive.** All generated configs live in `/run/hotspotctl/` (a tmpfs). No system config files are modified.
- **Works with or without NetworkManager.** It only touches NetworkManager if it is installed.
- **Connected-device view.** `--connected` lists the clients currently on your hotspot.
- **Input validation.** Password length, channel, band, and region code are checked before anything is changed on your system.

## Requirements

| Dependency | Purpose |
|---|---|
| `hostapd` | Creates the access point |
| `dnsmasq` | DHCP server for connected clients |
| `nftables` | NAT and packet forwarding |
| `iproute2` | Interface and address management |
| `iw` | Detects AP-mode, band, and regulatory domain |
| `util-linux` | Provides `rfkill` |
| `NetworkManager` | *Optional.* Released and restored automatically if present |

Your WiFi adapter and driver must support **AP mode**. You can check with:

```bash
iw list | grep -A 10 "Supported interface modes"   # look for "* AP"
```

You also need a second network path (typically Ethernet) to act as the uplink.

## Installation

### Arch Linux (AUR)

```bash
yay -S hotspotctl-git
# or
paru -S hotspotctl-git
```

### From source

```bash
# Arch
sudo pacman -S hostapd dnsmasq nftables iproute2 iw

git clone https://github.com/AjayyXD/hotspotctl
cd hotspotctl
make
sudo make install
```

`make install` places the binary in `/usr/bin`. Override with `PREFIX` or `DESTDIR` for packaging:

```bash
sudo make install PREFIX=/usr/local
make install DESTDIR="$pkgdir"       # inside a PKGBUILD
```

To remove it: `sudo make uninstall`.

## Quick start

```bash
# Start a hotspot using auto-detected settings
sudo hotspotctl start -a

# See who is connected
sudo hotspotctl --connected

# Stop it and restore your system
sudo hotspotctl stop
```

Auto mode uses the defaults below. Anything you pass after `-a` overrides them:

```bash
sudo hotspotctl start -a -s MyWifi -p a-strong-passphrase
```

> **Change the default password.** Auto mode ships with a placeholder passphrase. Always set your own with `-p` before using the hotspot anywhere other than a quick local test.

## Usage

```
sudo hotspotctl <command> [mode] [flags]
```

### Commands

| Command | Description |
|---|---|
| `start` | Start the hotspot in the background. Replaces a running instance. |
| `stop` | Stop the hotspot and restore the system. |
| `--connected` | List devices currently connected to the hotspot. |
| `--version` | Print the version. |
| `--help` | Show usage information. |

### Modes (first argument after `start`)

| Mode | Description |
|---|---|
| `-a` | **Auto.** Detects interface, uplink, band, channel, and region. Accepts overrides. |
| `-m` | **Manual.** You provide every setting. All flags below are required. |

With no mode, `start` runs in auto mode.

### Flags

| Flag | Argument | Description | Example |
|---|---|---|---|
| `-s` | `<ssid>` | Network name | `-s MyWifi` |
| `-p` | `<password>` | WPA2 passphrase, 8 to 63 characters | `-p strongpass` |
| `-i` | `<interface>` | WiFi interface that becomes the access point | `-i wlp8s0` |
| `-u` | `<interface>` | Uplink interface that provides internet | `-u enp7s0` |
| `-b` | `<g\|a>` | Band: `g` = 2.4 GHz, `a` = 5 GHz | `-b a` |
| `-c` | `<channel>` | Channel (see below) | `-c 36` |
| `-r` | `<code>` | Two-letter regulatory region | `-r IN` |
| `-d` | none | Debug mode | `-d` |

**Supported channels**

| Band | Channels |
|---|---|
| 2.4 GHz | 1, 6, 11 |
| 5 GHz | 36, 40, 44, 48 |

These are the non-overlapping, non-DFS channels, chosen so the hotspot starts reliably on most hardware. Selecting `-b a` or `-b g` sets a sensible default channel (48 and 6 respectively), which you can override with `-c`.

### Examples

```bash
# Fully automatic
sudo hotspotctl start -a

# Auto-detect, but force 2.4 GHz and a custom name
sudo hotspotctl start -a -b g -s CafeNet -p correct-horse-battery

# Fully manual
sudo hotspotctl start -m -i wlp8s0 -u enp7s0 -s MyWifi -p mypassword -b a -c 36 -r IN

# Troubleshoot a failing start
sudo hotspotctl start -a -d
```

## How it works

When you run `hotspotctl start`, it performs these steps in order:

1. **Validates** your flags and detects any missing values (auto mode).
2. **Prepares the interface:** unblocks WiFi via `rfkill`, brings the interface up, releases it from NetworkManager (if installed), and assigns `192.168.42.1/24`.
3. **Generates configs** for hostapd and dnsmasq in `/run/hotspotctl/`.
4. **Starts hostapd**, which broadcasts the access point.
5. **Starts dnsmasq**, which hands out addresses in `192.168.42.10 – 192.168.42.100`.
6. **Enables IP forwarding** and installs NAT and forwarding rules in dedicated nftables tables (`hotspotctl_nat`, `hotspotctl_filter`).
7. **Daemonizes** and records its PID so `stop` can find it.

On `stop` (or `SIGTERM`/`SIGINT`), it reverses everything it changed:

| Change made on start | Undone on stop |
|---|---|
| hostapd and dnsmasq processes | Terminated |
| nftables tables `hotspotctl_nat` and `hotspotctl_filter` | Deleted |
| IP forwarding | Disabled (only if hotspotctl enabled it) |
| Address on the WiFi interface | Flushed |
| NetworkManager management of the interface | Restored |
| `/run/hotspotctl/` | Removed |

Only objects created by hotspotctl are removed. Your existing firewall rules are never flushed.

## Files and logs

| Path | Contents |
|---|---|
| `/run/hotspotctl/hostapd.conf` | Generated hostapd configuration |
| `/run/hotspotctl/dnsmasq.conf` | Generated dnsmasq configuration |
| `/run/hotspotctl/hostapd.log` | Access point events |
| `/run/hotspotctl/dnsmasq.log` | DHCP and DNS events |
| `/run/hotspotctl/hotspotctl.pid` | PID of the running instance |
| `/run/hotspotctl/hotspotctl.state` | SSID, interface, and uplink of the running instance |

```bash
tail -f /run/hotspotctl/hostapd.log
tail -f /run/hotspotctl/dnsmasq.log
```

The directory lives on `/run`, so it is cleared on reboot and never accumulates stale state.

## Troubleshooting

**`nl80211: Could not configure driver mode`**
Another service still controls the interface. Make sure no other hostapd or `wpa_supplicant` instance is using it, and that `nmcli device status` shows the interface as `unmanaged` while hotspotctl runs.

**The hotspot starts but clients have no internet**
Check that the uplink is correct (`-u`) and that it actually has a default route: `ip route show default`.

**`5GHz not supported, using 2.4GHz instead`**
Your adapter does not advertise 5 GHz channels. Use `-b g`.

**Clients cannot find the network**
Your regulatory domain may be wrong for your country. Set it explicitly with `-r`, for example `-r US`. Check the current one with `iw reg get`.

**Auto mode picks the wrong interface**
Auto detection selects interfaces by name prefix (`w*` for WiFi, `e*` for Ethernet). On machines with several adapters, use manual mode (`-m`) or pass `-i` and `-u`.

**Still stuck?** Run with `-d` and [open an issue](https://github.com/AjayyXD/hotspotctl/issues) with your distro, adapter model, and the contents of `/run/hotspotctl/hostapd.log`.

## Project structure

```
hotspotctl/
├── src/
│   ├── main.c        Entry point, daemonization, signal handling, cleanup
│   ├── cli.c         Argument parsing and validation
│   ├── auto.c        Interface, band, and region auto-detection
│   ├── hostapd.c     hostapd config generation
│   ├── dnsmasq.c     dnsmasq config generation
│   ├── firewall.c    nftables NAT and forwarding rules
│   └── docs.c        Help text
├── include/          Headers
├── makefile
└── LICENSE
```

## Roadmap

- [x] Auto-detection of interface, band, and region
- [x] 2.4 GHz and 5 GHz support
- [x] Background operation with `start` / `stop`
- [x] Connected-device listing
- [x] Clean teardown with no leftover state
- [ ] `--status` with uptime, SSID, band, and channel
- [ ] Live connect and disconnect events
- [ ] Automatic least-congested channel selection
- [ ] Config file support
- [ ] Man page
- [ ] WireGuard routing with kill switch
- [ ] DNS-based domain blocklist

Have a feature request? Open an issue.

## Why not just use NetworkManager?

NetworkManager can create a hotspot, and for most desktop users that is the right answer. hotspotctl exists for cases where you want something smaller and more explicit:

- **Headless and minimal installs** where NetworkManager or a desktop session is not present.
- **Scriptable behavior** with no D-Bus dependency.
- **Transparent operation:** the generated hostapd and dnsmasq configs are plain files you can read.
- **Predictable cleanup** limited to what hotspotctl itself created.

## Responsible use

Sharing a connection is subject to the policy of the network you are sharing from. Make sure you are allowed to do so on your network before you start a hotspot.

## Contributing

Bug reports, hardware compatibility reports, and pull requests are welcome. When reporting a problem, please include your distribution, kernel version, adapter and driver (`lspci -k` or `lsusb`), and the output of `hotspotctl start -a -d`.

## License

Released under the [MIT License](LICENSE). Copyright (c) 2026 Ajay Pradeep.
