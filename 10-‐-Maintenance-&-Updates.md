A home server isn't "set and forget" — it needs a little routine care to stay healthy, secure, and fast. This page is that routine: how to update everything safely, watch for problems before they bite, and a command cheatsheet for day-to-day admin.

> [!NOTE]
> This guide uses `admin` as the Linux username and `pi-cloud` as the hostname. Substitute your own values.

<br>

# A sensible routine

You don't need to babysit the Pi. A realistic rhythm:

* **Monthly** — update the OS, update the app containers, check disk space, glance at backups.
* **Occasionally** — test a restore from your backup (see [[08 ‐ Backup (3‐2‐1)]]), clean up old Docker images.
* **Before any major app upgrade** — read the release notes, and make sure last night's backup succeeded.

***

<br>

# Update the operating system

Keep Raspberry Pi OS patched for security and bug fixes:

```bash
sudo apt update && sudo apt full-upgrade -y
```
> refreshes the package list and installs all updates. Occasionally a kernel or firmware update needs a reboot to take effect:
```bash
sudo reboot
```

***

<br>

# Update the apps (Docker containers)

Each stack is updated the same way, from its own folder. **Update one stack at a time** so if something breaks you know which.

**Nextcloud:**
```bash
cd ~/docker/nextcloud
docker compose pull        # download newer images
docker compose up -d       # recreate containers with the new images
```

**Immich:**
```bash
cd ~/docker/immich
docker compose pull
docker compose up -d
```
> `pull` fetches newer versions of the images; `up -d` recreates any container whose image changed. Your data and databases are untouched (they live in volumes and bind mounts), so updates don't lose anything.

> [!IMPORTANT]
> **Back up before major upgrades, and read the release notes.** Immich moves fast and occasionally has breaking changes between versions — check the [Immich releases](https://github.com/immich-app/immich/releases). Nextcloud should be upgraded **one major version at a time** (don't jump several); see the [Nextcloud upgrade docs](https://docs.nextcloud.com/server/latest/admin_manual/maintenance/upgrade.html). A verified backup from the night before turns a bad upgrade into a 10-minute rollback instead of a disaster.

> [!TIP]
> **Avoid fully-automatic app updates** (e.g. Watchtower) for Immich and Nextcloud. Silent auto-updates are exactly how a breaking change takes down your family's cloud while you're not looking. Update manually, when you have a few minutes to check it came back up.

***

<br>

# Update Tailscale

Tailscale updates through `apt` with the rest of the system (it added its own repository during install), so `sudo apt full-upgrade` keeps it current. Check the version any time with `tailscale version`.

***

<br>

# Watch disk space

The single most common way a home server "breaks" is a full disk. Check it:

```bash
df -h
```
> look at the line for `/` (your NVMe). If it's getting high (say, over 85%), investigate what's growing:
```bash
sudo du -h --max-depth=1 ~/data | sort -h     # what's big under your data folder
docker system df                              # space used by Docker images/volumes
```

Free up space by removing unused Docker images (safe — it only deletes images no container uses):

```bash
docker image prune -a
```

> [!NOTE]
> Your **photos and files** are the legitimately large, growing part — that's expected. Plan for it: when the NVMe starts filling up, you either prune what you don't need or move to a bigger disk. This is why a shared-pool design (no wasted partitions) was chosen back on the [[01 ‐ Hardware & Design]] page.

***

<br>

# Check the health of the services

A quick glance that everything's running:

```bash
cd ~/docker/nextcloud && docker compose ps
cd ~/docker/immich && docker compose ps
```
> all containers should be `Up` (and Immich's `healthy`). For anything not, follow its logs: `docker compose logs -f <service>`.

Nextcloud has its own health page at **Administration → Overview** — worth a look after updates, as it flags new recommendations.

***

<br>

# Verify your backups

Updates and hardware failures are exactly when you find out whether backups work. Don't wait for that moment:

```bash
restic -r /mnt/backup/restic --password-file ~/.config/restic/password snapshots
```
> confirms recent snapshots exist and the schedule is running. Also check the timer:
```bash
systemctl list-timers backup.timer
journalctl -u backup.service --since "2 days ago"
```
And **actually restore a file** every few months — see [[08 ‐ Backup (3‐2‐1)]], Step 6. A backup you haven't tested is only a hope.

***

<br>

# Command cheatsheet

```bash
# --- Connect ---
ssh admin@pi-cloud                 # via Tailscale (MagicDNS)
ssh admin@pi-cloud.local           # on home Wi-Fi

# --- Update everything ---
sudo apt update && sudo apt full-upgrade -y          # OS
cd ~/docker/nextcloud && docker compose pull && docker compose up -d
cd ~/docker/immich    && docker compose pull && docker compose up -d

# --- Status & health ---
docker compose ps                  # (per stack folder)
docker compose logs -f <service>   # follow logs
tailscale status
tailscale serve status
df -h                              # disk space
vcgencmd measure_temp              # temperature

# --- Cleanup ---
docker image prune -a              # remove unused images
docker system df                   # what Docker is using

# --- Nextcloud occ ---
docker exec -u www-data nextcloud php occ status
docker exec -u www-data nextcloud php occ maintenance:mode --on   # / --off

# --- Backups ---
~/backup.sh                        # run a backup now
restic -r /mnt/backup/restic --password-file ~/.config/restic/password snapshots
systemctl list-timers backup.timer # is the schedule active?

# --- Restart / power ---
docker compose restart <service>   # restart one container
sudo reboot                        # restart the Pi
sudo poweroff                      # shut down safely
```

***

<br>

# That's the whole project

If you've followed every page, you now run a genuinely private family cloud: photos in Immich, files in Nextcloud, reachable anywhere through Tailscale, and — crucially — **backed up with 3-2-1**. It's yours, it's on your hardware, and there's no subscription and no one else's servers involved.

Keep the routine above, and it'll quietly serve your family for years.

Back to **[[Home]]**.