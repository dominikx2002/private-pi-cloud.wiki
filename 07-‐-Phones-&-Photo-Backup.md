This page connects the phones — yours and your family's — to Immich and turns on **automatic photo backup**. This is the moment the project stops being a server and starts being *useful*: photos taken on a phone land on your own disk, automatically.
 
> [!NOTE]
> `<TAILNET>` is your Tailscale network name from the [[04 ‐ Tailscale]] page. `<PI-LOCAL-IP>` is the Pi's address on your home network (find it with `ip a` on the Pi — the address on `wlan0` or `eth0`, e.g. `192.168.x.x`).

# The two ways a phone reaches the server
 
This is the key idea of this page, and it decides how simple the setup is for each person:
 
* **At home, on your Wi-Fi** — the phone is on the same network as the Pi, so Immich can reach it **directly**. No Tailscale needed at all.
* **Away from home** — the local network is gone. The phone needs **Tailscale** to tunnel back to the Pi.
So there are two possible server addresses:
 
| Where | Address | Tailscale needed? |
|---|---|---|
| At home (local Wi-Fi) | `http://pi-cloud.local:2283` (or `http://<PI-LOCAL-IP>:2283`) | ❌ No |
| Anywhere (via Tailscale) | `https://pi-cloud.<TAILNET>.ts.net:8443` | ✅ Yes |
 
> [!TIP]
> **This is what makes family onboarding easy.** Most people charge their phone at home overnight — which is exactly when a photo backup wants to run. If someone only ever backs up at home, they need **only the Immich app** and the local address. No Tailscale, no second app, nothing to explain. Photos taken while out simply upload when they get home.
 
***
 
<br>

# Step 1

## Install the apps
 
On your own phone (the "power user" setup, working both at home and away), install **two** apps:
 
1. **Tailscale** — from the App Store / Google Play. Sign in with the **same account** you used on the [[04 ‐ Tailscale]] page. Once signed in, it quietly stays connected; you don't interact with it day to day.
2. **Immich** — from the App Store / Google Play.
For a family member who only backs up at home, install **only Immich** (skip Tailscale entirely — see Step 5).
 
***
 
<br>

# Step 2

## Connect the Immich app to your server
 
Open Immich. On the login screen it asks for a **Server Endpoint URL** — this is the address of *your* server, not a company's:
 
```
https://pi-cloud.<TAILNET>.ts.net:8443
```
 
Then sign in with the **email and password** of the Immich account (the admin account you created on the [[06 ‐ Immich]] page, or a family member's account).
 
> [!IMPORTANT]
> If the app can't reach the server, the cause is almost always one of two things: **Tailscale isn't connected**, or **another VPN is running** and hijacking the traffic. Turn the other VPN off — Tailscale and a second VPN don't coexist.
 
***
 
<br>
# Step 3
## Set both addresses (home + away)
 
Immich can hold **two** server addresses and switch between them automatically depending on which network the phone is on. This gives you the best of both worlds: at home it connects directly over Wi-Fi (fast, no Tailscale), and away it uses Tailscale.
 
In the Immich app: **Settings → Networking** (name may vary slightly by version), then:
 
* Enable the local-network option and give it your **home Wi-Fi network** plus the local address:
```
  http://pi-cloud.local:2283
```
* Keep the **external** address as the Tailscale one:
```
  https://pi-cloud.<TAILNET>.ts.net:8443
```
 
Immich now detects which network it's on and picks the right address by itself.
 
***
 
<br>
# Step 4
## Turn on automatic backup
 
In the Immich app, open the **backup** section:
 
1. Enable **Backup** (auto-backup).
2. Choose which **albums** to back up — typically "Recents"/"Camera Roll" for everything, or select specific albums.
3. Optionally restrict uploads to Wi-Fi only, so you don't burn mobile data on videos.
The app shows a running count: total assets selected, how many are already backed up, and how many remain. Leave the app open (and the phone charging) for the first big upload — an initial library of a few thousand photos takes a while.
 
Verify from the Pi that files are really landing on disk:
 
```bash
find ~/data/immich/library -type f | wc -l
```
> `find ... -type f` lists every file under the Immich library folder, and `wc -l` counts the lines. Run it twice a few minutes apart — the number should be growing. This proves the photos are arriving as **plain files** on your NVMe, exactly as designed.
 
***
 
<br>
# Step 5
## Onboarding family (the simple path)
 
For less technical family members, keep it to **one app and one address**:
 
1. Create their account on the Pi: **Administration → Users → Create user** (see the [[06 ‐ Immich]] page). Give them an email (their login) and a temporary password.
2. On their phone: install **only the Immich app**.
3. Server Endpoint URL — give them the **local** address:
```
   http://pi-cloud.local:2283
```
4. Sign in with their account, enable backup, choose albums.
That's it. **No Tailscale, no VPN, nothing to configure.** Their photos back up whenever they're home on the Wi-Fi — which, for most people, is every night.
 
> [!IMPORTANT]
> **Set expectations honestly.** Tell them: *"It backs up when you're home on our Wi-Fi. Photos you take out and about will upload when you get back. Open the app now and then to let it catch up."* Managing that expectation up front is the difference between family adopting this and quietly going back to iCloud.
 
> [!TIP]
> If `pi-cloud.local` doesn't resolve on their phone, use the Pi's IP instead (`http://<PI-LOCAL-IP>:2283`). To stop that IP from ever changing, set a **DHCP reservation** for the Pi in your router — then the address is stable forever.
 
***
 
<br>
# One account, several devices
 
You can sign in to the **same Immich account** from multiple devices (phone, tablet, an old phone). Each device backs up **its own** photos into that one shared library, and Immich detects duplicates, so the same photo arriving from two devices won't be stored twice. Each device also keeps its **own** choice of which albums to back up.
 
***
 
<br>
# ⚠️ The iOS reality check
 
This is the one genuine compromise of the whole project, and it's worth understanding — it's an **Apple limitation, not an Immich flaw**:
 
* **iOS does not let third-party apps sync invisibly in the background** the way iCloud does. Only Apple's own services get that privilege.
* In practice: Immich backs up when the app is open, and gets *limited* background time otherwise. So photos may not upload the instant you take them.
* **The habit that fixes it:** open the Immich app for a moment now and then (especially at home, on the charger). It catches up quickly.
> [!IMPORTANT]
> **"Optimize iPhone Storage" is the usual culprit** behind uploads that fail or stall — especially large `.MOV` videos. With that setting on, iOS keeps only a small placeholder on the device and the original lives in iCloud, so Immich can't read the real file. If uploads misbehave, check **Settings → Photos** on the iPhone.
 
> [!WARNING]
> **Keep iCloud running in parallel until you trust the new setup.** Don't delete photos from your phone (or turn off iCloud Photos) the moment Immich says "backed up". Verify the files are really on the Pi, and only then consider winding iCloud down. Better still: keep both for a while — redundancy is the whole point.
 
***
 
<br>
# Checkpoint - Stage complete
 
You now have:
 
- [x] the Immich app installed and pointed at your own server,
- [x] both addresses configured (local at home, Tailscale away),
- [x] automatic backup enabled and verified (files appearing under `~/data/immich`),
- [x] a simple, one-app path for family members,
- [x] a clear understanding of the iOS background-sync limitation.
Next — and this is the important one: **[[08 ‐ Backup (3‐2‐1)]]**. Right now every photo you just uploaded exists in exactly **one** place: that single NVMe drive. "Uploaded to the server" is **not** the same as "safe". The next page fixes that.
 
***
 
<br>
# Troubleshooting
 
* **App can't reach the server.** Tailscale not connected, or **another VPN is active** — disable it. At home, try the local address (`http://pi-cloud.local:2283`) to isolate the problem.
* **Uploads time out (`NSURLErrorDomain code=-1001`), usually on `.MOV` videos.** The file is large and the connection is slow (mobile data). It's harmless — Immich retries. Finish the initial backup **at home on Wi-Fi**, with the phone on a charger.
* **Some photos never upload.** Check **"Optimize iPhone Storage"** (see above) — the original may not be on the device at all. Also confirm the album containing them is actually selected for backup.
* **Backup stops when the screen locks.** Expected on iOS (background limits). Keep the app in the foreground and the phone plugged in for the initial bulk upload.
* **Family member's phone can't find `pi-cloud.local`.** Use the Pi's local IP instead, and consider a DHCP reservation in the router so it never changes.