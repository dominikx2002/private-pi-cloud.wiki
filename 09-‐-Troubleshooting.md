This page is the **consolidated troubleshooting reference** for the whole project — every problem hit during this build, grouped by area, with the fix. Each stage page has its own troubleshooting section too; this page gathers them in one place and adds the first-response diagnostics.

> [!NOTE]
> This guide uses `admin` as the Linux username, `pi-cloud` as the hostname, and `<TAILNET>` as your Tailscale network name. Substitute your own values.

<br>

# First response — quick diagnostics

When something's wrong, these commands tell you the state of the system before you start changing things:

```bash
docker compose ps          # (run in ~/docker/nextcloud and ~/docker/immich) — are containers up?
tailscale status           # is the Pi connected to the tailnet?
tailscale serve status     # are Nextcloud (443) and Immich (8443) being served?
df -h                      # is the disk full?
vcgencmd get_throttled     # has the Pi suffered under-voltage? (0x0 = fine)
findmnt /                  # is it running from the NVMe (/dev/nvme0n1p2)?
```

> Read the output before acting. Half of all "it's broken" turns out to be a stopped container, a disconnected Tailscale, or a full disk — all visible above.

***

<br>

# Power & disk

**`Input/output error`, or commands suddenly fail with `command not found`.**
The NVMe "dropped off" the bus — almost always **under-powered**. Restart physically (unplug power, wait 30 s, replug). Then check for voltage drops:
```bash
vcgencmd get_throttled
```
`0x0` = power was fine; **anything else = under-voltage**, so switch to the **official Raspberry Pi 27 W (5 V/5 A)** supply. Never power the Pi + NVMe from a phone charger, a random adapter, or a **powered USB hub**.

**`lsblk` doesn't show `nvme0n1`.**
Add `dtparam=nvme` to `/boot/firmware/config.txt` and reboot. If it still doesn't appear, re-seat the **FPC ribbon cable** in the case (power off first). Confirm the drive is seen at hardware level with `lspci`.

**The disk is full (`df -h` shows 100%).**
See [[10 ‐ Maintenance & Updates]] for cleanup — usually old Docker images (`docker image prune`) or a runaway log. Immich thumbnails and encoded videos also grow over time.

***

<br>

# Access & networking

**`ssh` fails with "REMOTE HOST IDENTIFICATION HAS CHANGED".**
You re-flashed or rebuilt the Pi, so it has a new SSH host key. This is **not** an attack. Remove the old key and reconnect:
```bash
ssh-keygen -R pi-cloud.local
ssh admin@pi-cloud.local
```
Type `yes` to accept the new key.

**Can't reach the Pi or its web pages, even though Tailscale says "connected".**
The most common cause by far: **another VPN running at the same time** (NordVPN, Proton, etc.) on your computer or phone. A second VPN hijacks traffic and cuts the route to your tailnet. **Disable the other VPN** so only Tailscale is active.

**`pi-cloud.local` won't resolve / won't connect.**
mDNS (`.local`) can be slow to register or blocked on some networks. Find the Pi's IP in your router's device list and use it directly (`ssh admin@<IP>` or `http://<IP>:2283`). A **DHCP reservation** in the router keeps that IP stable.

**Fresh install: `ssh` connection refused.**
SSH wasn't enabled when flashing, or the Pi never joined the network. Re-check the Imager settings (Enable SSH), and for Wi-Fi confirm the exact SSID/password and 2.4 GHz band. Easiest fix: connect the Pi by **Ethernet cable** to rule out Wi-Fi entirely.

**`tailscale status` shows the Pi as "offline".**
Re-run `sudo tailscale up` on the Pi. Check the service: `sudo systemctl status tailscaled`.

***

<br>

# Docker

**`docker: permission denied` / "Cannot connect to the Docker daemon".**
You haven't logged out and back in since adding yourself to the `docker` group. Run `exit`, reconnect over SSH, and check with `groups` that `docker` is listed. (See [[03 ‐ Docker]].)

**A container keeps restarting.**
Look at its logs:
```bash
docker compose logs -f <service>     # e.g. app, db, immich-server
```
On first start, apps often restart a few times while the database initialises — wait a minute. If it persists, the logs usually name the cause (bad password, wrong DB version, permission error).

**`docker compose` says "compose is not a docker command".**
The Compose plugin didn't install. Install it: `sudo apt install -y docker-compose-plugin`.

***

<br>

# Nextcloud

**"Access through untrusted domain."**
Your Tailscale address isn't in `NEXTCLOUD_TRUSTED_DOMAINS`. Add it in `docker-compose.yml` and `docker compose up -d`, or set it directly:
```bash
docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=pi-cloud.<TAILNET>.ts.net
```

**The `nextcloud` container keeps restarting / database errors on first start.**
Usually the **MariaDB version**. Confirm `image: mariadb:11.8` (not `:lts`, which can pull an unsupported 12.x). If you already started with the wrong version, the DB volume is stuck on it — only while empty: `docker compose down`, `docker volume rm nextcloud_db_data`, `docker compose up -d`.

**Login loop or broken `http://` links via Tailscale.**
The `OVERWRITEPROTOCOL` / `OVERWRITEHOST` / `TRUSTED_PROXIES` settings are missing or wrong. Confirm they match your tailnet domain, then `docker compose up -d`.

**`502 Bad Gateway` right after starting.**
Still initialising on first run. Wait a minute; watch with `docker compose logs -f app`.

**HSTS warning in Admin → Overview.**
Safe to ignore — you only reach Nextcloud through Tailscale's encrypted tunnel, so there's no public HTTP path for HSTS to protect. (See [[05 ‐ Nextcloud]].)

***

<br>

# Immich

**A container stays `unhealthy` / `starting` for a long time on first run.**
The `immich-machine-learning` container is downloading its model (several GB). Give it time; watch with `docker compose logs -f immich-machine-learning`.

**Can't reach `:8443`.**
Check `tailscale serve status` shows the 8443 → 2283 mapping; if not, re-run the serve command from [[06 ‐ Immich]]. Ensure Tailscale is connected and any other VPN is off.

**Database won't start / corruption errors.**
Almost always a bad `DB_DATA_LOCATION` — it must be on the Pi's **native ext4 disk**, not a network share. Fix the path in `.env` and restart.

**Port confusion (2283 vs 8443).**
Both are correct: Immich listens locally on **2283**; you reach it externally on **8443** through Tailscale.

***

<br>

# Phone photo backup

**App can't reach the server.**
Tailscale not connected, or **another VPN active** — disable it. At home, try the local address (`http://pi-cloud.local:2283`) to isolate the problem.

**Uploads time out (`NSURLErrorDomain code=-1001`), usually on `.MOV` videos.**
Large file + slow connection (mobile data). Harmless — Immich retries. Finish the initial backup **at home on Wi-Fi**, phone on a charger.

**Some photos never upload.**
Check **"Optimize iPhone Storage"** (Settings → Photos). With it on, iOS keeps only a placeholder and the original lives in iCloud, so Immich can't read the real file. Also confirm the album is actually selected for backup.

**Backup stops when the screen locks.**
Expected on iOS (background limits — an Apple restriction, not an Immich bug). Keep the app in the foreground and the phone plugged in for the initial bulk upload. (See [[07 ‐ Phones & Photo Backup]].)

***

<br>

# When all else fails

**The system won't boot from the NVMe.**
Insert the **rescue microSD card** you kept from [[02 ‐ OS on NVMe]] — with `BOOT_ORDER=0xf416` the Pi falls back to it automatically. From there you can inspect or recover the NVMe.

**Data is lost or corrupted.**
This is what [[08 ‐ Backup (3‐2‐1)]] is for. Restore files from your restic repository and re-import the database dumps. If you skipped setting up backups — do it **now**, before you need it.

***

<br>

# Diagnostic command reference

```bash
# System / hardware
vcgencmd get_throttled         # under-voltage check (0x0 = OK)
vcgencmd measure_temp          # CPU temperature
findmnt /                      # which disk is root on
lsblk                          # list disks and partitions
df -h                          # disk space
free -h                        # memory usage

# Docker
docker compose ps              # container status (per stack folder)
docker compose logs -f <svc>   # follow a service's logs
docker ps                      # all running containers
docker stats                   # live resource usage

# Tailscale
tailscale status               # tailnet devices & connection
tailscale serve status         # what's served over HTTPS
tailscale ip -4                # this Pi's tailnet IP

# Nextcloud occ (inside container)
docker exec -u www-data nextcloud php occ status
docker exec -u www-data nextcloud php occ maintenance:mode --on   # / --off
```