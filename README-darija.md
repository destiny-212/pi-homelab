# السيرفر ديالك على Raspberry Pi 4

هاد الستاك فيه: **VPN** (Tailscale)، **DNS** (Pi-hole)، **Server** (n8n + Uptime Kuma + Homepage)، و **Cloud** (Nextcloud).

---

## 0. قبل ما تبدا

- الـ IP ديال الباي خاصو يبقى ثابت. من الراوتر، دير **DHCP reservation** للباي، ولا حط IP ثابت.
- بدل كل `BADLO_HADA` ف الملف `docker-compose.yml` بكلمة سر قوية ديالك.

## 1. Docker

```bash
curl -fsSL https://get.docker.com | sh
sudo usermod -aG docker $USER
```

دوز خروج و دخول (ولا `newgrp docker`) باش تخدم بلا `sudo`.

## 2. الملفات

```bash
sudo mkdir -p /opt/homelab
sudo chown $USER:$USER /opt/homelab
cd /opt/homelab
```

حط `docker-compose.yml` ف `/opt/homelab` (ب scp ولا nano)، من بعد:

```bash
mkdir -p pihole homepage
docker compose up -d
```

## 3. Tailscale (VPN)

كيتركب على النظام ديال الباي، ماشي ف Docker:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
sudo tailscale up --advertise-routes=192.168.1.0/24 --accept-dns=false
```

من بعد حل [login.tailscale.com](https://login.tailscale.com/admin/machines)، دخل للباي و **Approve** الـ subnet route. دابا من التيليفون ولا اللابتوب، ف أي بلاصة ف العالم، كتوصل لـ `192.168.1.x` ديال الدار.

> بدل `192.168.1.0/24` بالشبكة ديالك إلا كانت مختلفة.

## 4. الروابط

| الخدمة | الرابط |
|---|---|
| Homepage (الداشبورد) | `http://IP-DIAL-PI:3000` |
| n8n | `http://IP-DIAL-PI:5678` |
| Uptime Kuma | `http://IP-DIAL-PI:3001` |
| Pi-hole | `http://IP-DIAL-PI:8081/admin` |
| Nextcloud | `http://IP-DIAL-PI:8080` |

## 5. Pi-hole ك DNS ديال الدار

من الراوتر: حط **IP ديال الباي** ك DNS الوحيد ف الـ DHCP. من بعد دوز restart للراوتر ولا للديڤايسات باش ياخدو الـ DNS الجديد.

## 6. Nextcloud

منين تدخل اللولة، كتعطيك اسم مستخدم `admin` و كلمة السر لي حطيتي. الـ trusted domain خاصها تكون الـ IP ديال الباي — إلا بدلتيها، زيدها ف `config/config.php`.

---

## الترتيب لي كننصح بيه

1. Docker
2. Pi-hole + Tailscale → عندك DNS نظيف و دخول من برا
3. n8n + الـ workflow ديال البريف
4. Uptime Kuma → راقب السيرفرات ديالك
5. Homepage → كلشي ف صفحة وحدة
6. Nextcloud آخر واحد، حيت هو لي كياكل الرام

## إلا شي حاجة ما بغاتش تطلع

```bash
docker compose ps
docker compose logs -f pihole
```

صيفط ليا اللي كتشوف و نصلحو.
