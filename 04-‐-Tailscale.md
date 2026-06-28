This page sets up **Tailscale** — the **_secure, private network_** that lets you (and later your family) reach the Pi from anywhere, without exposing anything to the public internet. By the end, your Pi is part of your own private network, reachable by name, and ready to serve Nextcloud and Immich over HTTPS.

> [!NOTE]
> This guide uses `admin` as the Linux username and `pi-cloud` as the hostname. `<TAILNET>` is a placeholder for your own Tailscale network name (e.g. `tail53f8fd`) — you'll find your real one in [Step 3](04-‐-tailscale#step-3).

<br>

<div align="center">
<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-grey.svg" height="200"/>
</div>

# What is Tailscale <img src="https://cdn.simpleicons.org/tailscale/808080" height="30" align="absmiddle"/> , and why use it?

Getting to your Pi from outside your home is the one genuinely hard networking problem in this whole project. The naive way — opening ports on your router and pointing the internet at your Pi — turns a box full of family photos into a target for every automated scanner online. **Tailscale avoids that entirely.**

Tailscale builds a **private, encrypted mesh network** (based on [WireGuard](https://www.wireguard.com/)) between your own devices — your Pi, your laptop, your phone. This private network is called a **tailnet**. Devices in your tailnet can talk to each other directly and securely, as if they were on the same local network, no matter where they physically are. Nothing is published to the public internet; only devices logged into *your* account can see the Pi.

Three things Tailscale gives this project:

* **Reach your Pi from anywhere** — on mobile data, at work, on holiday — through an encrypted tunnel, with zero router configuration.
* **Names instead of IP addresses** (via *MagicDNS*) — connect to `pi-cloud` instead of memorising numbers.
* **Real HTTPS** — Tailscale can issue genuine TLS certificates for your devices, so Nextcloud and Immich load with a padlock (no scary "not secure" warnings). The later pages rely on this.

> [!TIP]
> A couple of terms you'll see:
> * **Tailnet** — your private network of devices.
> * **MagicDNS** — Tailscale's built-in DNS, so devices are reachable by name (`pi-cloud`) instead of IP.
> * **`tailscale serve`** — a feature that publishes a local service (like Nextcloud on port 8080) over HTTPS inside your tailnet. You'll use it on the Nextcloud and Immich pages.

***

<br>

# Step 1
## Install Tailscale on the Pi

Install Tailscale using its official script:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```
> `curl -fsSL` downloads the official install script (the flags: fail quietly on errors, silent, still show real errors, follow redirects). The `|` (pipe) feeds that script straight into `sh`, which runs it. The script detects Raspberry Pi OS / Debian, adds Tailscale's package repository, and installs Tailscale. It uses `sudo` internally, so it may ask for your password.

***

<br>

# Step 2
## Connect the Pi to your tailnet

Bring Tailscale up and register this device on your account:

```bash
sudo tailscale up
```
> starts Tailscale and connects the Pi to your tailnet. The first time, it prints an **authentication URL**.
>
> <img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-setup.png" width="550"/>

Copy that link into a browser (on any device).

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-login.png" width="600"/>

Sign in (Google, GitHub, Microsoft or email — pick one and remember it, you'll use the same account on every device).

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-succes-login.png" width="600"/>

Click "Connect" and after few seconds you will be redirected to your tailscale panel.

Once you've authenticated in the browser, confirm it's connected:

```bash
tailscale status
```
> lists the devices in your tailnet and whether they're online. You should see `pi-cloud` listed. Right now it may be the only device — that's fine, you'll add your laptop and phone next.

Check the Pi's Tailscale address:

```bash
tailscale ip -4
```
> prints the Pi's **Tailscale IP** — a private `100.x.y.z` address that only works inside your tailnet (it's not reachable from the public internet). You normally won't type this by hand once MagicDNS is on, but it's good to know it exists.

***

<br>

# Step 3
## Enable MagicDNS and HTTPS (admin console)

Two settings make the rest of the project pleasant. Both are toggles in the **Tailscale admin console** in your browser — go to [login.tailscale.com](https://login.tailscale.com/admin) and sign in with the same account.

**1. Enable MagicDNS.** In the **DNS** tab, turn on **MagicDNS**. It should be enabled by default. This lets every device in your tailnet reach the Pi by name (`pi-cloud`) instead of its IP address.

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-dns.png" width="600"/>

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-magicdns.png" width="600"/>

**2. Enable HTTPS certificates.** Still in the **DNS** tab, find and enable **HTTPS Certificates**. This lets Tailscale issue real TLS certificates for your devices, so Nextcloud and Immich can be served over `https://` with a valid padlock later.

<img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-https.png" width="600"/>

While you're here, note your **tailnet name** — it looks like `tailXXXXXX.ts.net` and appears in the DNS tab. Your Pi's full address becomes:

```
pi-cloud.<TAILNET>.ts.net
```

> [!IMPORTANT]
> Wherever this Wiki shows `<TAILNET>`, substitute your own tailnet name (the `tailXXXXXX` part). For example, if your tailnet is `tail53f8fd.ts.net`, then Nextcloud will live at `https://pi-cloud.tail53f8fd.ts.net`.

***

<br>

# Step 4
## Install Tailscale on your other devices

Tailscale only connects devices that are signed into the **same account**. Install it everywhere you want to reach the Pi from:

* **Mac / Windows / Linux** — download the app from [tailscale.com/download](https://tailscale.com/download) and sign in with the same account.

  <img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-app-mac.png" width="600"/>

* **iPhone / iPad / Android** — install **Tailscale** from the App Store / Play Store and sign in with the same account.

  <img src="https://raw.githubusercontent.com/dominikx2002/private-pi-cloud/main/assets/tailscale-app-iphone.png" height="500"/>

Once signed in, each device joins your tailnet and can reach `pi-cloud`. Verify from your computer:

```bash
ping pi-cloud
```
> if MagicDNS is working and Tailscale is connected, the name `pi-cloud` resolves and you get replies. (Press `Ctrl+C` to stop.) If it doesn't resolve, see Troubleshooting below.

***

<br>

# How access works — local vs remote

It's worth understanding when Tailscale is and isn't involved, because it explains the family setup later:

* **At home, same Wi-Fi as the Pi** — your device can reach the Pi directly over the local network (`pi-cloud.local`). Tailscale isn't strictly required here.
* **Away from home** — the local network is gone, so Tailscale provides the secure tunnel back to the Pi via `pi-cloud.<TAILNET>.ts.net`.

> [!IMPORTANT]
> Tailscale here is **not** a _"hide my IP / route all my traffic"_ VPN. By default it only connects *your own devices to each other* — your normal internet browsing is untouched. It's a private bridge to your Pi, not a traffic tunnel. That's why it's lightweight enough to leave running on a phone.

***

<br>

# Troubleshooting

* **Can't reach the Pi or its web pages, even though Tailscale says "connected."** The most common cause is **another VPN running at the same time** on your computer or phone (NordVPN, Proton, etc.). A second VPN hijacks the network and cuts off the route to your tailnet. **Disable the other VPN** and make sure only Tailscale is active, then try again.

* **`pi-cloud` name doesn't resolve.** Confirm **MagicDNS** is enabled in the admin console (Step 3), that the device is signed in and shows as connected in:
  ```bash
  tailscale status
  ```
  and that you're using the same account on every device. As a fallback you can always reach the Pi by its Tailscale IP from:
  ```bash
  tailscale ip -4
  ```
  <br>

* command **`tailscale status` shows the Pi as "offline" / "stopped."** Re-run:
  ```bash
  sudo tailscale up
  ```
  on the Pi and re-authenticate if prompted. Check the service is running with 
  ```bash
  sudo systemctl status tailscaled
  ```
  <br>

* **The auth URL expired before you opened it.** Just re-run to get a fresh link:
  ```bash
  sudo tailscale up
  ```

***

<br>

# Checkpoint - Stage complete

You now have:

- [x] Tailscale installed on the Pi and connected to your tailnet,
- [x] MagicDNS enabled (reach the Pi by name: `pi-cloud`),
- [x] HTTPS certificates enabled (ready for Nextcloud & Immich padlocks),
- [x] your tailnet name noted (`<TAILNET>`),
- [x] Tailscale installed and signed in on your computer (and phone).

Next: **[[05 ‐ Nextcloud]]** — deploy your file cloud and serve it securely over HTTPS through Tailscale.