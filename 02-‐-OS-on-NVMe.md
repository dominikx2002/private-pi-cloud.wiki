This page covers the **foundation:** getting a clean operating system running from the fast, durable NVMe SSD, and retiring the microSD card to rescue duty. Everything else in this project sits on top of what you build here, so take your time and verify each checkpoint before moving on.

### Why the OS goes on the NVMe (not the SD card)
The SD card is used **only to bootstrap** the system. The final goal is to run everything - OS, databases, Docker, and data - from the NVMe, because:
* **Speed**, especialy random I/O (databases, thumbnails, indexing) - see the [[01 ‐ Hardware & Design]] page.
* **Endurance** - SD cards wear out fast under the constant write load of 24/7 server with databases.

# <img src="https://cdn.simpleicons.org/raspberrypi/C51A4A" width="40" align="absmiddle"/> About the Operating System
This project runs on **Raspberry Pi OS Lite (64-bit)** - the first party OS, in its minimal "Lite" edition with no desktop environment. A home server is **_\*headless\*_**:
you never attach a monitor or keyboard, you manage it entirely over SSH. The desktop would only waste RAM and disk on a graphical interface you'd never see, so Lite keeps the system lean and leaves the Pi's resources for what matters - Immich and Nextcloud. The 64-bit build is required: the Pi 5 is a 64-bit machine and the Docker images for these apps are built for `arm64`.

***

## Step 1 - Flash Raspberry Pi OS to the microSD
On your computer (Mac/PC), install **Raspberry Pi Imager** from [Official RaspberryPi Website](https://www.raspberrypi.com/software/).

flashing Raspberry Pi OS via Imager, first boot & SSH, updates, bootloader EEPROM, disk detection, cloning to NVMe (rpi-clone), boot order, SD as rescue, verification
