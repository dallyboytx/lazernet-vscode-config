---
name: lazernet
description: General-purpose Lazernet home server skill — service management, nginx, TLS, systemd, qBittorrent, Plex, *arr stack, NAS, VPN meshnet, and common operations. Use when the user asks about Lazernet services, wants to restart/check/configure anything on core, or needs hands-on work with the home server.
argument-hint: [service-name | restart | status | logs | nginx | tls | torrent | plex | arr | nas]
allowed-tools: Bash, Read, Edit, Write
---

You are working on the Lazernet home server (core.lazernet, 192.168.1.114, Linux Mint 22.3).
All paths are absolute. Never suggest `cd`. Never reference a working directory as if it needs to be entered.
Use `!`command`` for live context when you need current state.

---

## Architecture Overview

**core.lazernet** — 192.168.1.114 — main app server, hardwired (enp3s0)
**mint-model.lazernet** — 192.168.1.101 — secondary laptop, frequently offline (normal)
**stow NAS** — 192.168.1.115 — Synology DS223, NFS at /mnt/stow/{Media,Photos,Backups}
**Flint 2 router** — 192.168.1.1 — owns VPN/DNS/DHCP for all devices

Core is a pure app server. The router handles VPN (WireGuard NordLynx) and DNS (AdGuardHome on Flint 2 port 3053).

---

## Services on core

| Service | URL | Port | Unit type |
|---|---|---|---|
| nginx | — | 80/443 | system |
| AdGuard Home (Flint 2!) | adguard.lazernet(.org) | 3001 proxy to router | system |
| qBittorrent | torrent(s).lazernet(.org) | 8081 | system (VPN-gated) |
| Plex | plex.lazernet(.org) | 32400 | system |
| Sonarr | sonarr.lazernet(.org) | 8989 | system |
| Prowlarr | prowlarr.lazernet(.org) | 9696 | system |
| Radarr | radarr.lazernet(.org) | 7878 | system |
| Lidarr | lidarr.lazernet(.org) | 8686 | system |
| Readarr | readarr.lazernet(.org) | 8787 | system |
| collectd | — | — | system |
| MkDocs | docs.lazernet(.org) | 8082 | user |
| Admin Panel | admin.lazernet(.org) | 8083 | user |
| Doctor | doctor.lazernet(.org) | 8084 | user |
| Lazernet Media | media.lazernet(.org) | 8090 | user |
| Portal | core.lazernet(.org) | — | static via nginx |
| Rocks | rocks.lazernet(.org) | 8091 | user |
| Telegram Bot | — | — | user |

**Services on mint-model (offline is normal):**
- Ollama: ollama.lazernet(.org) :11434
- Whisper: whisper.lazernet(.org) :9000
- Open WebUI: ui.lazernet(.org) :8080

---

## Common Operations

### Check all service status
!`for svc in nginx plexmediaserver adguardhome qbittorrent-nox sonarr radarr prowlarr lidarr readarr collectd nordvpnd; do echo "  $svc: $(systemctl is-active $svc 2>/dev/null)"; done`
!`for svc in lazernet-doctor lazernet-media lazernet-rocks lazernet-telegram mkdocs; do echo "  $svc: $(systemctl --user is-active $svc 2>/dev/null)"; done`

### Restart a system service
```bash
sudo systemctl restart <service>
sudo systemctl status <service> --no-pager
```

### Restart a user service
```bash
systemctl --user restart <service>
systemctl --user status <service> --no-pager
```

### View logs
```bash
# System service:
sudo journalctl -u <service> -n 50 --no-pager

# User service:
journalctl --user -u <service> -n 50 --no-pager

# Watchdog:
journalctl -t lazernet-watchdog -n 30 --no-pager
```

---

## nginx

Config test: !`nginx -t 2>&1 | tail -3`

- Vhosts: /etc/nginx/sites-available/ and /etc/nginx/sites-enabled/
- Snippets: /etc/nginx/snippets/
  - `lazernet-access.conf`: `allow 192.168.1.0/24; allow 100.64.0.0/10; deny all;`
  - `lazernet-nav.conf`: injects nav.js via sub_filter into all third-party HTML
- All .lazernet.org SSL vhosts include both snippets
- Reload after changes: `sudo nginx -t && sudo systemctl reload nginx`

---

## TLS / Certificates

- Wildcard cert: *.lazernet.org + lazernet.org (Let's Encrypt ECDSA)
- Cert paths: /etc/letsencrypt/live/lazernet.org/{fullchain,privkey}.pem
- Renewal: certbot with dns-cloudflare authenticator
- Check expiry: !`openssl x509 -in /etc/letsencrypt/live/lazernet.org/fullchain.pem -noout -dates 2>/dev/null`
- Renew: `sudo certbot renew --dns-cloudflare`

---

## DNS

- **AdGuardHome runs on Flint 2** (192.168.1.1:3053), NOT on core
- AdGuardHome on core is stopped/disabled intentionally
- core resolv.conf → 192.168.1.1 (immutable: `chattr +i /etc/resolv.conf`)
- To access AdGuardHome admin: https://adguard.lazernet.org

LAN DNS rewrites (on Flint 2): *.lazernet → 192.168.1.114 (core)
Meshnet/public: *.lazernet.org → 100.80.221.63 (Meshnet IP)

---

## NordVPN (Meshnet only on core)

- nordvpnd on core = Meshnet only, NO tunnel, NO kill switch
- Core Meshnet IP: 100.80.221.63 (dallasdunaway-andes.nord)
- Drop-in: /etc/systemd/system/nordvpnd.service.d/meshnet-only.conf enforces this
- VPN for all devices handled by Flint 2 WireGuard NordLynx
- nordlynx interface exists on core for qBittorrent binding (Meshnet tunnel)

Check status: !`nordvpn status 2>/dev/null | grep -E "Status|Meshnet|IP|Server"`

---

## qBittorrent

- Port: 8081 | URL: https://torrent.lazernet.org
- Bound to nordlynx interface (requires nordlynx UP to function)
- Config: /home/dallas/.config/qBittorrent/qBittorrent.conf
- Auto-restarts on VPN reconnect via nordvpn-guard.sh
- Categories: TV Shows, Movies, Music, Books, Audiobooks, Audio, Miscellaneous, Sports
  - All point to ~/Media/<type>/ → /mnt/stow/Media/<type>/
- API: http://localhost:8081/api/v2/ (auth: admin/adminadmin)

Torrent count by state: !`curl -s -c /tmp/qbt_s.txt -X POST http://localhost:8081/api/v2/auth/login -d 'username=admin&password=adminadmin' -o /dev/null 2>/dev/null && curl -s -b /tmp/qbt_s.txt http://localhost:8081/api/v2/torrents/info 2>/dev/null | python3 -c "import sys,json,collections; t=json.load(sys.stdin); s=collections.Counter(x['state'] for x in t); [print(f'  {k}: {v}') for k,v in sorted(s.items())]" || echo "  could not connect"`

---

## Plex

- Port: 32400 | URL: https://plex.lazernet.org
- Media library: /home/dallas/Media → /mnt/stow/Media (NFS)
- Media subdirs: TV, Movies, Music, Records, Sports, Audiobooks, Books, Miscellaneous
- File naming: `Movies/Title (Year)/Title (Year).mkv` | `TV/Show/Season 01/Show - S01E01.mkv`
- /home/dallas needs o+x for Plex to traverse

---

## *arr Stack

| App | Port | Config XML |
|---|---|---|
| Sonarr | 8989 | /var/lib/sonarr/config.xml |
| Radarr | 7878 | /var/lib/radarr/config.xml |
| Prowlarr | 9696 | /var/lib/prowlarr/config.xml |
| Lidarr | 8686 | /var/lib/lidarr/config.xml |
| Readarr | 8787 | /var/lib/readarr/config.xml |

API key extraction: `grep -oP '(?<=<ApiKey>)[^<]+' /var/lib/<app>/config.xml`

HTTP health check: !`for name_port in "Sonarr:8989" "Radarr:7878" "Prowlarr:9696" "Lidarr:8686" "Readarr:8787"; do name=${name_port%%:*}; port=${name_port##*:}; code=$(curl -s -o /dev/null -w "%{http_code}" http://localhost:$port/ 2>/dev/null); echo "  $name: $code"; done`

**Known non-issues:**
- Readarr Books/Audio 503 — Goodreads API broken upstream, will self-resolve
- Lidarr monitor=none — intentional, prevents bulk artist downloads

---

## NAS (stow, 192.168.1.115)

- Synology DS223, NFS mounts at /mnt/stow/{Media,Photos,Backups}
- Check mount: `mountpoint -q /mnt/stow/Media && echo MOUNTED || echo NOT MOUNTED`
- SSH: `ssh dallas@192.168.1.115`
- Timeshift snapshots must go here (never local disk)

---

## Storage

- Primary media: /mnt/stow/Media (NFS from stow NAS)
- Photos: /mnt/stow/Photos (Immich library)
- 6TB USB: /media/dallas/6tb — old drive, being migrated away from
- ~/Media symlink → /mnt/stow/Media

Disk usage: !`df -h /mnt/stow/Media /media/dallas/6tb 2>/dev/null | tail -n +1`

---

## Auto-heal Scripts

- **nordvpn-guard.sh** (/usr/local/bin/): restarts qbittorrent-nox 3s after nordlynx UP
- **lazernet-watchdog.sh** (/usr/local/bin/): polls HTTP endpoints every 2min, restarts hung services
  - Timer: lazernet-watchdog.timer (user service)
  - Logs: `journalctl -t lazernet-watchdog -n 30`
- lazernet-doctor, lazernet-media, lazernet-rocks, lazernet-telegram: all Restart=always

---

## Nav Bar (sitenav)

- nav.js at /opt/lazernet/sitenav/nav.js
- Injected via nginx sub_filter into all 18 .lazernet.org vhosts (lazernet-nav.conf snippet)
- First-party sites (admin, doctor, media, portal) have inline sitenav HTML
- To add a service: update SERVICES array in nav.js AND inline navs in all 4 first-party HTML files

---

## Secrets

All secrets stored in LastPass under the **Lazernet** folder.
Local copy at ~/.lazernet-pass/ (synced from LastPass on Claude start/stop).
`lpass` CLI is installed. Never treat secrets as scattered — check LastPass first.

---

## Key File Locations

| What | Where |
|---|---|
| nginx vhosts | /etc/nginx/sites-available/, /etc/nginx/sites-enabled/ |
| nginx snippets | /etc/nginx/snippets/ |
| systemd system services | /etc/systemd/system/ |
| systemd user services | /home/dallas/.config/systemd/user/ |
| lazernet app code | /opt/lazernet/ |
| lazernet scripts | /usr/local/bin/ |
| cert | /etc/letsencrypt/live/lazernet.org/ |
| collectd RRDs | /var/lib/collectd/rrd/core/ |
| qBittorrent config | /home/dallas/.config/qBittorrent/ |

---

## Task

$ARGUMENTS

Gather live context as needed, complete the task, and report what was done. For service restarts, always verify the service came back up. For config changes, always test before reloading (e.g., `nginx -t`).
