This page deploys **Immich** — your private *iCloud Photos* / *Google Photos*: automatic phone backup, a fast timeline, face and object recognition, and search — all stored as plain files on your own disk. Unlike Nextcloud, Immich ships its **own official** compose file, so you download and configure theirs rather than writing one.

> [!NOTE]
> This guide uses `admin` as the Linux username and `pi-cloud` as the hostname. 
>
> `<TAILNET>` is your Tailscale network name from the [[04 ‐ Tailscale]] page (e.g. `tail53f8fd`). Substitute your own values in the commands and files below.

<br>

<div align="center">
<img src="https://ui.immich.app/_app/immutable/assets/immich-logo-inline-dark.C4PioLn8.svg" height="180"/>
</div>

# What is Immich?

[Immich](https://immich.app/) is a self-hosted photo and video backup solution — the closest open-source experience to iCloud Photos or Google Photos. It gives you automatic background upload from your phone, a scrollable timeline, albums, face/object recognition and search — while every photo stays on your hardware as an ordinary file. For anything beyond this guide, the [official Immich documentation](https://docs.immich.app/) is thorough and well maintained.

> [!IMPORTANT]
> Immich is superb but still evolving fast, and its own team labels it as under active development. Treat it as **one copy of your photos, not the only one** — keep your phone's originals until you've set up proper backups on the [[08 ‐ Backup (3‐2‐1)]] page.

## How it runs here

Immich is four cooperating containers (all defined in its official compose file):

* **`immich-server`** — the main app: web interface, API, and the upload/backup endpoint your phone talks to.
* **`immich-machine-learning`** — face and object recognition, smart search. This is the most memory-hungry part (it's why 8 GB RAM is comfortable).
* **`database`** — a PostgreSQL database (with a vector extension for search) storing metadata.
* **`redis`** — a cache/queue that coordinates background jobs.

Your actual photos are **not** in any of these — they land as plain files under `~/data/immich`, exactly the design goal from the [[01 ‐ Hardware & Design]] page.

***

<br>

# Step 1
## Download the official files

Immich publishes an official `docker-compose.yml` and an example environment file with every release. Move into the Immich folder and download the latest of each:

```bash
cd ~/docker/immich
wget -O docker-compose.yml https://github.com/immich-app/immich/releases/latest/download/docker-compose.yml
wget -O example.env https://github.com/immich-app/immich/releases/latest/download/example.env
```
> `wget` downloads a file from a URL; `-O <name>` saves it under that name. The `latest/download/...` URLs always point at Immich's newest stable release, so you get the current official compose file and the matching example environment file.

Turn the example into your real `.env`:

```bash
mv example.env .env
```
> `mv` renames `example.env` to `.env` — the file Docker Compose reads automatically. You'll edit its values next.

> [!NOTE]
> Because this compose file is **maintained by the Immich team**, this Wiki doesn't explain it line by line — their docs do that, and it changes between versions. You configure Immich through the `.env` file instead (next step). Keep the downloaded `docker-compose.yml` as-is unless the docs tell you otherwise.

***

<br>

# Step 2
## Configure the `.env` file

First generate a strong database password:

```bash
openssl rand -hex 24
```
> prints a random 48-character string. Copy it — you'll paste it into `.env` in a moment.

Open the environment file:

```bash
nano .env
```

Set these four values (leave the rest at their defaults):

```env
UPLOAD_LOCATION=/home/admin/data/immich
DB_DATA_LOCATION=/home/admin/docker/immich/postgres
DB_PASSWORD=<paste-the-random-string-here>
TZ=Europe/Warsaw
```

* **`UPLOAD_LOCATION`** — where your photos and videos are stored **as plain files**. Point it at your data folder: `~/data/immich`. This is the folder you'll back up.
* **`DB_DATA_LOCATION`** — where the PostgreSQL database stores its files. Keep it on the Pi's native disk (here, inside your config folder).
* **`DB_PASSWORD`** — replace the default with the random string you just generated.
* **`TZ`** — your time zone, so timestamps are correct. Set your own (e.g. `Europe/Warsaw`).

Save with `Ctrl+O`, `Enter`, exit with `Ctrl+X`.

> [!WARNING]
> `DB_DATA_LOCATION` must live on the **Pi's native (ext4) disk** — never on a network share or exotic filesystem. PostgreSQL needs proper file locking, and a wrong location corrupts the database. The path above (inside `~/docker/immich`) is on your NVMe, so it's fine.

***

<br>

# Step 3
## Start Immich

From `~/docker/immich`:

```bash
docker compose up -d
```
> downloads the images and starts all four containers in the background. **First start is a big download** (the server and the machine-learning model are several GB) and can take a while — be patient.

Check the containers:

```bash
docker compose ps
```
> you should see four containers: `immich_server`, `immich_machine_learning`, `immich_postgres`, and `immich_redis`. It's normal for some to show `starting` / `unhealthy` for the first few minutes while the ML container finishes downloading its model — give it time, then re-check. All should end up `healthy` / `Up`.

***

<br>

# Step 4
## Serve Immich over HTTPS (Tailscale, port 8443)

Nextcloud already occupies your tailnet's main HTTPS address (port 443), so Immich gets its **own HTTPS port, 8443**:

```bash
sudo tailscale serve --bg --https=8443 http://localhost:2283
```
> Immich's web interface runs locally on port **2283**. `tailscale serve --https=8443` publishes it over HTTPS on port **8443** of your tailnet domain, using Tailscale's certificate. `--bg` keeps it running in the background and across reboots.

Confirm **both** services are now served:

```bash
tailscale serve status
```
> you should see two entries: `https://pi-cloud.<TAILNET>.ts.net` → Nextcloud (port 8080), and `https://pi-cloud.<TAILNET>.ts.net:8443` → Immich (port 2283).

Your Immich address is now:

```
https://pi-cloud.<TAILNET>.ts.net:8443
```

***

<br>

# Step 5
## Create the admin account

On a device with Tailscale connected (and any other VPN **off**), open:

```
https://pi-cloud.<TAILNET>.ts.net:8443
```

You'll see Immich's welcome screen. The **first account you create becomes the administrator**. Choose an email (it's just your login — it doesn't have to be a real, reachable address, since Immich won't email you) and a strong password.

***

<br>

# Step 6
## Set the external domain

So that share links and the mobile app point at the right place, tell Immich its public address. In the web interface:

**Administration → Settings → Server Settings → External Domain**

Enter:

```
https://pi-cloud.<TAILNET>.ts.net:8443
```

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/immich-domain.png" width="600"/>

Save. This is also the address you (and family) will enter as the **Server Endpoint URL** in the Immich phone app — covered on the [[07 ‐ Phones & Photo Backup]] page.

***

<br>

# Step 7
## Storage template (folder layout on disk)

Immich decides how to name and arrange your photo files on disk using a **storage template**. In **Administration → Settings → Storage Template**, the default is:

```
{{y}}/{{y}}-{{MM}}-{{dd}}/{{filename}}
```

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/immich-settings.png" width="600"/>

This produces a clean, human-readable layout — for example `2024/2024-06-15/IMG_1234.jpg` — under `~/data/immich/library/<user>/`. That readability matters, because this is exactly the plaintext copy you'll browse and back up. **Leaving it at the default is recommended.**

> [!WARNING]
> You *can* change the template later, but doing so makes Immich **move and rename every already-stored file** to match the new pattern. On a small library that's instant; on tens of thousands of photos it's a lot of work for the Pi. Decide early and then leave it alone — the default is a sensible choice you won't need to revisit.

***

<br>

# Step 8
## (Optional) Create family accounts

Each family member gets their own **private** library (they don't see each other's photos). When you're ready, go to **Administration → Users → Create user**, and give each person an email (login) and a temporary password. Leave the storage quota empty for the shared-pool approach from the [[01 ‐ Hardware & Design]] page.

You can defer this until someone actually wants to back up their phone — accounts take seconds to create.

***

<br>

# Troubleshooting

* **A container stays `unhealthy` / `starting` for a long time on first run.** The `immich-machine-learning` container is downloading its model (several GB). Give it time and re-check `docker compose ps`. Watch progress with `docker compose logs -f immich-machine-learning`.

* **Can't reach `:8443`.** Check `tailscale serve status` shows the 8443 → 2283 mapping; if not, re-run the `tailscale serve` command from Step 4. Make sure Tailscale is connected and **any other VPN is disabled**.

* **Database won't start / corruption errors.** Almost always a bad `DB_DATA_LOCATION` (Step 2) — it must be on the Pi's native ext4 disk, not a network share. Fix the path in `.env` and restart.

* **Photos won't upload from an iPhone (especially `.MOV` videos).** This is usually iOS's **"Optimize iPhone Storage"** offloading the original file to iCloud, so Immich only sees a placeholder. This — and background-upload quirks on iOS — is covered on the [[07 ‐ Phones & Photo Backup]] page.

* **Port confusion.** Immich listens locally on **2283**; you reach it externally on **8443** through Tailscale. Both are correct — 2283 is the internal port, 8443 is the HTTPS port Tailscale serves it on.

***

<br>

# Checkpoint - Stage complete

You now have:

- [x] Immich running (server + machine-learning + PostgreSQL + Redis),
- [x] photos configured to store as plain files under `~/data/immich`,
- [x] HTTPS access at `https://pi-cloud.<TAILNET>.ts.net:8443`,
- [x] both Nextcloud (443) and Immich (8443) served side by side,
- [x] an admin account and the external domain set,
- [x] a sensible storage template.

Next: **[[07 ‐ Phones & Photo Backup]]** — connect your phone (and your family's), turn on auto-backup, and set up the home/away addresses.