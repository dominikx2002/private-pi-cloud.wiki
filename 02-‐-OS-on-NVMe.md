This page covers the **foundation:** getting a clean operating system running from the fast, durable NVMe SSD, and retiring the microSD card to rescue duty. Everything else in this project sits on top of what you build here, so take your time and verify each checkpoint before moving on.

### Why the OS goes on the NVMe (not the SD card)
The SD card is used **only to bootstrap** the system. The final goal is to run everything - OS, databases, Docker, and data - from the NVMe, because:
* **Speed**, especialy random I/O (databases, thumbnails, indexing) - see the [01 ‐ Hardware & Design/Why these choices](01-‐-hardware-&-design#why-these-choices) section.
* **Endurance** - SD cards wear out fast under the constant write load of 24/7 server with databases.

# <img src="https://cdn.simpleicons.org/raspberrypi/C51A4A" width="40" align="absmiddle"/> About the Operating System
This project runs on **Raspberry Pi OS Lite (64-bit)** - the first party OS, in its minimal "Lite" edition with no desktop environment. A home server is **_\*headless\*_**:
you never attach a monitor or keyboard, you manage it entirely over SSH. The desktop would only waste RAM and disk on a graphical interface you'd never see, so Lite keeps the system lean and leaves the Pi's resources for what matters - Immich and Nextcloud. The 64-bit build is required: the Pi 5 is a 64-bit machine and the Docker images for these apps are built for `arm64`.

***

> [!IMPORTANT]
> Before you begin, make sure you have everything on hand. See the **[Required devices & tools](Home#required-devices--tools)** on the Home page for the full list of required devices and tools and gather them before starting the steps below.

# Step 1 - Flash Raspberry Pi OS to the microSD
On your computer (Mac/PC), install **Raspberry Pi Imager** from [Official RaspberryPi Website](https://www.raspberrypi.com/software/). Insert the microSD card into receiver and set:
* **Device**: Raspberry Pi 5
* **Operating System**: Raspberry Pi OS (other) > Raspberry Pi OS Lite (64-bit)
* **Storage**: your inserted microSD card (double check the size, ~64 GB, so you don't pick the wrong disk).
* **Customization**
  * **Hostname**: a unique name to identify the device on your network — this guide uses `pi-cloud`. Use only letters, numbers and hyphens. You'll connect to it later as `<YOUR-HOSTNAME>.local`.
  * **Localisation**: set your capital city (e.g. `Warsaw (Poland)`), time zone (e.g. `Europe/Warsaw`) and keyboard layout (e.g. `pl`).
  * **User account**: set uasername & password and **save them** — this is your SSH login. Avoid spaces and special characters in the username (e.g. `admin`).
  * **Wi-Fi**: enter your network name and password **only if** the server will run over Wi-Fi. SSID is your network name. If you'll use an Ethernet cable (recommendedd for a 24/7 server), skip this.
  * **Remote access**: turn **enable SSH** `ON`, password authentication is fine to start. Without this you can't reach the headless Pi.
  * **Raspberry Pi Connect**: 
    > Leave it `OFF` Remote access in this project is handled by Tailscale. Running Connect as well is redundant, routes traffic through Raspberry Pi's servers, and adds an unnecessary always-on service.
* **Writing**: Check provided informations. When everything is set, click **Save**, then confirm. The Imager will erase the card and write the image (a few minutes).

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/finished_piOS_conf.png" width="600"/>

> [!NOTE]
Once the configuration is complete, safetly eject the microSD card. That's it foor the imaging step. Move on to the **[first boot](02-‐-os-on-nvme#step-2---first-boot-updates-and-bootloader)** step **below ↓**.

***

# Step 2 - First boot, updates, and bootloader
Insert the card into the Pi and connect the official 27 W power supply. If you chose **Ethernet**, plug in the network cable now; if you set up **Wi-Fi** during imaging, you can skip the cable — the Pi will join your network on its own. Wait ~1 minute for the first boot, then connect from your computer:

flashing Raspberry Pi OS via Imager, first boot & SSH, updates, bootloader EEPROM, disk detection, cloning to NVMe (rpi-clone), boot order, SD as rescue, verification
