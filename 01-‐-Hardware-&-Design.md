This page explains **what hardware this project runs on, why each piece was chosen, and design decisions** behind the whole setup. Read this before building - understanding the "why" here will save you from mistakes later (and explains choices that look arbitrary but aren't.

## The goal

Replace iCloud with private cloud that lives **in your home, on your hardware, with your data** - no monthly subscriptions, no photos sitting on someone else's servers. The whole family's photos go innto **Immich** (a Google Photos / iCloud Photos clone), files into **Nextcloud**, and secure access from anywhere is handled by **Tailscale**.

The trade is deliberate: you accept a little less convenience (a separate app, occasional manual sync) in exchange for **full control, privacy, and ownership** of your data.

<br>

# Hardware

| Component | Model used here | Role |
|---|---|---|
| Computer | Raspberry Pi 5, **8 GB RAM** ⁽¹⁾ | The server itself |
| Case / NVMe HAT | GeeekPi Argon NEO 5 M.2 *(optional)* ⁽²⁾ | Enclosure + PCIe board for the SSD |
| Disk | MSI Spatium M461 1 TB, M.2 2280, PCIe Gen4 NVMe ⁽³⁾ | Main storage (OS + all data) |
| Boot / rescue media | microSD card (A2) | Initial install, then kept as a rescue card |
| Power supply | **Official Raspberry Pi 27 W (5 V / 5 A USB-C)** ⁽⁴⁾ | Power — **not optional** |

***

**⁽¹⁾ RAM — 8 GB recommended, 4 GB also works.** The 4 GB model runs this setup too, but it's tight, because you're running two full stacks at once (Immich + Nextcloud and their databases). On 4 GB, expect to lighten the load — for example disabling or limiting Immich's machine-learning (face/object recognition), which is the most memory-hungry part. If you can choose, 8 GB gives real breathing room and is worth the small extra cost.

***

**⁽²⁾ Case — optional; you only really need a way to attach the NVMe.** The Argon NEO 5 is just an enclosure with a built-in NVMe board — convenient, but not required. The essential part is some PCIe-to-M.2 HAT that connects the SSD to the Pi 5's PCIe port. You can buy a bare HAT (no fancy case) and mount the drive on it — e.g. the official Raspberry Pi M.2 HAT+ or a third-party single-slot HAT. 

> This is also where you can go bigger: there are multi-drive HATs (dual- or quad-M.2 boards) that let you attach several SSDs and build a RAID array (RAID 1 mirroring, RAID 5, etc.) for fault tolerance — if one drive dies, the array keeps running.

> [!WARNING]
> **But remember: RAID is not a backup.** RAID (including RAID 5) protects against a *disk failing*, and gives continuity — but it does **not** protect against accidental deletion (it deletes from all drives at once), ransomware, human error, or fire. You still need the **[3-2-1 backup](08-Backup-3-2-1)** with an off-site copy regardless of RAID. RAID is a "stay-online-when-a-disk-dies" feature, not a substitute for backups. For a single-user family cloud, a single fast NVMe + a proper 3-2-1 backup is simpler and protects you against *more* failure modes than RAID alone.

> [!TIP]
> If you went with the **GeeekPi Argon NEO 5 M.2**, there are plenty of YouTube assembly guides out there — here's one of them: [Argon NEO 5 M.2 assembly (YouTube)](https://youtu.be/LFCktE5CfDg?si=cyQ9k0jtY_bHnBcd).

***

**⁽³⁾ Disk — any reputable M.2 2280 NVMe SSD works.** The MSI Spatium M461 is just what was used here; any quality M.2 2280 NVMe (M-key) compatible with your HAT will do. Capacity: 1 TB is a sensible starting point (a 1 TB drive gives ~931 GiB usable, and the OS, databases, thumbnails and headroom eat into that). Gen4 is fine but the Pi limits it — the Pi 5's PCIe is a single lane at Gen 2 by default (Gen 3 can be forced), so a Gen4 drive won't reach its rated speed here; that's normal. DRAM-less drives (like this one) work fine; the kernel may log a harmless `min host memory` note.

***

**⁽⁴⁾ Power supply — genuinely not optional.** Use the official Raspberry Pi 27 W (5 V / 5 A USB-C) supply. 
> [!IMPORTANT]
A Pi 5 with an NVMe under load draws current spikes; an underpowered supply causes the drive to "drop off" the bus mid-operation, producing `Input/output error` and risking data loss. Do not power it from a phone charger, a random USB-C adapter, or a powered USB hub.

***

## Why these choices
**Raspberry Pi 5 with 8 GB RAM**. This setup runs **two full appliaction stacks at once:**
Immich (server + machine-learning + PostgreSQL + Redis) and Nextcloud (PHP / Apache + MariaDB + Redis). On 4 GB this is cramped, especially when Immich's face-recognition kicks in. On 8 FB it all fits comfortably.

**NVMe SSD insted of running everything from the SD card**. This matters more than it first appears, for two reasons:
* **Speed - especially random I/O**. Sequintial transfer (big file copies) on a microSD tops out around 50-90 MB/s; an NVMe on the Pi 5 does ~450 MB/s (PCIe Gen 2 default) or ~800-900 MB/s if you force Gen 3. But real win is **random I/O (IOPS)** - lots of tiny scattered reads/writes - where NVMe beats SD by _orders of magnitude_. And random I/O is exactly this workload: databases (Immich's PostgreSQL, Nextcloud's MariaDB) constantly writing small records, thumbnail generation, indexing, syncing thousands of small files. The database is what decides how responsive the apps feel.
* **Endurance** - SD cards wear out and corrupt under constant write load. A server running databases and logs 24/7 is a write machine. SD-card death under that load is a matter of _when, not if_. This is the main reason people move the OS off the SD card entirely.

> [!NOTE]
After cloning the OS to the NVMe, the microSD is kept aside as emergency boot media. If the NMVe ever fails or the configuration breaks, you insert the SD card and have something to boot from.

<br>

# Design decisions
These are the choices that shape the whole project. They were made deliberately - here's the reasoning, so you can change them knowingly if your priorities differ.

### <img src="https://cdn.simpleicons.org/immich" width="30" align="absmiddle"/> Immich for photos,&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/nextcloud/0082C9" width="38" align="absmiddle"/> Nextcloud for files

These solve **different problems** and complement each other rather than competing:
* **Immich** is a specialised photo app - the closest self-hosted experience to iCloud Photos / Google Photos. Auto-backup from the phone,fast timeline, face & object recognition, search. It is purpose-built for media, so it's faster and smarter with photos than enything general-purpose.
* **Nextcloud is a general cloud suite - files, documents, and optionally contacts/calendar. Think of it as your "iCloud Drive". Its photo module exist but is weaker then Immich.

So: **Immich = your iCloud Photos, Nextcloud = your iCloud Drive**

Running both on one Pi gives each tool its strongest job.

> There were also considered **Ente**. **Why not Ente?** Ente is strong, privacy-focused photo app (end-to-end encrypted, great iOS background backup, easy sharing). It was rejected here for one decisive reason: its **mandatory encryption** conflicts with the goal of having **plaintext, recoverable files** on your own disk. With Ente, the files on disk are unreadable ciphertext - you'd need its CLI to export a decrypted copy. With Immich, the photos already sit as normal files in a folder. For a "keep my data recoverable on my own hardware" goal, Immich is the better fit.

***

### Plaintext files as the foundation
Immich stores photos as **ordinary files** on disk (under `~/data/immich/library/<user>/YYYY/YYYY-MM-DD/`), not ecrypted blobs. This means:
* Maximum recoverability - even if Immich itself broke, the photos are just files sitting there.
* Trivial backups - you can copy the folder to another disk.
* The "copy of the photos" you might keep elsewhere (e.g. in Nextcloud) becomes a simple folder copy, not a complex decrypt-and-export step.

Security at rest is then handled by **other layers** (Tailscale so nothing is publicly exposed, optionaly full-disk LUKS encryption so a stolen disk is useless) - without giving up plaintext recoverability.

***

## <img src="https://cdn.simpleicons.org/tailscale" width="30" align="absmiddle"/> Tailscale for access - never public exposure

Remote access is a real problem: how does a phone outside the home reach your Pi safely? Two options exist:
1. **Tailscale (chosen):** a private, encrypted mesh network between your devices. Nothing is exposed to the public internet. Simple, secure, low-maintenance.
2. **Public exposure (rejected):** port-forwarding on the router + a domain + certificates + hardening. This turns your Pi into a target for every scanner on the internet - unacceptable for a server holding personal photos and data.

Tailscale wins decisively for a private family cloud. Note taht **at home, on the same Wi-Fi, Immich reaches the server directly - tailscale is only needed when _away_ from home.

***

## Everything in <img src="https://cdn.simpleicons.org/docker" width="38" align="absmiddle"/> Docker

All services tun as **Docker containers**. Benefits:
* **Isolation** - each app carries its own dependencies; no version conflicts (Immich's PostgreSQL and Nextcloud's MariaDB live side by side without seeing each other).
* **Safe updates** - update ore remove a container without disturbing the rest; data lives on disk (volumes/bind mounts), so it survives container rebuilds.
* **Reproducibility** - the whole setup is "a compose file + data folders." Moving to new hardwre is copying those.

***

### Shared storage pool - no quotas
The 1 TB is treated as a single shared pool ("whoever fills it first, fills it"), rather then craving fixed per-user partitions. Reasoning:
* Fixed partitions waste space - if one app grows and another stays small, you can't lend the free space without re-partitioning.
* Soft **per-userr quotas** (built into both Immich and Nextcloud) can be added later in one click if needed, and they're upper limits, not reservations, so nothing is wasted.

***

### Address scheme
> [!NOTE]
**Placeholders used**: `<USER>` is your Linux username, `TAILNET` is your Tailscale network name (e.g. `tail57f9fd`). Substitute your own values.

After setup, the services live at these addresses (all reached through Tailscale, except local home Wi-Fi):
| Service | Address |
|---|---|
| Nextcloud | `https://pi-cloud.<TAILNET>.ts.net` |
| Immich | `https://pi-cloud.<TAILNET>.ts.net:8443` |
| SSH (via Tailscale) | `ssh <USER>@pi-cloud` |
| SSH (home Wi-Fi) | `ssh <USER>@pi-cloud.local` |

> Why does Immich use port **8443**? Tailscale's HTTPS feature (`tailscale serve`) gives one service the "main" HTTPS address on port 443 (Nextcloud here). A second service needs its own HTTPS endpoint, so Immich is served on port 8443. This is covered in detail on The [[06 ‐ Immich]] page.

***

### Prerequisites

> [!IMPORTANT]
> This guide assumes you are comfortable with:
>
> * A **Terminal / SSH** - everything is done over ssh on a headless (no-desktop) system.
> * Basic command-line editing (nano) and reading command output.
>
> You do **not** need prior Docker experience - the Docker concepts are introduces as we go. Familiarity with how containers, images, and volumes work will help, but the steps are written to be followed without it.

***

## What you'll build (overview)
The stages, in order:
1. [[02 ‐ OS on NVMe]] - clean system booting from the SSD; SD card retired to rescue duty.
2. [[03 ‐ Docker]] - the engine, plus a tidy folder layout (config separate from data).
3. [[04 ‐ Tailscale]] - secure remote access.
4. [[05 ‐ Nextcloud]] - files, over HTTPS.
5. [[06 ‐ Immich]] - photos, over HTTPS.
6. [[07 ‐ Phones & photo backup]] - connect devices, auto-backup.
7. [[08 ‐ Backup (3‐2‐1)]] - the step that actually makes your data _safe_.
Each stage has its own Wiki page (see the sidebar).