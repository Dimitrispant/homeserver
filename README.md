# Home server on your Raspberry Pi 4

This folder sets up seven apps on your Pi with Docker, next to Plex, and doesn't change anything in Plex.
Together they use roughly 1 GB of RAM.

| App | What it does | Open it at |
|---|---|---|
| **Homepage** | One start page with links and live status for everything | `http://PI_IP:3000` |
| **Pi-hole** | Blocks ads and trackers for every device in the house | `http://PI_IP:8080/admin` |
| **Tautulli** | Plex statistics: who watches what, history, notifications | `http://PI_IP:8181` |
| **Uptime Kuma** | Checks your apps and devices, alerts you when one goes down | `http://PI_IP:3001` |
| **NetAlertX** | Lists every device on your network, alerts you about new ones | `http://PI_IP:20211` |
| **Portainer** | Manage the containers from your browser | `https://PI_IP:9443` |
| **Samba** | A network folder for your computers | Windows `\\PI_IP\Media` · Mac `smb://PI_IP/Media` |

`PI_IP` = your Pi's address, for example `192.168.1.50`.

---

## Before you start

Run these on the Pi (over SSH) and note the answers:

```bash
dpkg --print-architecture   # must say arm64 (if it says armhf, stop: these apps need 64-bit Raspberry Pi OS)
hostname -I                 # the first address is your PI_IP
id                          # uid=1000 ... gid=1000 (if different, you'll change PUID/PGID)
ip route | grep default     # "dev eth0" = cable, "dev wlan0" = Wi-Fi (needed for NetAlertX)
ls /mnt/media               # the folder with your Plex movies/shows (use your own path if it's elsewhere)
```

Not sure where your media folder is? In Plex: *Settings → Manage → Libraries*, edit a library, and the *Add folders* tab shows its path.

**Give the Pi a fixed address.** In your router, look for *DHCP reservation*, *static lease* or *address reservation*, and reserve the Pi's current IP. Pi-hole and all the links below depend on it never changing.

---

## Step 1 – Install Docker

Skip this step if `docker compose version` already works (for example, if your Plex runs in Docker).

```bash
curl -fsSL https://get.docker.com -o get-docker.sh
sudo sh get-docker.sh
sudo usermod -aG docker $USER
```

Log out and back in (or `sudo reboot`), then check it works:

```bash
docker compose version
```

## Step 2 – Copy this folder to the Pi

On your **computer**, open a terminal (on Windows, PowerShell) in the folder where you downloaded `homeserver.zip`, and run (replace `YOUR_USER` with the name you use for SSH, often `pi`):

```bash
scp homeserver.zip YOUR_USER@PI_IP:~/
```

(Or drag it over with WinSCP / FileZilla.) Then on the **Pi**:

```bash
sudo apt install -y unzip
unzip homeserver.zip
cd ~/homeserver
```

## Step 3 – Enter your settings

```bash
nano .env
```

Change `PI_IP`, `PIHOLE_PASSWORD`, `SHARE_PATH`, `SAMBA_USER` and `SAMBA_PASSWORD` (and `PUID`/`PGID` if `id` didn't show 1000).
Leave the last section empty for now. Save with **Ctrl+O, Enter**, exit with **Ctrl+X**. Then protect the file:

```bash
chmod 600 .env
```

## Step 4 – Start everything

First make sure nothing else is using the DNS and file-sharing ports:

```bash
sudo ss -tulpn | grep -E ':(53|445) '
```

It should print nothing. (If it shows something, for example a Samba you installed earlier, sort that out first. Ask me if unsure.)

```bash
docker compose up -d
```

The first start downloads about 1–2 GB, so give it a few minutes. Then check:

```bash
docker compose ps
```

Every app should show `Up` / `running`. Open the dashboard: **`http://PI_IP:3000`**.
Some tiles will say *API Error* until you finish step 6. That's expected.

## Step 5 – First-time setup of each app

### Portainer (do this one first)
For security, Portainer only allows the first setup **within 5 minutes of starting**. If more time has passed, run `docker restart portainer` first.

1. Get the one-time setup token:
   ```bash
   docker logs portainer 2>&1 | grep setup_token
   ```
2. Open `https://PI_IP:9443`. Your browser will warn about the certificate (Portainer makes its own). Choose *Advanced → Continue*.
3. Paste the token and create your admin user. The password must be at least 12 characters.
4. Click **Get Started** to manage the Docker on this Pi.

If you see *"timed out for security purposes"*: `docker restart portainer`, get the **new** token and try again.

### Pi-hole
Open `http://PI_IP:8080/admin` and log in with `PIHOLE_PASSWORD`. Nothing else is needed for now. You'll switch on blocking for the whole house in step 7.

### Tautulli
Open `http://PI_IP:8181` and follow the wizard: sign in with your Plex account, then set the Plex server to **IP `PI_IP`**, **port `32400`**.

### Uptime Kuma
Open `http://PI_IP:3001`. If it asks which database to use, pick **SQLite**. Create your admin user, then add these monitors with **Add New Monitor**:

| Name | Monitor type | What to fill in |
|---|---|---|
| Internet | Ping | Hostname `1.1.1.1` |
| Router | Ping | Your router's address, e.g. `192.168.1.1` |
| Plex | HTTP(s) | URL `http://PI_IP:32400/identity` |
| Pi-hole | DNS | Hostname `google.com`, Resolver Server `PI_IP` |
| Network share | TCP Port | Hostname `PI_IP`, Port `445` |

- **Alerts:** *Settings → Notifications → Setup Notification* (Telegram, email, ntfy, Discord and many more), then enable it on each monitor.
- **For the dashboard tile:** *Status Pages → New Status Page*, name `Home`, slug **`home`**, add your monitors, *Save*.

### NetAlertX
Open `http://PI_IP:20211` → **Settings**, type `SCAN_SUBNETS` in the *Filter Settings* box.
Remove the example entries and add your network, for example:

```
192.168.1.0/24 --interface=eth0
```

Use `wlan0` instead of `eth0` if the Pi is on Wi-Fi, and `192.168.0.0/24` if your addresses start with `192.168.0.`. Save.
Devices show up after the first scan (a few minutes). To be alerted about new devices, turn on one of the notification methods in Settings (email, ntfy, Apprise and others).

### Samba (network folder)
- **Windows:** in File Explorer's address bar type `\\PI_IP\Media`, log in with `SAMBA_USER` / `SAMBA_PASSWORD`, and tick *Remember my credentials*. Tip: right-click the folder → *Map network drive* to give it a drive letter.
- **Mac:** Finder → *Go → Connect to Server* → `smb://PI_IP/Media`.

The Pi won't show up by itself under *Network* in Windows, so type the address.

## Step 6 – Connect the dashboard tiles

The Pi-hole tile works already. For the others, copy these keys:

| App | Where to find it |
|---|---|
| Tautulli | *Settings → Web Interface → API* → copy the **API key** (click *Generate* if it's empty, then *Save*). |
| Portainer | User menu (top right) → *My account* → *Access tokens* → *Add access token* → copy (starts with `ptr_`). Then click your environment and look at the address bar: `.../#!/3/docker/dashboard` means the ID is **3**. |
| NetAlertX | *Settings*, filter `API_TOKEN`, copy the value (starts with `t_`). |
| Uptime Kuma | Nothing to copy. It just needs the status page with slug `home` from step 5. |

Put them at the bottom of `.env` (`nano .env`), save, and run:

```bash
docker compose up -d
```

Only Homepage restarts. Reload the dashboard and the tiles show live numbers.

## Step 7 – Turn on ad-blocking for the whole house

**1. Make the Pi itself use a normal DNS server**, so it never depends on its own Pi-hole (if Pi-hole is ever down, the Pi can still reach the internet to fix it):

```bash
nmcli -t -f NAME,DEVICE connection show --active
```

Find the line ending in `:eth0` (cable) or `:wlan0` (Wi-Fi) and take the name before the `:` (for example `Wired connection 1` or `preconfigured`). Use it here:

```bash
sudo nmcli connection modify "Wired connection 1" ipv4.ignore-auto-dns yes ipv4.dns "1.1.1.1 9.9.9.9"
sudo reboot
```

(If `nmcli` isn't found, skip this part.) All apps start again by themselves after the reboot.

**2. Point your router at Pi-hole.** In the router's *DHCP* / *LAN* settings, set the **DNS server** to your `PI_IP` and remove any second DNS server. Otherwise devices sometimes skip Pi-hole. Save.

**3. Reconnect your devices** (turn Wi-Fi off and on) or wait a few hours. The Pi-hole dashboard will start counting queries.

**Router won't let you change DNS?** Many ISP routers don't. You can set the DNS by hand on your main devices (Wi-Fi settings → DNS → `PI_IP`), or Pi-hole can take over handing out addresses from the router. That needs a small change to this setup, so ask me.

---

## Everyday use (run inside `~/homeserver`)

| What | Command |
|---|---|
| See what's running | `docker compose ps` |
| Update all apps (about once a month) | `docker compose pull && docker compose up -d && docker image prune -f` |
| Read one app's log | `docker compose logs -f --tail 50 pihole` (Ctrl+C to exit) |
| Restart one app | `docker compose restart tautulli` |

⚠️ Don't stop Pi-hole to "turn off" ad-blocking. Devices that use it would lose the internet. Use **Disable blocking** in the Pi-hole admin page instead.

## Backup

Everything lives in `~/homeserver` (NetAlertX's device list is in a Docker volume, but it rebuilds itself). To make a backup file:

```bash
cd ~ && sudo tar czf homeserver-backup-$(date +%F).tar.gz homeserver
```

Copy it to your computer or the network share. It contains your passwords, so keep it private.

## If something doesn't work

- **Dashboard says "Host validation failed"**: you opened it with a different address than `PI_IP` (e.g. `raspberrypi.local:3000`). Add that address to `HOMEPAGE_ALLOWED_HOSTS` in `docker-compose.yml` (comma-separated, no spaces), then `docker compose up -d`.
- **A tile says "API Error"**: the key in `.env` is missing or wrong, or you didn't run `docker compose up -d` after editing.
- **Ads still appear on some devices**:
  - The browser may use its own *Secure DNS / DNS over HTTPS*. Turn that off in the browser's privacy settings.
  - The router may also hand out its own IPv6 DNS. Look for an IPv6 DNS setting in the router.
- **NetAlertX finds no devices**: check `SCAN_SUBNETS`. The interface (`eth0` / `wlan0`) and the network must match the Pi.
- **The network share is empty after a reboot**: your drive is probably mounted only after you log in, so the apps started before it. Mount it from `/etc/fstab` instead (ask me if you need help), then `docker compose restart samba homepage`.
- **CPU temperature stays empty on the dashboard**: some setups don't expose it to containers. It's harmless.
- **"Permission denied" when editing files in `homepage/config`**: use `sudo nano`.
- **An app keeps restarting**: `docker compose logs --tail 100 APPNAME` usually says why.
