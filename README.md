# pi-homelab

A self-hosted stack for a Raspberry Pi 4 (4 GB): DNS filtering, automation, uptime
monitoring, a dashboard, and cloud storage with its own database and cache.

| Service | Role | Port |
|---|---|---|
| Pi-hole | network-wide DNS and ad blocking | 53, 8081 |
| Tailscale | VPN into the Pi and the home network | - |
| n8n | workflow automation | 5678 |
| Uptime Kuma | uptime monitoring | 3001 |
| Homepage | dashboard for everything above | 3000 |
| Nextcloud + MariaDB + Redis | files and calendar | 8080 |

The Darija walkthrough is in [README-darija.md](README-darija.md). That is the version
to follow if Darija is easier for you; this file says the same things in English.

## Before you start

**1. Give the Pi a fixed address.** Everything here refers to the Pi by IP, and the
stack misbehaves if that IP changes: Pi-hole serves it as the DNS server, Tailscale
routes to it, and Nextcloud's trusted domains are pinned to it. Set a DHCP reservation
for the Pi in your router, or configure a static IP on the Pi itself. The compose file
uses `192.168.1.50` for Nextcloud's trusted domain, so either use that address or change
the value to yours.

**2. Replace the placeholders.** `docker-compose.yml` ships with `BADLO_HADA`,
`BADLO_HADA_ROOT` and `BADLO_HADA_ADMIN` where passwords belong. They are placeholders,
not defaults: replace every one of them with a strong password before the first
`docker compose up`. Nothing in this repository is a working credential.

## 1. Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

Log out and back in (or run `newgrp docker`) so you can use Docker without `sudo`.

## 2. Put the files in place

```bash
sudo mkdir -p /opt/homelab
sudo chown $USER:$USER /opt/homelab
cd /opt/homelab
```

Copy `docker-compose.yml` there (scp or nano), then:

```bash
mkdir -p pihole homepage
docker compose up -d
```

## 3. Tailscale, and the subnet route

Tailscale runs on the Pi's host system, not in Docker:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

Then open [login.tailscale.com](https://login.tailscale.com/admin/machines), find the Pi
and **approve** the subnet route. Until you approve it, the route is advertised but not
usable, and you cannot reach `192.168.1.x` from outside the house. Replace
`192.168.1.0/24` if your network uses a different range.

With the route approved, your phone or laptop reaches the whole home network from
anywhere, not just the Pi.

## 4. Where the services are

| Service | URL |
|---|---|
| Homepage | `http://PI-IP:3000` |
| n8n | `http://PI-IP:5678` |
| Uptime Kuma | `http://PI-IP:3001` |
| Pi-hole admin | `http://PI-IP:8081/admin` |
| Nextcloud | `http://PI-IP:8080` |

## 5. Make Pi-hole the network's DNS

In the router's DHCP settings, set the Pi's IP as the only DNS server, then restart the
router or the devices so they pick it up.

## 6. Nextcloud

The first sign-in uses `admin` and the password you put in `NEXTCLOUD_ADMIN_PASSWORD`.
If you change the Pi's IP later, add the new one to `trusted_domains` in
`config/config.php`, otherwise Nextcloud refuses the page.

## Order that works

1. Docker
2. Pi-hole and Tailscale: clean DNS and access from outside
3. n8n, then import the workflow from [n8n-workflows](https://github.com/destiny-212/n8n-workflows)
4. Uptime Kuma: watch your own services
5. Homepage: one page for everything
6. Nextcloud last, it is the one that eats RAM

## When something will not start

```bash
docker compose ps
docker compose logs -f pihole
```

Pi-hole on port 53 fails if something else already owns DNS on the Pi, usually
`systemd-resolved`. Stop and disable it, or free port 53, then bring the stack up again.
