This page deploys **Nextcloud** — your private *iCloud Drive*: files, documents, contacts, calendars, all stored on your own disk. You'll run it with Docker Compose, then serve it securely over HTTPS through Tailscale.

> [!NOTE]
> This guide uses `admin` as the Linux username and `pi-cloud` as the hostname. 
>
> `<TAILNET>` is your Tailscale network name from the [[04 ‐ Tailscale]] page (e.g. `tail53f8fd`). Substitute your own values in the commands and files below.

<br>

<div align="center">
<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/logo_nextcloud_blue.svg" width="270"/>
</div>

# What is Nextcloud?

[Nextcloud](https://nextcloud.com/) is a free, open-source platform for hosting your own files, calendars, contacts and more — think of it as a self-hosted **iCloud Drive** or Dropbox that runs entirely on your hardware. You get the convenience of cloud sync (desktop and mobile apps, sharing, versioning) while your data never leaves your home. For anything beyond this guide, the [official Nextcloud documentation](https://docs.nextcloud.com/) is excellent and worth bookmarking.

## How it runs here

Nextcloud doesn't run as a single program — it's a small team of cooperating containers:

* **`app`** — Nextcloud itself (PHP + Apache). This is the web interface and sync server.
* **`db`** — a **MariaDB** database that stores Nextcloud's metadata (users, file info, shares). Your actual files live on disk, but the bookkeeping lives here.
* **`redis`** — an in-memory cache that makes Nextcloud faster and handles file-locking correctly.

Docker Compose lets us define all three in one `docker-compose.yml` and start them together. Secrets (database passwords) go in a separate `.env` file that is **never committed to git**.

***

<br>

# Step 1
## Create the secrets file (`.env`)

Move into the Nextcloud config folder you created on the [[03 ‐ Docker]] page:

```bash
cd ~/docker/nextcloud
```

Generate a `.env` file with two strong, random database passwords: 
```bash
cat > .env <<EOF
MYSQL_ROOT_PASSWORD=$(openssl rand -hex 24)
MYSQL_PASSWORD=$(openssl rand -hex 24)
EOF
```
> `cat > .env <<EOF ... EOF` writes everything between the `EOF` markers into a new file called `.env`. `openssl rand -hex 24` generates a random 48-character hex string — a strong password you never have to type or even see.

Restrict the file's permissions so that only you can read and write it.
```bash
chmod 600 .env
```
> These two passwords are used by the database container; you don't need to memorise them.

<br>

Check it was written (you'll see two long random values):

```bash
cat .env
```

> [!CAUTION]
> **Never share `.env` anywhere public** — it contains real passwords. This is covered on the [[Home]] page's security notes.

***

<br>

# Step 2
## Set the data folder's ownership

Inside its container, Nextcloud runs as the user `www-data`, which has the numeric ID **33**. For Nextcloud to be able to write your files, the data folder on the Pi must be owned by that ID.

Use the command bellow:

```bash
sudo chown -R 33:33 ~/data/nextcloud
```
> `chown` changes ownership of a file or folder. `33:33` sets both the owning user and group to ID 33 (`www-data`). `-R` applies it recursively to everything inside. `sudo` is required because changing ownership is an administrative action. Without this, Nextcloud would fail with "permission denied" when trying to store files.

***

<br>

# Step 3
## Create the `docker-compose.yml`

This file defines all three containers. Create it in the same folder:

```bash
nano ~/docker/nextcloud/docker-compose.yml
```

Paste the following (remember to substitute your `<TAILNET>`, your username (`admin`) in the data path and hostname (`pi-cloud`)):

```yaml
services:
  db:
    image: mariadb:11.8
    container_name: nextcloud-db
    restart: unless-stopped
    command: --transaction-isolation=READ-COMMITTED --log-bin=binlog --binlog-format=ROW
    volumes:
      - db_data:/var/lib/mysql
    environment:
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
    env_file:
      - .env

  redis:
    image: redis:alpine
    container_name: nextcloud-redis
    restart: unless-stopped

  app:
    image: nextcloud:apache
    container_name: nextcloud
    restart: unless-stopped
    depends_on:
      - db
      - redis
    ports:
      - "8080:80"
    volumes:
      - nextcloud_app:/var/www/html
      - /home/admin/data/nextcloud:/var/www/html/data
    environment:
      - MYSQL_HOST=db
      - MYSQL_DATABASE=nextcloud
      - MYSQL_USER=nextcloud
      - REDIS_HOST=redis
      - NEXTCLOUD_TRUSTED_DOMAINS=pi-cloud.<TAILNET>.ts.net pi-cloud localhost
      - NEXTCLOUD_DEFAULT_PHONE_REGION=PL
      - TRUSTED_PROXIES=172.16.0.0/12
      - OVERWRITEPROTOCOL=https
      - OVERWRITEHOST=pi-cloud.<TAILNET>.ts.net
      - OVERWRITECLIURL=https://pi-cloud.<TAILNET>.ts.net
    env_file:
      - .env

volumes:
  db_data:
  nextcloud_app:
```

Save with `Ctrl+O`, `Enter`, then exit with `Ctrl+X`.

> [!IMPORTANT]
> Understanding the compose file
>
> The `docker-compose.yml` above defines all three services. **Every single line is explained with inline comments in the repo version** — see [`nextcloud/docker-compose.yml`](https://github.com/dominikx2002/private-pi-cloud/blob/main/nextcloud/docker-compose.yml).
>
> It's worth reading through those comments rather than just pasting the file: you're configuring a server that will hold your's data, and understanding *why* each setting is there (especially the database version pin and the `TRUSTED_PROXIES` / `OVERWRITE*` reverse-proxy settings) is what lets you fix things confidently when something doesn't behave. Blindly copying config you don't understand is how small problems turn into stuck ones.

***

<br>

# Step 4
## Start the stack

Go to `~/docker/nextcloud` folder:
```bash
cd ~/docker/nextcloud
```
and run:

```bash
docker compose up -d
```
> `docker compose up` reads `docker-compose.yml`, downloads the images (first time only — a few minutes), and creates and starts all three containers. `-d` runs them **detached** (in the background) so you get your terminal back.

Confirm all three are running:

```bash
docker compose ps
```
> lists the containers in this stack. You should see `nextcloud`, `nextcloud-db`, and `nextcloud-redis`, all with status `Up`. If `nextcloud` keeps restarting, give it a minute (it waits for the database on first run), then check logs with `docker compose logs -f app`.
>
>The result should look like this — all three containers with status `Up`:
> ```console
> admin@pi-cloud:~/docker/nextcloud $ docker compose ps
> NAME              IMAGE              COMMAND                  SERVICE   CREATED      STATUS          PORTS
> nextcloud         nextcloud:apache   "/entrypoint.sh apac…"   app       3 days ago   Up 12 minutes   0.0.0.0:8080->80/tcp, [::]:8080->80/tcp
> nextcloud-db      mariadb:11.8       "docker-entrypoint.s…"   db        3 days ago   Up 12 minutes   3306/tcp
> nextcloud-redis   redis:alpine       "docker-entrypoint.s…"   redis     3 days ago   Up 12 minutes   6379/tcp
> ```

***

<br>

# Step 5
## Serve Nextcloud over HTTPS (Tailscale)

Right now Nextcloud answers on plain `http://pi-cloud:8080`. Let's put it behind Tailscale's HTTPS so it loads with a real padlock at your tailnet domain:

```bash
sudo tailscale serve --bg http://localhost:8080
```
> `tailscale serve` publishes a local service to your tailnet over HTTPS, using the certificate Tailscale provisions for you (you enabled this on the [[04 ‐ Tailscale]] page). It forwards your tailnet's main HTTPS address (port 443) to Nextcloud's local port 8080. `--bg` runs it in the background so it keeps serving after you close the terminal and across reboots.

Confirm the mapping:

```bash
tailscale serve status
```
> should show `https://pi-cloud.<TAILNET>.ts.net` proxying to `http://localhost:8080`. Nextcloud is now reachable securely at that address from any device in your tailnet.

> [!TIP]
> **Test it from outside your home network.** The whole point of Tailscale is reaching your cloud when you're *away*. To confirm it works, take your phone **off your home Wi-Fi** — turn Wi-Fi off and use mobile data (5G/LTE) instead — make sure **Tailscale is connected** (and no other VPN is active), then open `https://pi-cloud.<TAILNET>.ts.net` in the browser. If Nextcloud loads with a padlock over mobile data, your remote access is working: you can now reach your files from anywhere in the world, not just at home.

***

<br>

# Step 6
## Create the admin account

On a device with Tailscale connected (and any other VPN turned **off**), open:

```
https://pi-cloud.<TAILNET>.ts.net
```
> [!IMPORTANT]
> Remember, you can only connect to Nextcloud with Tailscale enabled connection.

You'll see Nextcloud's first-run screen. Create the **administrator account** — choose a username like `admin` and a strong password. This account manages the server (users, settings, apps).

After logging in with the new administrator account, you should see the page like this:

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/nextcloud-admin.png" width="600">

> [!TIP]
> **Separate roles.** Use the `admin` account only for managing the server. For your own day-to-day files, create a **separate normal user** for yourself (next step). It's the same good habit as not browsing the web logged in as root.

***

<br>

# Step 7
## Post-install fixes (`occ`)

A fresh Nextcloud shows a few warnings under **Administration settings → Overview**. 

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/nextcloud-overview.png" width="600">

Clear them with `occ`, Nextcloud's command-line tool. Each command runs *inside* the container, as the `www-data` user:

```bash
docker exec -u www-data nextcloud php occ maintenance:repair --include-expensive
```
> `docker exec` runs a command inside a running container (`nextcloud`). `-u www-data` runs it as the correct user. `php occ maintenance:repair --include-expensive` runs Nextcloud's repair routines, including slower ("expensive") ones that fix database structure issues a fresh install often flags.

```bash
docker exec -u www-data nextcloud php occ db:add-missing-indices
```
> adds database indexes that Nextcloud recommends for performance. This clears the "missing indices" warning in the Overview.

```bash
docker exec -u www-data nextcloud php occ config:system:set maintenance_window_start --type=integer --value=3
```
> sets a daily maintenance window starting at 03:00, so heavy background jobs run at night. `--type=integer --value=3` stores the number 3 (3 AM). This clears the "maintenance window" warning.

After these, refresh the Overview page — most or all warnings should be gone.

> [!NOTE]
> One warning may remain: **HSTS** ("the Strict-Transport-Security HTTP header is not set"). It's safe to ignore here, because you only ever reach Nextcloud through Tailscale's encrypted tunnel — there's no public HTTP path for HSTS to protect. It's a hardening recommendation for publicly-exposed servers, which this isn't.

***

<br>

# Step 8
## Create your daily user

In **Administration settings → Users**, create a normal account for yourself (e.g. `yourName`) with a quota of **Unlimited** (matching the shared-pool design from the [[01 ‐ Hardware & Design]] page). Log out of `admin` and use this account for everyday files. 

> [!CAUTION]
> If for you used for Admin account your personal e-mail you `can't` use it again for the new account. 

Family accounts can be added the same way later, whenever they actually need file storage.

***

<br>

# Troubleshooting

* **"Access through untrusted domain."** Your Tailscale address isn't in `NEXTCLOUD_TRUSTED_DOMAINS`. Add it in `docker-compose.yml` and restart with 
  ```bash 
  docker compose up -d
  ```
  You can also add it directly: 
  ```bash
  docker exec -u www-data nextcloud php occ config:system:set trusted_domains 1 --value=pi-cloud.<TAILNET>.ts.net`
  ```

* **The `nextcloud` container keeps restarting / database errors on first start.** Usually the MariaDB version (see the warning in Step 3). Confirm `image: mariadb:11.8`. If you first started with `mariadb:lts`, the volume is stuck on the wrong version: 
  ```bash
  docker compose down
  ```
  then: 
  ```bash
  docker volume rm nextcloud_db_data
  ```
  > (only while empty — this deletes the database),
  
  then 
  ```bash
  docker compose up -d
  ```

* **Login loop or broken `http://` links when accessing via Tailscale.** The `OVERWRITEPROTOCOL` / `OVERWRITEHOST` / `TRUSTED_PROXIES` settings are missing or wrong in `docker-compose.yml`. Confirm they match your tailnet domain, then    
  ```bash
  docker compose up -d
  ```

* **Can't reach the page at all.** Make sure Tailscale is connected and **any other VPN is disabled** (see the [04 ‐ Tailscale/Troubleshooting](04-‐-tailscale#troubleshooting)). Check 
  ```bash
  tailscale serve status
  ``` 
  shows the mapping; if not, re-run the 
  ```bash
  tailscale serve
  ```
  command from [Step 5](05-‐-nextcloud#step-5).

* **`502 Bad Gateway` right after starting.** Nextcloud is still initialising on first run. Wait a minute and refresh; check progress with 
  ```bash
  docker compose logs -f app
  ```

***

<br>

# Checkpoint - Stage complete

You now have:

- [x] Nextcloud running (app + MariaDB + Redis) via Docker Compose,
- [x] data stored as real files under `~/data/nextcloud`,
- [x] HTTPS access at `https://pi-cloud.<TAILNET>.ts.net` (with a padlock),
- [x] an `admin` account for managing the server,
- [x] a separate daily user for your own files,
- [x] post-install warnings cleared.

Next: **[[06 ‐ Immich]]** — deploy the photo cloud (your iCloud Photos replacement) over HTTPS on its own port.