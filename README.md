# Nexus

[![release](https://img.shields.io/github/v/release/youseonghyeon/nexus)](https://github.com/youseonghyeon/nexus/releases/latest)
![macOS](https://img.shields.io/badge/macOS-27%2B-black)
![arch](https://img.shields.io/badge/Apple%20silicon-arm64-black)

English | [한국어](README.ko.md)

Nexus is a macOS app for managing servers across home, office and VPN networks. Check status, open SSH, start tunnels, move files and diagnose the network from one window.

![Server screen — status, connect actions and remote info](docs/images/server.png)

- **Knows each server's network.** Every server is tagged Direct, Intranet, VPN or Tailscale. When that network is down, its Connect buttons are disabled; when it is up, connections use that network only.
- **Keeps the intranet separate.** Plug in an office Ethernet adapter and only Nexus's connections use it. Other apps and internet traffic stay on your default route, and system routes are not changed.
- **Nothing to install on servers.** Specs, services, ports, schedules and live load are read over SSH.

![Intranet screen — gateway, link and the servers on that network](docs/images/network.png)

## Install

Requires macOS 27 or later on Apple silicon. The interface is in Korean.

```zsh
brew tap youseonghyeon/nexus
brew trust youseonghyeon/nexus    # third-party taps must be trusted once
brew install --cask nexus
```

Without Homebrew, download `Nexus-<version>.zip` from [Releases](https://github.com/youseonghyeon/nexus/releases/latest) and move `Nexus.app` to Applications. The app is notarized.

Updates arrive in the app: a banner appears at the bottom of the sidebar, and **업데이트** (Update) installs and relaunches. To check manually, choose **Nexus ▸ 업데이트 확인…**.

## Features

**Servers**
- Grouped server list with status (up · up without SSH · down) and prod/staging tags
- SSH terminal tabs built on [libghostty](https://github.com/ghostty-org/ghostty), local shell tabs, snippets
- Remote info — Spec, Network, Services, Ports, Schedule, Live — with a history of what changed since last time (open ports, installed updates, failed services, containers, kernel)
- Run ping, TCP, HTTP and DNS checks from the server's side
- Linux, Windows and OpenWrt routers (firewall zone matrix, clients, WireGuard peers)
- Up/down notifications, Wake-on-LAN, shutdown
- Multiple accounts per server, per-server passwords and key files, encrypted notes and saved logins

**Tunnels, files and browser**
- Port and database tunnels with loopback aliases and hosts names, so `db.work:5432` works as written
- Uploads and downloads with progress, folders and Finder drag-and-drop — pause and resume, files already there are skipped, a preview shows what will be sent
- In-app browser tabs routed through a server — `127.0.0.1` is the server itself. Per-server bookmarks (drag to reorder) and page zoom
- On-device translation for web pages and log lines; text never leaves the Mac

**This Mac**
- Wi-Fi, Ethernet, VPN, Tailscale and Intranet status, with on/off switches
- Ping, traceroute, TCP, DNS, HTTP timing and ARP scan, sent through the adapter you pick
- Routing table and route map; packet capture with conversation, TCP-issue, DNS and WireGuard summaries (`.pcap` export)
- System, Disk and Bluetooth screens
- Menu bar panel for network switches, server status and tunnels while the window is closed

![System screen — CPU, memory, processes and power](docs/images/system.png)

## Getting started

1. Click **서버 추가** (Add Server) in the sidebar.
2. Enter name, IP, user and type (Linux / Windows / OpenWrt), then pick the network.

   | Network | Use when |
   | --- | --- |
   | Direct | Same subnet or a public IP, via this Mac's default route |
   | Intranet | Reachable only through a separate Ethernet adapter |
   | VPN | A system VPN (WireGuard etc.) is connected |
   | Tailscale | The server is a Tailscale peer |

3. Select the server to see its status. **SSH** opens a terminal tab.

Save a password on the server's connection card and SSH, tunnels and transfers stop asking for it. Key files can be set per server.

### Keyboard shortcuts

| Key | Action |
| --- | --- |
| ⌘K | Search servers and tunnels |
| ⌘1 – ⌘9 | Select a server by number (hold ⌘ to show numbers) |
| ⌘T / ⌘⇧T | New SSH tab / local shell tab |
| ⌘W | Close the visible tab |
| ⌘⇧[ / ⌘⇧] | Previous / next tab |
| ⌘P | Snippets |
| ⌘F | Find in terminal (⌘G next · ⌘⇧G previous) |
| ⌘+ / ⌘− / ⌘0 | Browser tab: zoom in / out / actual size (terminal tab: font size) |
| ⌘[ / ⌘] | Browser tab: back / forward |
| ⌘R | Check status now |
| ⌥⌘P | Packet capture |
| ⌘, | Settings |

## Server list

The server list is a single text file, `~/Library/Application Support/Servers/servers.conf`. Changes made in the app are written there; after editing it by hand, press ⌘⇧R to reload.

```ini
[homelab]
group=home
network=tailscale
type=linux
ip=100.101.0.1
user=alice
port=22
role=Home server
env=HOST, K3S
```

Every key is documented in the file's header comment. For a fuller example, see [`servers.conf`](servers.conf). Export and import the list with **서버 ▸ 서버 내보내기… / 가져오기…** — passwords are not included.

## Permissions and privacy

| Permission | Why |
| --- | --- |
| Location | macOS requires it to read the Wi-Fi name (SSID) |
| Bluetooth | Device battery and connection on the Bluetooth screen |
| Notifications | Server up/down, transfer finished/failed |
| Administrator | Network service on/off, hosts names, packet capture — Touch ID or password each time |

- **Passwords** are encrypted with AES-GCM in `passwords.bin`. The key lives in your login keychain, so the file alone cannot be decrypted.
- **Notes and saved logins** are encrypted with the same key in `notes.bin`.
- **No analytics.** Apart from your servers, Nexus connects only to:
  - GitHub — update checks, at launch and once a day
  - ip-api.com, falling back to ipify — public IP and location, while a network screen is open
  - On demand: speed test (Apple `networkQuality`), traceroute address lookup (ip-api.com), and targets you enter in diagnostics
- Your Mac administrator password is never stored.

To use Touch ID for administrator prompts, run once:

```zsh
sudo sh -c 'printf "auth       sufficient     pam_tid.so\n" > /etc/pam.d/sudo_local'
```

## More

- Changes by version: [CHANGELOG.md](CHANGELOG.md)
- Built with [libghostty-spm](https://github.com/Lakr233/libghostty-spm) (terminal) and [Sparkle](https://github.com/sparkle-project/Sparkle) (updates)
- Free to download and use. The source code is not public — see [LICENSE](LICENSE).
