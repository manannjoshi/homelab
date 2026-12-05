# Homelab

My home server, built from an old Dell OptiPlex 3020 that I turned into a hobby and learning project. It runs Ubuntu with CasaOS and hosts a Minecraft server panel, network-wide ad blocking, and a growing set of self-hosted apps. I can reach it from anywhere over Tailscale, and I do not forward any ports on my router.

![CasaOS dashboard](assets/dashboard.png)

## Hardware

| Part | Spec |
|---|---|
| Machine | Dell OptiPlex 3020 (repurposed desktop PC) |
| CPU | Intel Core i7-4770 (4 cores / 8 threads, up to 3.90 GHz) |
| RAM | 16 GB DDR3 (about 15 GiB usable) |
| Storage | 240 GB SSD (about 216 GiB usable, ext4) |
| Extra storage | 2 x 500 GB HDD, not connected yet |
| OS | Ubuntu 26.04.1 LTS with CasaOS |

More in [docs/hardware.md](docs/hardware.md).

## What it runs

| Service | Purpose | Status |
|---|---|---|
| [Pi-hole](services/pihole.md) | DNS-level ad and tracker blocking | Working |
| [MCSManager](services/mcsmanager.md) | Web panel for running Minecraft servers | Working |
| [Tailscale](services/tailscale.md) | Private remote access | Working |
| [playit.gg agent](services/playit.md) | Lets friends join my Minecraft server without port forwarding | Working |
| Nextcloud | File sync and storage | Testing |
| Home Assistant | Home automation | Testing |
| Jellyfin | Media server | Testing |
| Seerr | Media requests | Testing |
| Vaultwarden | Password manager | Testing |

## Screenshots

| Pi-hole | MCSManager |
|---|---|
| ![Pi-hole dashboard](assets/casaos.png) | ![MCSManager instance page](assets/mcsmanager.png) |

![MCSManager overview](assets/mcsmanagerOverview.png)

## How it connects

```mermaid
flowchart LR
    Me["My devices away from home"] -->|Tailscale| Server
    Home["Devices on my home network"] -->|LAN| Server
    Friends["Minecraft players"] -->|playit.gg tunnel| Server
    subgraph Server["OptiPlex 3020 (Ubuntu + CasaOS)"]
        PH[Pi-hole]
        MC[MCSManager]
        Other[Other apps]
    end
```

- **At home:** I use everything directly over the local network.
- **Away:** I connect through Tailscale, so only my own authenticated devices can reach the server.
- **Minecraft:** friends join through a playit.gg tunnel, so no router port is opened.

Details in [docs/networking.md](docs/networking.md) and the reasoning in [docs/security.md](docs/security.md).

## What I'm learning

- Running and maintaining a Linux home server
- How DNS works, by running Pi-hole
- Secure remote access with a mesh VPN instead of open ports
- Docker basics through real apps
- Writing documentation so I can rebuild the setup later

## Repo layout

```
docs/       hardware, networking, security, troubleshooting
services/   one page per service
compose/    exported compose file for MCSManager
assets/     screenshots
```
