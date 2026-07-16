<div align="center">
<img src="https://ui.immich.app/_app/immutable/assets/immich-logo-inline-dark.C4PioLn8.svg" height="70" align="absmiddle"/>&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/logo_nextcloud_blue.svg" height="70" align="absmiddle"/>&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-grey.svg" height="70" align="absmiddle"/>&nbsp;&nbsp;&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original-wordmark.svg" height="70" align="absmiddle"/>
</div>

# Private Pi Cloud

Build your own private family cloud on a **Raspberry Pi 5** — a full replacement for iCloud that lives **in your home, on your hardware, with your data**. Photos back up automatically to **Immich**, files sync through **Nextcloud**, and you reach it all securely from anywhere with **Tailscale** — no subscription, no port-forwarding, and nothing sitting on someone else's servers.

This Wiki is the complete, step-by-step guide: every command is explained, every design choice has a reason, and the whole thing is protected by a proper **3-2-1 backup**.

***

<br>

# What you're building

| Service | Role | Address |
|---|---|---|
| <img src="https://cdn.simpleicons.org/immich/4250af" width="18" align="absmiddle"/> **Immich** | Photos & videos — *your iCloud Photos* | `https://pi-cloud.<TAILNET>.ts.net:8443` |
| <img src="https://cdn.simpleicons.org/nextcloud/0082C9" width="18" align="absmiddle"/> **Nexcloud** | Files & documents — *your iCloud Drive* | `https://pi-cloud.<TAILNET>.ts.net` |
| <img src="https://cdn.simpleicons.org/tailscale/808080" width="18" align="absmiddle"/> **Tailscale** | Secure remote access (private, encrypted) | — |
| <img src="https://cdn.simpleicons.org/docker" width="18" align="absmiddle"/> **Docker** | Runs every service in isolated containers | — |

Everything runs on one Raspberry Pi 5, storing your photos and files as **plain, recoverable files** on a fast NVMe SSD — the reasoning behind every choice is on the [[01 ‐ Hardware & Design]] page.

***

<br>

# Required devices & tools

Gather these before you start — it saves interrupting the build to order a missing part.

**Hardware you'll need:**

* **Raspberry Pi 5** (8 GB RAM recommended, 4 GB works)
* **NVMe SSD** — M.2 2280 (1 TB is a sensible starting point)
* **NVMe HAT or case** — e.g. GeeekPi Argon NEO 5 M.2, or a bare PCIe-to-M.2 HAT
* **Official Raspberry Pi 27 W USB-C power supply** — *not optional* (see [[01 ‐ Hardware & Design]])
* **microSD card** (A2, ~64 GB) — for the initial install, then kept as a rescue card
* **A second external USB disk** (SSD/HDD) — for backups, needed on the [[08 ‐ Backup (3‐2‐1)]] page
* **Ethernet cable** (recommended for a 24/7 server; Wi-Fi also works)

**Tools you'll need:**

* **A computer** (Mac / Windows / Linux) to flash the card and connect over SSH
* **A microSD card reader** — to write the OS image onto the card from your computer
* **[Raspberry Pi Imager](https://www.raspberrypi.com/software/)** — the free tool that writes the OS
* **An SSH client** — built into macOS/Linux, and normally present on Windows (see [[02 ‐ OS on NVMe]])
* **A free [Tailscale](https://tailscale.com/) account** and an internet connection
* *(Optional)* a monitor + keyboard, if you'd rather configure the Pi directly instead of over SSH

***

<br>

# The build — step by step

Follow the pages in order. Each is self-contained, with every command explained.

1. **[[01 ‐ Hardware & Design]]** — the hardware, and the reasoning behind every choice. *Read this first.*
2. **[[02 ‐ OS on NVMe]]** — install the OS and boot from the fast NVMe SSD.
3. **[[03 ‐ Docker]]** — install the container engine and lay out the folder structure.
4. **[[04 ‐ Tailscale]]** — secure remote access, without exposing anything to the internet.
5. **[[05 ‐ Nextcloud]]** — deploy your file cloud over HTTPS.
6. **[[06 ‐ Immich]]** — deploy your photo cloud over HTTPS.
7. **[[07 ‐ Phones & Photo Backup]]** — connect phones and turn on automatic backup.
8. **[[08 ‐ Backup (3‐2‐1)]]** — the step that actually makes your data *safe*. **Don't skip it.**

**Reference:**

* **[[09 ‐ Troubleshooting]]** — every problem and its fix, in one place.
* **[[10 ‐ Maintenance & Updates]]** — keeping it healthy over time, plus a command cheatsheet.

***

<br>

# Trademarks & disclaimer

This is a personal, non-commercial project and is **not affiliated with or endorsed by** any of the projects it uses. Raspberry Pi is a trademark of Raspberry Pi Ltd. Immich, Nextcloud, Tailscale, and Docker are trademarks of their respective owners. All product names and logos are used only to identify the software this guide is built on.

This guide is provided as-is, with no warranty. You are responsible for your own data — which is exactly why the [[08 ‐ Backup (3‐2‐1)]] page matters.

***

<div align="center">
<sub>Released under the MIT License · Your data, your hardware, your home. @Dominik Serafin</sub>
</div>