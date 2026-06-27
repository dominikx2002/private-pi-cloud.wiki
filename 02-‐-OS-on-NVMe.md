This page covers the **foundation:** getting a clean operating system running from the fast, durable NVMe SSD, and retiring the microSD card to rescue duty. Everything else in this project sits on top of what you build here, so take your time and verify each checkpoint before moving on.

### Why the OS goes on the NVMe (not the SD card)
The SD card is used **only to bootstrap** the system. The final goal is to run everything - OS, databases, Docker, and data - from the NVMe, because:
* **Speed**, especially random I/O (databases, thumbnails, indexing) - see the [[01 ‐ Hardware & Design/Why these choices](https://claude.ai/chat/01-%E2%80%90-hardware-&-design#why-these-choices)](01-‐-hardware-&-design#why-these-choices) section.
* **Endurance** - SD cards wear out fast under the constant write load of a 24/7 server with databases.
<br>

# <img src="https://cdn.simpleicons.org/raspberrypi/C51A4A" width="40" align="absmiddle"/> About the Operating System
This project runs on **Raspberry Pi OS Lite (64-bit)** - the first party OS, in its minimal "Lite" edition with no desktop environment. A home server is **_\*headless\*_**:
you never attach a monitor or keyboard, you manage it entirely over SSH. The desktop would only waste RAM and disk on a graphical interface you'd never see, so Lite keeps the system lean and leaves the Pi's resources for what matters - Immich and Nextcloud. The 64-bit build is required: the Pi 5 is a 64-bit machine and the Docker images for these apps are built for `arm64`.

***

> [!IMPORTANT]
> Before you begin, make sure you have everything on hand. See the **[[Required devices & tools](https://claude.ai/chat/Home#required-devices--tools)](Home#required-devices--tools)** on the Home page for the full list of required devices and tools and gather them before starting the steps below.

<br>

# Step 1 - Flash Raspberry Pi OS to the microSD
On your computer (Mac/PC), install **Raspberry Pi Imager** from [[Official RaspberryPi Website](https://www.raspberrypi.com/software/)](https://www.raspberrypi.com/software/). Insert the microSD card into the reader and set:
* **Device**: Raspberry Pi 5
* **Operating System**: Raspberry Pi OS (other) > Raspberry Pi OS Lite (64-bit)
* **Storage**: your inserted microSD card (double check the size, ~64 GB, so you don't pick the wrong disk).
* **Customization**
  * **Hostname**: a unique name to identify the device on your network — this guide uses `pi-cloud`. Use only letters, numbers and hyphens. You'll connect to it later as `pi-cloud.local`.
  * **Localisation**: set your capital city (e.g. `Warsaw (Poland)`), time zone (e.g. `Europe/Warsaw`) and keyboard layout (e.g. `pl`).
  * **User account**: set username & password and **save them** — this is your SSH login. Avoid spaces and special characters in the username (e.g. `admin`).
  * **Wi-Fi**: enter your network name and password **only if** the server will run over Wi-Fi. SSID is your network name. If you'll use an Ethernet cable (recommended for a 24/7 server), skip this.
  * **Remote access**: turn **enable SSH** `ON`, password authentication is fine to start. Without this you can't reach the headless Pi.
  * **Raspberry Pi Connect**: 
    > Leave it `OFF` Remote access in this project is handled by Tailscale. Running Connect as well is redundant, routes traffic through Raspberry Pi's servers, and adds an unnecessary always-on service.
* **Writing**: Check provided informations. When everything is set, click **Save**, then confirm. The Imager will erase the card and write the image (a few minutes).

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/finished_piOS_conf.png" width="600"/>

Once the configuration is complete, safely eject the microSD card. That's it for the imaging step. Move on to the **[[first boot](https://claude.ai/chat/02-%E2%80%90-os-on-nvme#step-2---first-boot-updates-and-bootloader)](02-‐-os-on-nvme#step-2---first-boot-updates-and-bootloader)** step **below ↓**.

***

<br>

# Step 2 - First boot, updates, and bootloader
> [!NOTE]
> You can also configure the Pi directly by attaching a monitor and keyboard to it — but the whole point of a headless setup is doing it remotely over SSH. To do that, your own computer needs an **SSH client**. On **macOS and Linux** it's built in (just open the Terminal); on **Windows** it's normally included too. SSH is available almost everywhere by default, but if for some reason it isn't, see the official Raspberry Pi guide on how to set it up: [[Raspberry Pi — Remote access (SSH)](https://www.raspberrypi.com/documentation/computers/remote-access.html)](https://www.raspberrypi.com/documentation/computers/remote-access.html).

Insert the card into the Pi and connect the official power supply. If you chose **Ethernet**, plug in the network cable now; if you set up **Wi-Fi** during imaging, you can skip the cable — the Pi will join your network on its own. Wait ~1 minute for the first boot, then connect from your **computer**:

```bash
ssh admin@pi-cloud.local
```
> `ssh` opens a [[secure remote shell](https://en.wikipedia.org/wiki/Secure_Shell)](https://en.wikipedia.org/wiki/Secure_Shell) - a text
> session on the Pi from your own computer. `admin` is the username you set in the Imager, and `pi-cloud.local` is the Pi's address on your home network (the hostname + `.local`, resolved automatically by mDNS). The first time you connect, it asks you to confirm the host's fingerprint - type `yes`, then enter your password set in [[Step 1/Customization/User account](https://claude.ai/chat/02-%E2%80%90-os-on-nvme#step-1---flash-raspberry-pi-os-to-the-microsd)](02-‐-os-on-nvme#step-1---flash-raspberry-pi-os-to-the-microsd)

>[!TIP]
If `pi-cloud.local` doesn't resolve, find the Pi's IP address in your router's device list and connect with `ssh admin@<IP>` instead.

Once you're in:
### Update the system

```bash
sudo apt update && sudo apt full-upgrade -y
```
> `apt` is the package manager (it installs and updates software). `apt update` refreshes the list of available package versions; `apt full-upgrade` then installs the newest versions of everything already on the system. `sudo` runs the command with administrator rights (required to modify system files). `-y` auto-answers "yes" so it doesn't stop to ask for confirmation. The `&&` means _"run the second command only if the first one succeeded"_.

> [!IMPORTANT]
Keep the software on your Raspberry Pi up to date. This helps to keep your Raspberry Pi secure from **vulnerabilities** and ensures that you get the latest bug fixes. It also updates your Linux kernel and firmware.

### Update the bootloader (EEPROM)
This is the tiny firmware that starts the Pi, and an _up-to-date_ version is **critical for booting from NVMe**:

```bash
sudo rpi-eeprom-update -a
```
> `rpi-eeprom-update` manages the Pi's bootloader firmware. The `-a` flag means _"apply all available updates"_. `sudo` is needed because firmware is system-level. This stages the update to be applied on the next restart.

```bash
sudo reboot
```
> restarts the Pi (which also applies the staged bootloader update). Your SSH connection will drop - that's expected. Wait ~1 minute and reconnect with the same `ssh admin@pi-cloud.local` command.

After reconnecting, confirm the bootloader version **(a recent date means you're good)**:
```bash
vcgencmd bootloader_version
```
> `vcgencmd` queries the Pi's firmware for low-level info; `bootloader_version` prints the date and version of the currently installed bootloader. You're just checking it updated to a recent build.

***

<br>

# Step 3 - Confirm the NVMe is detected

Before cloning anything, make sure the Pi actually sees the disk:

```bash
lsblk
```
> `lsblk` ("list block devices") lists all storage devices and their partitions. Look for a device named `nvme0n1` — that's your SSD. Its reported size will be a bit smaller than the capacity printed on the box (for example, a drive sold as "1 TB" shows as roughly 931 GiB). This is normal: manufacturers count 1 TB as 1,000,000,000,000 bytes, while the system measures in binary units (GiB), so the number always looks a little lower. The SD card appears separately as `mmcblk0`.

If the disk shows up, you can skip to the [[4 Step](https://claude.ai/chat/02-%E2%80%90-os-on-nvme#4---step-4-clone-the-system-onto-the-nvme)](02-‐-os-on-nvme#4---step-4-clone-the-system-onto-the-nvme) section. If it doesn't, dig a little deeper:
```bash
lspci
```
> `lspci` lists devices on the PCIe bus (the high-speed connection the NVMe uses). You should see an entry like "Non-Volatile memory controller" - that confirms the drive is detected at the hardware level, even if the OS hasn't mounted it yet.

```bash
dmesg | grep -i nvme
```
> `dmesg` prints the kernel's log (messages from the system as it boots and detects hardware). The `|` (pipe) sends that output into `grep`, which filters it; `-i nvme` keeps only lines mentioning "nvme" (case-insensitive). You're looking for lines showing the NVMe device being enabled.

> [!NOTE]
> Many third-party cases (including the Argon NEO 5) enable the PCIe port automatically, so the disk appears with no extra config. If `nvme0n1` does not show up, add this single line to the end of `/boot/firmware/config.txt` and reboot:
> ```bash
> echo "dtparam=nvme" | sudo tee -a /boot/firmware/config.txt > /dev/null
> ```
> ```bash
> sudo reboot
> ```
> if it still doesn't appear, the most likely culprit is a loose **FPC ribbon cable** inside the case - power off and re-seat it.

> [!TIP]
**Leave PCIe Gen 3 for later**. The Pi 5 runs PCIe at Gen 2 by default. You can force Gen 3 for extra speed (`dtparam=pciex1_gen=3`), but it's officially "uncertified" and best added as a final tweak once everything works - not now, so you don't confuse a Gen 3 instability with boot problem.

***

<br>

# Step 4 - Clone the system onto the NVMe
We **clone** the running system from the SD card to the NVMe rather than flashing a fresh image. For a headless setup this is safer: the clone carries your working configuration 1:1 (SSH, user, Wi-Fi, hostname), so there's no risk of locking yourself out of the new disk. Since the SD install is brand-new, there's no cruft to carry over.

### Install `rpi-clone`, the tool that does the cloning:
```bash
sudo apt install -y git
```
> installs `git` (a tool for downloading code repositories), which we need to fetch `rpi-clone`. `apt install` adds new software; `-y` auto-confirms.

```bash
cd ~
git clone https://github.com/geerlingguy/rpi-clone.git
```
> `git clone` downloads a copy of the `rpi-clone` repository from GitHub into a new folder called `rpi-clone` in your user directory.

```bash
cd ~/rpi-clone
sudo cp rpi-clone rpi-clone-setup /usr/local/sbin
```
> `cd ~/rpi-clone` moves you into the downloaded folder. `cp` copies the two program files (`rpi-clone` and `rpi-clone-setup`) into `/usr/local/sbin` — a system folder for admin commands — so you can run `rpi-clone` from anywhere. `sudo` is needed because that folder is system-owned.

### Clone the system to the NVMe:
```bash
sudo rpi-clone nvme0n1
```
> `rpi-clone nvme0n1` copies your entire running system from the SD card onto the NVMe disk (`nvme0n1`). `sudo` is required because it reads and writes whole disks. The script shows the source (`mmcblk0`) and target (`nvme0n1`), then asks a couple of questions:
* confirm initialising the disk (creating partitions) → type `yes`
* an optional label → type something like `pi-cloud` or just press Enter

It then copies everything (a few minutes). `rpi-clone` automatically sets the correct partition IDs and boot configuration on the NVMe, and expands the partition to fill the whole disk — so you'll have the full ~931 GB available, not the SD card's size.

> [!CAUTION]
`rpi-clone` erases the target disk (`nvme0n1`). That's fine here because the NVMe is empty — but always double-check the device name before running a command that overwrites a disk. Wiping the wrong device is unrecoverable.

***

<br>

# Step 5 - Set the boot order (NVMe first, SD as fallback)
Tell the Pi to boot from the NVMe first, and fall back to the SD card if the NVMe ever fails:
```bash
sudo EDITOR=nano rpi-eeprom-config --edit
```
> opens the bootloader configuration in a text editor. `rpi-eeprom-config --edit` lets you edit the firmware settings; `EDITOR=nano` tells it to use nano (a beginner-friendly editor) instead of the default. `sudo` is required because this changes firmware.

In the editor, find the `BOOT_ORDER=` line and set it to:
```txt
BOOT_ORDER=0xf416
```
Save with `Ctrl+O` then `Enter`, and exit with `Ctrl+X`. The change is applied on the next reboot.

> [!NOTE]
**How to read `0xf416`** (right to left): `6` = NVMe, `1` = SD card, `4` = USB, `f` = restart/loop. So the Pi tries **NVMe first**, then SD card, then USB. This gives you automatic fallback: if the NVMe ever won't boot, the rescue SD card takes over by itself - even if it's left in the slot.

***

<br>

# Step 6 - Reboot and verify you're running from the NVMe
Leave the SD card in for now (we want to confirm the Pi chooses the NVMe anyway):
```bash
sudo reboot
```
> restarts the Pi so the new boot order takes effect. Reconnect over SSH after ~1 minute.

Then check where the system is actually running from:
```bash
findmnt /
```
> `findmnt /` shows which device is mounted as the root filesystem `/` (the main system drive). The checkpoint: the `SOURCE` must now be `/dev/nvme0n1p2` — meaning you're booting from the NVMe, not the SD card (`mmcblk0p2`).

```bash
lsblk
```
You should see `nvme0n1p2` mounted at `/` and using the full disk size. The SD card (`mmcblk0`) will be present but with no mountpoints — confirming the system isn't using it.

A good result looks like:<br>

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/lsblk.png" width="600"/>

***

<br>

# Step 7 - Retire the SD card to rescue duty
Now make the SD card your emergency boot media:
```bash
sudo poweroff
```
> safely shuts down the Pi completely (unlike `reboot`, it stays off). Wait until it fully powers down (~15–20 s) before unplugging anything.

**Then remove the microSD card** and store it somewhere safe. This is your rescue card: if the NVMe ever fails or you break the configuration, insert it and you have something to boot from.

Power the Pi back on (now without the card), reconnect, and confirm one last time that it boots cleanly from the NVMe alone:
```bash
findmnt /
lsblk
```
> the same two checks as before. This time `mmcblk0` should be **gone** from `lsblk` (the card is out), and / should still be on `nvme0n1p2` — proving the Pi runs entirely from the NVMe.

***

<br>

# Checkpoint - Stage complete
You now have:
- [x] a clean Raspberry Pi OS Lite system running entirely from the NVMe SSD,
- [x] the Pi booting from the disk (with the SD card as automatic fallback),
- [x] the microSD retired as a rescue card,
- [x] working SSH access.

This is the foundation. Next: [[03 ‐ Docker]] - install the container engine and lay out a tidy folder structure for all the services.

***

<br>

# Troubleshooting
**`lsblk`** doesn't show **`nvme0n1`**. Add `dtparam=nvme` to `/boot/firmware/config.txt` and `reboot`. If still missing, re-seat the FPC ribbon cable in the case (power off first). Confirm the drive is at least seen at the hardware level with `lspci`.

**`Input/output error`** or commands suddenly fail (**`command not found`**). The NVMe "dropped off" the bus — almost always **underpowered**. Restart physically (unplug power, wait 30 s, replug). Check for voltage drops with `vcgencmd get_throttled` (`0x0` = fine; anything else = under-voltage → use the official 27 W supply). See the [[09 ‐ Troubleshooting]] page.

**`pi-cloud.local` won't connect**. Use the Pi's IP from your router, or wait longer for first boot. mDNS (`.local`) can take a moment to register.