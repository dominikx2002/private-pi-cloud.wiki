This is the most important page in this Wiki. Everything so far got your photos and files **onto** the Pi — but right now they exist in exactly **one** place: a single NVMe drive. *"Uploaded to the server" is not the same as "safe."* This page fixes that with a real **3-2-1 backup**.

> [!NOTE]
> This guide uses `admin` as the Linux username and the container names from earlier pages (`nextcloud-db`, `immich_postgres`). Substitute your own values.

<br>

# Why this is not optional

A single disk is a single point of failure. Disks die, files get deleted by accident, ransomware happens, and hardware gets dropped, stolen, or fried. On this very build, the NVMe already **"dropped off" the bus once** under load (see [[09 ‐ Troubleshooting]]) — a reminder that the one copy you have is never as safe as it feels.

**The 3-2-1 rule** is the industry standard, and it's simple:

* **3** copies of your data,
* on **2** different storage media,
* with **1** copy **off-site** (physically elsewhere).

Right now you have **1** copy. This page gets you to 3-2-1.

> [!IMPORTANT]
> **RAID is not a backup**, and neither are partitions on the same disk. RAID protects against a *drive* failing, but it happily replicates an accidental deletion or ransomware to every drive at once, and it does nothing against theft or fire. A proper 3-2-1 backup protects against *more* failure modes than RAID ever could.

***

<br>

# What you need to back up

Three things, and the middle one is the part people forget:

1. **Your data** — the actual files:
    * `~/data/immich` — your photo/video library (plaintext files),
    * `~/data/nextcloud` — your Nextcloud files.
2. **Database dumps** — Immich and Nextcloud each keep a database (PostgreSQL and MariaDB). These hold albums, faces, users, shares, and which file is what. **You cannot safely back these up by copying their live files** — a database copied while running is often corrupt and won't restore. You must export a consistent **dump** instead.
3. **Your configuration** — `~/docker` (the `docker-compose.yml` files and `.env` secrets), so you can rebuild the whole stack quickly.

> [!IMPORTANT]
> A backup of the photos **without** the Immich database still gets your pictures back (they're plaintext files) — but you'd lose all albums, faces, and organisation, and Immich would have to re-import everything. Backing up the database dumps alongside the files is what makes a *clean* restore possible. Always back up both.

***

<br>

# The tool: restic

We'll use **[restic](https://restic.net/)** — a modern backup program that is a great fit here:

* **Deduplication** — unchanged data isn't stored twice, so nightly backups stay small.
* **Encryption** — the whole repository is encrypted, so an off-site or cloud copy is safe even if the storage is compromised.
* **Snapshots** — every run is a point-in-time snapshot you can restore or browse.
* **Many backends** — the same tool writes to a local disk, an SFTP server, or cloud storage (Backblaze B2, etc.), which is exactly what 3-2-1 needs.

Install it:

```bash
sudo apt update && sudo apt install -y restic
```
> installs restic from the Raspberry Pi OS repositories.

> [!CAUTION]
> **The repository password is everything.** restic encrypts your backup with a password — lose it and the backup is **permanently unrecoverable**, even by you. Store it in a password manager and somewhere **off the Pi**. If the Pi dies together with the only copy of the password, an encrypted off-site backup is worthless.

***

<br>

# Step 1
## Prepare the local backup disk

The second copy lives on a **separate disk** — ideally an external USB SSD/HDD plugged into the Pi (a different physical device from the NVMe). Plug it in, then find it:

```bash
lsblk
```
> identify the new disk — it'll be something like `sda` with the size of your backup drive. **Be certain** which device it is before the next step.

Format it 
>[!WARNING]
>(this **erases** the disk — make sure it's the backup drive, not your NVMe):

```bash
sudo mkfs.ext4 -L backup /dev/sda1
```
> `mkfs.ext4` creates an ext4 filesystem; `-L backup` labels it. Replace `sda1` with your actual backup partition.

Mount it and make the mount permanent:

```bash
sudo mkdir -p /mnt/backup
echo 'LABEL=backup /mnt/backup ext4 defaults,nofail 0 2' | sudo tee -a /etc/fstab
sudo mount -a
```
> creates the mount point, adds a line to `/etc/fstab` so the disk mounts automatically on boot (`nofail` means the Pi still boots if the disk is missing), and `mount -a` mounts it now.

***

<br>

# Step 2
## Initialise the restic repository

Create a password file (readable only by you) and initialise the repository on the backup disk:

```bash
mkdir -p ~/.config/restic
openssl rand -hex 32 > ~/.config/restic/password
chmod 600 ~/.config/restic/password
```
> generates a strong random repository password and stores it locally. **Also copy this value into your password manager off the Pi** (see the caution above).

```bash
restic -r /mnt/backup/restic --password-file ~/.config/restic/password init
```
> `restic ... init` creates a new, empty encrypted repository at `/mnt/backup/restic`. You only do this once.

***

<br>

# Step 3
## Create the backup script

This script does the three things that matter, in order: **dump the databases**, then **back up data + config + dumps** with restic, then **prune** old snapshots. Create it:

```bash
nano ~/backup.sh
```

Paste:

```bash
#!/usr/bin/env bash
set -euo pipefail

export RESTIC_REPOSITORY=/mnt/backup/restic
export RESTIC_PASSWORD_FILE=/home/admin/.config/restic/password

DUMPDIR=/home/admin/data/_dumps
mkdir -p "$DUMPDIR"

# 1. Nextcloud database (MariaDB) — consistent dump
docker exec nextcloud-db sh -c \
  'exec mysqldump --single-transaction -uroot -p"$MYSQL_ROOT_PASSWORD" nextcloud' \
  | gzip > "$DUMPDIR/nextcloud-db.sql.gz"

# 2. Immich database (PostgreSQL) — see Immich docs for the current command
docker exec -t immich_postgres pg_dumpall --clean --if-exists --username=postgres \
  | gzip > "$DUMPDIR/immich-db.sql.gz"

# 3. Back up data + config (the dumps live under ~/data, so they're included)
restic backup /home/admin/data /home/admin/docker --tag nightly

# 4. Retention: keep 7 daily, 4 weekly, 6 monthly; prune the rest
restic forget --keep-daily 7 --keep-weekly 4 --keep-monthly 6 --prune
```

Make it executable:

```bash
chmod +x ~/backup.sh
```

> [!IMPORTANT]
> The Immich database uses special extensions, and the **exact dump command can change between Immich versions**. Always cross-check the current recommended command in the [official Immich backup documentation](https://docs.immich.app/administration/backup-and-restore/) — a dump made the wrong way may not restore.

Run it once by hand and watch it work:

```bash
~/backup.sh
```
> the first run copies everything (slow); later runs only copy what changed (fast, thanks to deduplication).

Confirm a snapshot was created:

```bash
restic -r /mnt/backup/restic --password-file ~/.config/restic/password snapshots
```
> lists your backup snapshots. You should see one, tagged `nightly`.

***

<br>

# Step 4
## Automate it (nightly)

A backup you have to remember to run isn't a backup. Schedule it with a systemd timer. Create the service:

```bash
sudo nano /etc/systemd/system/backup.service
```
```ini
[Service]
Type=oneshot
User=admin
ExecStart=/home/admin/backup.sh
```

Create the timer (runs daily at 03:30):

```bash
sudo nano /etc/systemd/system/backup.timer
```
```ini
[Timer]
OnCalendar=*-*-* 03:30:00
Persistent=true

[Install]
WantedBy=timers.target
```

Enable it:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now backup.timer
```
> `enable --now` turns the timer on and starts it. `Persistent=true` means a missed run (Pi was off) happens at the next boot. Check upcoming runs with `systemctl list-timers backup.timer`.

***

<br>

# Step 5
## Add the off-site copy (the "1" in 3-2-1)

So far you have **2** copies on **2** media (NVMe + backup disk), both in your home. The final piece is an **off-site** copy, protecting against fire, flood, and theft. Pick whichever fits you:

* **Cloud storage (easiest to automate).** restic writes directly to [Backblaze B2](https://www.backblaze.com/cloud-storage), Amazon S3, and others — cheap, and the repository is encrypted, so the provider never sees your data. You'd add a second `restic backup` to a `b2:` repository in the script.
* **A second disk at a relative's house.** Keep a spare backup disk elsewhere and swap it periodically, or back up over the internet to a Pi/NAS there via **SFTP** (`restic -r sftp:user@host:/path`). Tailscale makes reaching that remote machine easy and private.
* **Manual rotation.** Simplest of all: keep two backup disks, and every week or two swap the one at home with the one you store somewhere else.

> [!TIP]
> Whatever you choose, the off-site copy should be **encrypted** (restic does this automatically) and **automated or scheduled** — a copy you make "when you remember" quietly stops happening. Even a monthly off-site refresh is far better than none.

***

<br>

# Step 6
## Test a restore (this is not optional)

**A backup you have never restored is not a backup — it's a hope.** Test it now, while nothing is wrong.

Restore a single file to a scratch folder and check it:

```bash
restic -r /mnt/backup/restic --password-file ~/.config/restic/password \
  restore latest --target /tmp/restore-test \
  --include /home/admin/docker/nextcloud/docker-compose.yml
```
> pulls just that one file out of the latest snapshot into `/tmp/restore-test`. Open it and confirm it's intact. This proves the whole chain works: the repository, the password, and the data.

For a database, restoring means feeding the dump back in — for example, Nextcloud:

```bash
# (illustrative) restore the Nextcloud DB dump
zcat /home/admin/data/_dumps/nextcloud-db.sql.gz | \
  docker exec -i nextcloud-db sh -c 'exec mysql -uroot -p"$MYSQL_ROOT_PASSWORD" nextcloud'
```
> decompresses the dump and pipes it into MariaDB. (For a real disaster recovery you'd recreate the stack first, then restore files and DB — follow the app's official restore docs.)

> [!IMPORTANT]
> Repeat a restore test occasionally (e.g. every few months) and after any big change. Silent backup failure is common; the only way to know your backups work is to actually restore from them.

***

<br>

# Troubleshooting

* **`docker exec ... mysqldump` fails with access denied.** The `$MYSQL_ROOT_PASSWORD` variable is read *inside* the container from its environment; confirm the container name is `nextcloud-db` and that the variable is set (it comes from your `.env`). Test with `docker exec nextcloud-db env | grep MYSQL`.

* **The Immich dump restores with errors.** Immich's database needs a version-specific dump command because of its vector extensions — use the exact command from the [official Immich backup docs](https://docs.immich.app/administration/backup-and-restore/) for your version.

* **`restic` says the repository is locked.** A previous run was interrupted. Clear it with `restic unlock` (only if you're sure no backup is currently running).

* **The backup disk didn't mount after a reboot.** Check `/etc/fstab` and run `sudo mount -a`. The `nofail` option means the Pi boots even if the disk is absent — good for reliability, but check the disk is actually mounted before trusting a backup ran.

* **Backups silently stopped.** Check the timer with `systemctl list-timers backup.timer` and the last run's log with `journalctl -u backup.service`. This is exactly why the restore test in Step 6 matters.

***

<br>

# Checkpoint - Stage complete

You now have real 3-2-1 protection:

- [x] **Copy 1** — live data on the NVMe,
- [x] **Copy 2** — an encrypted restic backup on a separate local disk,
- [x] **Copy 3** — an off-site copy (cloud or a disk elsewhere),
- [x] database **dumps** included, so restores are clean,
- [x] backups running **automatically** every night,
- [x] a **tested** restore, proving it all works.

This is the point where your family cloud is genuinely safer than the iCloud it replaced — because *you* control every copy.

Next: **[[09 ‐ Troubleshooting]]** and **[[10 ‐ Maintenance & Updates]]** — keeping it healthy over time.