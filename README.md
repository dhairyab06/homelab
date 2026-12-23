# My Homelab

## Overview  
This repository documents my personal homelab setup: hardware, software, network services, and media management tools. It helps me keep track of configurations, automation, and deployment.

## Hardware  
- **SFF PC** (Host)  
  - **CPU:** `AMD Ryzen 5 2600`  
  - **GPU:** `NVIDIA GTX 1650`  
  - **RAM:** `16 GB`  
  - **OS:** `AlmaLinux`

- **Personal Desktop** (AI Backend / Unsloth Studio Host)
  - **CPU:** `AMD Ryzen 7 7800X3D`  
  - **GPU:** `AMD Radeon RX 9070 XT`  
  - **RAM:** `32 GB`
  - **OS:** `Fedora KDE Plasma`

- **Router** (Gateway / Network Core)
  - **Model:** `GL.iNet GL-MT6000 (Flint 2)`
  - **OS:** `OpenWrt (GL.iNet Firmware)`

- **Storage**
  - **NVMe:** `2 x 500 GB` (System/Cache)
  - **NVMe:** `1 x 2 TB` (High-speed Storage)

## Core Infrastructure & Monitoring

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://www.vectorlogo.zone/logos/docker/docker-tile.svg"></td>
        <td><a href="https://www.docker.com/">Docker</a></td>
        <td>Industry-standard container runtime engine</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/selfhst/icons/png/dockhand.png"></td>
        <td><a href="https://dockhand.pro">Dockhand</a></td>
        <td>Container management UI (running via Docker)</td>
    </tr>
    <tr>
        <td><img width="32" src="https://tailscale.gallerycdn.vsassets.io/extensions/tailscale/vscode-tailscale/1.1.0/1759776117386/Microsoft.VisualStudio.Services.Icons.Default"></td>
        <td><a href="https://tailscale.com/">Tailscale</a></td>
        <td>Secure mesh VPN for remote access to the homelab network</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/louislam/uptime-kuma/master/public/icon.png"></td>
        <td><a href="https://uptime.kuma.pet/">Uptime Kuma</a></td>
        <td>Self-hosted monitoring tool for real-time service and website uptime</td>
    </tr>
    <tr>
        <td><img width="32" src="https://dashboard.snapcraft.io/site_media/appmedia/2024/05/glances-logo.png"></td>
        <td><a href="https://nicolargo.github.io/glances/">Glances</a></td>
        <td>Real-time system monitoring tool providing data for dashboard charts</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/speedtest-tracker.png"></td>
        <td><a href="https://github.com/alexjustesen/speedtest-tracker">Speedtest</a></td>
        <td>Network performance monitoring via Ookla CLI integration</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/png/homepage.png"></td>
        <td><a href="https://gethomepage.dev/">Homepage</a></td>
        <td>Central dashboard for service monitoring and links</td>
    </tr>
</table>

## Storage & Media

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/webp/filebrowser-quantum.webp"></td>
        <td><a href="https://filebrowser.org/">FileBrowser Quantum</a></td>
        <td>Web-based file manager for remote access to local storage</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/walkxcode/dashboard-icons/master/png/photoview.png"></td>
        <td><a href="https://photoview.github.io/">Photoview</a></td>
        <td>High-performance photo gallery with a folders-first approach</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/webp/jellyfin.webp"></td>
        <td><a href="https://jellyfin.org/">Jellyfin</a></td>
        <td>Media server for streaming content</td>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/svg/yamtrack.svg"></td>
        <td><a href="https://github.com/FuzzyGrim/Yamtrack">Yamtrack</a></td>
        <td>Self-hosted media tracker for movies, TV shows, anime, games, books, and more</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/walkxcode/dashboard-icons/master/png/qbittorrent.png"></td>
        <td><a href="https://www.qbittorrent.org/">qBittorrent</a></td>
        <td>Advanced BitTorrent client with built-in search and RSS automation</td>
    </tr>
</table>

## Personal Utilities

<table>
    <tr>
        <th>Logo</th>
        <th>Name</th>
        <th>Description</th>
    </tr>
    <tr>
        <td><img width="32" src="https://cdn.jsdelivr.net/gh/homarr-labs/dashboard-icons/webp/flatnotes.webp"></td>
        <td><a href="https://github.com/dullage/flatnotes">flatnotes</a></td>
        <td>Flat-file markdown note-taking app</td>
    </tr>
    <tr>
        <td><img width="32" src="https://raw.githubusercontent.com/YunoHost/apps/main/logos/bentopdf.png"></td>
        <td><a href="https://www.bentopdf.com/">BentoPDF</a></td>
        <td>Robust, local-first PDF manipulation suite</td>
    </tr>
</table>
