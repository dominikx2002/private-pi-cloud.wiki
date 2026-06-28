This page installs **Docker** — the engine that runs every **_service_** in this project — and sets up a clean folder structure that keeps your configuration separate from your data. It's a short stage, but the folder layout you create here is used by every page that follows, so it's worth understanding.

> [!NOTE]
> This guide uses `admin` as the Linux username — the one set back on the [02 ‐ OS on NVMe/Step 1/Customization/User account](02-‐-os-on-nvme#step-1) section. If you chose a different username, substitute it in the commands below.

<br>

<div align="center">
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-original-wordmark.svg" height="200"/>
</div>
          
# What is Docker <img src="https://cdn.jsdelivr.net/gh/devicons/devicon@latest/icons/docker/docker-plain.svg" width="55" align="absmiddle"/>, and why use it?

Docker runs applications inside **containers** — self-contained boxes that bundle an app together with everything it needs to run (libraries, dependencies, a mini-filesystem). Instead of installing Immich, Nextcloud, PostgreSQL, MariaDB and Redis directly onto the Pi (where their versions would clash and uninstalling cleanly would be painful), each runs in its own isolated container.

> For this project it gives you three big adventages:
> * **Isolation** — Immich's PostgreSQL and Nextcloud's MariaDB run side by side without ever seeing or conflicting with each other. Each app carries its own dependencies.
> * **Safe updates** — you can update or remove one container without touching the rest. Your *data* lives on the disk (not inside the container), so it survives rebuilds and updates untouched.
> * **Reproducibility** — the entire setup becomes "a few compose files + data folders." Moving to new hardware, or rebuilding after a disaster, is just copying those.

> [!TIP] 
> A few terms you'll see throughout the Wiki:
> * **`Image`** — a read-only template for a container (e.g. the official nextcloud image). You download it once; containers are created from it.
> * **`Container`** — a running instance of an image (the actual app, live).
> * **`Volume` / `bind mount`** — how a container's data is stored on the Pi's disk so it persists even if the container is deleted.
> * **`Docker Compose`** — a tool that defines a whole multi-container app in one `docker-compose.yml` file, so you start everything with a single command.

***

<br>

# Step 1
## Install Docker

Install Docker using the official convenience script — the method Docker itself recommends for Raspberry Pi OS (Debian):

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
```
>`curl` downloads a file from a URL. The flags: `-f` fails quietly on server errors, `-s` is silent (no progress bar), `-S` still shows errors if something goes wrong, and `-L` follows redirects. `-o get-docker.sh` saves the downloaded script to a file named `get-docker.sh` in your current folder. So this line just **downloads** Docker's official install script — it doesn't run it yet, which lets you inspect it first if you want.

```bash
sudo sh get-docker.sh
```
> runs the downloaded script with `sh` (the shell interpreter). `sudo` is required because installing system software needs administrator rights. The script detects your OS (Raspberry Pi OS / Debian, `arm64`), adds Docker's official package repository, and installs the Docker engine plus the Compose plugin. This takes a few minutes.

> [!TIP]
> Once installed, you can delete the script — it's no longer needed: 
> ```bash
> rm get-docker.sh
> ```

***

<br>

# Step 2 
## Run Docker without `sudo`

By default Docker requires `sudo` for every command. Add your user to the `docker` group so you can run Docker commands directly:

```bash
sudo usermod -aG docker $USER
```
>`usermod` modifies a user account. `-aG docker` **a**dds (`-a`) your account to the **G**roup `docker` (without `-a` it would *replace* all your groups — `-a` is important). `$USER` is a variable that automatically expands to your current username, so you don't have to type it. Members of the `docker` group can run Docker without `sudo`.

> [!IMPORTANT]
> Group membership only takes effect after a **fresh login**. Log out and back in:
> ```bash
> exit #or `sudo reboot`
> ```
> Then reconnect over SSH 
> ```
> ssh admin@pi-cloud.local
> ```
> Until you do this, `docker` commands will still say "permission denied."

***

<br>

# Step 3 
## Verify the installation

Confirm Docker is installed and working:

```bash
docker run --rm hello-world
```
> `docker run` downloads (if needed) and runs a container — here the tiny official `hello-world` image, which just prints a success message and exits. `--rm` automatically deletes the container after it finishes, so it doesn't leave clutter behind. If you see a "Hello from Docker!" message, the engine works. (If you get "permission denied," you skipped the logout/login in Step 2.)

```bash
docker --version
docker compose version
```
> prints the installed versions of the Docker engine and the Compose plugin. You're just confirming both are present. Note it's `docker compose` (a built-in plugin, two words), not the older standalone `docker-compose` — this project uses the modern plugin.

***

<br>

# Step 4 
## Create the folder structure

Now lay out a clean, deliberate folder structure. The guiding principle: **keep configuration separate from data.**

Folders structure should look like this:

```
~/docker/        ← configuration: compose files and .env (small "recipes")
   immich/
   nextcloud/
~/data/          ← the actual data (grows to hundreds of GB)
   immich/       ← Immich photo library = plaintext files
   nextcloud/    ← Nextcloud user files
```

Simple command for this layout:
```bash
mkdir -p ~/docker/immich ~/docker/nextcloud ~/data/immich ~/data/nextcloud
```
>`mkdir` creates directories; `-p` creates parent folders as needed and doesn't error if they already exist. The `~` is shorthand for your home folder (`/home/admin`). This single command creates four folders in two trees: `~/docker/` (for configuration) and `~/data/` (for the actual data).


> [!NOTE]
>Why this layout?
> * **Config vs data separation.** `~/docker/` holds tiny text files (the `docker-compose.yml` and `.env` that *define* each service). `~/data/` holds the big, irreplaceable stuff (your photos and files). Keeping them apart makes backups, permissions, and reasoning about the system far simpler — you back up `~/data/` for your memories, and `~/docker/` for your configuration.
> * **One folder per service.** Each app gets its own subfolder under both trees, so nothing gets tangled.
> * **Predictable paths.** Every later page references these exact paths (e.g. Immich's `UPLOAD_LOCATION` points at `~/data/immich`), so creating them now means the rest "just works."
>
> The databases (PostgreSQL for Immich, MariaDB for Nextcloud) deliberately do **not** get their own folders here. They're stored in Docker-managed volumes instead, which avoids a class of file-permission headaches on the Pi. The relevant pages handle this for you.

***

<br>

# Troubleshooting

* **`docker: permission denied` / "Cannot connect to the Docker daemon."** You haven't logged out and back in since adding yourself to the `docker` group ([Step 2](step-2)). Run `exit`, reconnect over SSH, and try again. To check your groups: 

  ```bash
  groups
  ```
  you should see `docker` listed.

* **The install script fails to download.** Check the Pi has internet 
  ```bash
  ping -c3 raspberrypi.com
  ```
  If your network blocks the script, see Docker's manual install instructions for Debian at [[docs.docker.com](https://docs.docker.com/engine/install/debian/)](https://docs.docker.com/engine/install/debian/).

* **`docker compose version` says "compose is not a docker command."** The Compose plugin didn't install. Re-run the install script, or install it with 

  ```bash
  sudo apt install -y docker-compose-plugin
  ```

***

<br>

# Checkpoint - Stage complete

You now have:

- [x] Docker engine and the Compose plugin installed,
- [x] your user able to run Docker without `sudo`,
- [x] a verified working installation (`hello-world` ran),
- [x] a clean `~/docker/` (config) and `~/data/` (data) folder structure ready for the services.

Next: **[[04 ‐ Tailscale]]** — set up secure remote access so you (and later your family) can reach the Pi from anywhere, without exposing anything to the public internet.

