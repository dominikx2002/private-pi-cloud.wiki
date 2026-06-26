This page explains **what hardware this project runs on, why each piece was chosen, and design decisions** behind the whole setup. Read this before building - understanding the "why" here will save you from mistakes later (and explains choices that look arbitrary but aren't.

## The goal

Replace iCloud with private cloud that lives **in your home, on your hardware, with your data** - no monthly subscriptions, no photos sitting on someone else's servers. The whole family's photos go innto **Immich** (a Google Photos / iCloud Photos clone), files into **Nextcloud**, and secure access from anywhere is handled by **Tailscale**.

The trade is deliberate: you accept a little less convenience (a separate app, occasional manual sync) in exchange for **full control, privacy, and ownership** of your data.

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

# Design decisions
These are the choices that shape the whole project. They were made deliberately - here's the reasoning, so you can change them knowingly if your priorities differ.

### <img src="https://cdn.simpleicons.org/immich" width="30" align="absmiddle"/> Immich for photos,&nbsp;&nbsp;&nbsp;&nbsp;<img src="https://cdn.simpleicons.org/nextcloud/0082C9" width="38" align="absmiddle"/> Nextcloud for files

These solve **different problems** and complement each other rather than competing:


hardware list with reasoning, design decisions (Immich vs Nextcloud, plaintext files, shared pool), service address scheme