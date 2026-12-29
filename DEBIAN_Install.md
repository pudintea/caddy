# Cara Install CADDY di Debian, praktik saya di debian 13
## Tambahkan repository resmi Caddy
```
sudo apt update

sudo apt install -y \
  debian-keyring \
  debian-archive-keyring \
  apt-transport-https \
  curl \
  gnupg
```
Tambahkan GPG key resmi:
```
curl -1sLf \
'https://dl.cloudsmith.io/public/caddy/stable/gpg.key' \
| sudo gpg --dearmor \
-o /usr/share/keyrings/caddy-stable-archive-keyring.gpg
```
Tambahkan repository Caddy:
```
curl -1sLf \
'https://dl.cloudsmith.io/public/caddy/stable/debian.deb.txt' \
| sudo tee /etc/apt/sources.list.d/caddy-stable.list
```
Atur permission:
```
sudo chmod o+r \
/usr/share/keyrings/caddy-stable-archive-keyring.gpg

sudo chmod o+r \
/etc/apt/sources.list.d/caddy-stable.list
```
Install:
```
sudo apt update && sudo apt install -y caddy
```
Verifikasi instalasi, Cek versi:
```
caddy version
```
Cek service:
```
sudo systemctl status caddy
```
Pastikan service aktif:
```
sudo systemctl enable caddy
```
```
sudo systemctl start caddy
```
Caddy secara otomatis menggunakan systemd service bernama caddy ketika diinstal melalui paket resmi.

Lokasi konfigurasi default:
```
/etc/caddy/Caddyfile
```
Lokasi penyimpanan data dan sertifikat:
```
/var/lib/caddy/
```
Jangan menghapus direktori data Caddy karena di sana terdapat data penting, termasuk material sertifikat dan informasi ACME.

## Persiapkan firewall dan DNS
Sebelum mengaktifkan reverse proxy, pastikan:

Firewall server membuka:
```
Port
80
TCP
HTTP 
443
TCP
HTTPS

443
UDP
HTTP/3
```
Contoh jika menggunakan UFW:
```
sudo ufw allow 80/tcp && sudo ufw allow 443/tcp && sudo ufw allow 443/udp
```
Pastikan juga firewall dari provider VPS membuka port yang sama.

## Pengelolaan domain dan subdomain
Praktik terbaik untuk mengelola subdomain banyak adalah
```
/etc/caddy/
│
├── Caddyfile
│
└── sites/
    ├── production/
    │   ├── app1.caddy
    │   ├── app2.caddy
    │   └── api.caddy
    │
    ├── staging/
    │   ├── test1.caddy
    │   └── test2.caddy
    │
    └── infrastructure/
        ├── grafana.caddy
        ├── prometheus.caddy
        └── uptime.caddy
```
Konfigurasi utama
```
sudo nano /etc/caddy/Caddyfile
```
Masukan
```
{
    email admin@domainku.com
}

import /etc/caddy/sites/production/*.caddy
import /etc/caddy/sites/staging/*.caddy
import /etc/caddy/sites/infrastructure/*.caddy
```
- Email tersebut digunakan untuk proses pengelolaan sertifikat.
- Perintah import memungkinkan Caddy membaca seluruh file konfigurasi dalam direktori sites.
- Ini adalah fitur resmi Caddy, bukan trik tambahan

## Contoh Konfigurasi
Buat konfigurasi pertama:
```
sudo nano /etc/caddy/sites/production/app1.caddy
```
Masukan
```
app1.domainku.com {
    reverse_proxy 127.0.0.1:3000
}
```
## Cara menerapkan konfigurasi
Setiap selesai melakukan perubahan, jangan langsung reload tanpa memvalidasi konfigurasi.
Validasi terlebih dahulu:
```
sudo caddy validate \
--config /etc/caddy/Caddyfile \
--adapter caddyfile
```
Jika tidak ada error, reload:
```
sudo systemctl reload caddy
```
Periksa status:
```
sudo systemctl status caddy
```
Periksa log:
```
sudo journalctl -u caddy -f
```
Ketika sudah ada perubahan
```
sudo caddy fmt --overwrite /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

Gunakan localhost untuk backend
Jika backend berada di server yang sama, utamakan:
```
reverse_proxy 127.0.0.1:3000
```

## Buat Backup
Buat backup konfigurasi
Sebelum melakukan perubahan besar:
```
sudo tar -czf \
/root/caddy-backup-$(date +%F-%H%M).tar.gz \
/etc/caddy
```
Sebaiknya backup juga direktori data Caddy secara terjadwal dengan prosedur yang memperhatikan konsistensi data sertifikat.

## Cloudflare Real IP di Caddy
Gunakan trusted_proxies pada global options. Caddy akan mempercayai header CF-Connecting-IP hanya jika request berasal dari IP Cloudflare yang tepercaya.
```
nano /etc/caddy/Caddyfile
```
Masukan :
```
{
    servers {
        trusted_proxies static \
            173.245.48.0/20 \
            103.21.244.0/22 \
            103.22.200.0/22 \
            103.31.4.0/22 \
            141.101.64.0/18 \
            108.162.192.0/18 \
            190.93.240.0/20 \
            188.114.96.0/20 \
            197.234.240.0/22 \
            198.41.128.0/17 \
            162.158.0.0/15 \
            104.16.0.0/13 \
            104.24.0.0/14 \
            172.64.0.0/13 \
            131.0.72.0/22 \
            2400:cb00::/32 \
            2606:4700::/32 \
            2803:f800::/32 \
            2405:b500::/32 \
            2405:8100::/32 \
            2a06:98c0::/29 \
            2c0f:f248::/32

        client_ip_headers CF-Connecting-IP
    }
}
```

## Versi konfigurasi Caddy yang saya rekomendasikan untuk Wordpress
Untuk app1.caddy, saya akan menggunakan versi berikut sebagai baseline:
```
app1.domainku.com {
    # Jika menggunakan cloudflare tls/ssl
    tls /etc/cloudflare/app1.pem /etc/cloudflare/app1.key

    # Security headers
    header {
        X-Content-Type-Options nosniff
        X-Frame-Options SAMEORIGIN
        Referrer-Policy strict-origin-when-cross-origin
        -Server
    }

    # Blokir file sensitif
    @sensitive path_regexp sensitive (?i)(^|/)(\.git|\.env|\.htaccess|\.user\.ini)(/|$)
    respond @sensitive 404

    # Blokir wp-config
    @wpconfig path /wp-config.php /wp-config-sample.php
    respond @wpconfig 404

    # Blokir XML-RPC
    @xmlrpc path /xmlrpc.php
    respond @xmlrpc 404

    # Blokir PHP pada uploads
    @uploadphp path_regexp uploadphp (?i)^/wp-content/uploads/.*\.php(?:/.*)?$
    respond @uploadphp 404

    # Reverse proxy
    reverse_proxy 127.0.0.1:8080
    
    # Simpan Log
    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```
Tanpa menggunakan SSL Cloudflare
```
app1.domainku.com {

    # Security headers
    header {
        X-Content-Type-Options nosniff
        X-Frame-Options SAMEORIGIN
        Referrer-Policy strict-origin-when-cross-origin
        -Server
    }

    # Blokir file sensitif
    @sensitive path_regexp sensitive (?i)(^|/)(\.git|\.env|\.htaccess|\.user\.ini)(/|$)
    respond @sensitive 404

    # Blokir wp-config
    @wpconfig path /wp-config.php /wp-config-sample.php
    respond @wpconfig 404

    # Blokir XML-RPC
    @xmlrpc path /xmlrpc.php
    respond @xmlrpc 404

    # Blokir PHP di uploads
    @uploadphp path_regexp uploadphp (?i)^/wp-content/uploads/.*\.php(?:/.*)?$
    respond @uploadphp 404

    # Reverse proxy
    reverse_proxy 127.0.0.1:8080

    # Simpan Log
    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```
Untuk domain root dan domain www
```

www.pudin.eu.org, pudin.eu.org {

    # Security headers
    header {
        X-Content-Type-Options nosniff
        X-Frame-Options SAMEORIGIN
        Referrer-Policy strict-origin-when-cross-origin
        -Server
    }

    # Blokir file sensitif
    @sensitive path_regexp sensitive (?i)(^|/)(\.git|\.env|\.htaccess|\.user\.ini)(/|$)
    respond @sensitive 404

    # Blokir wp-config
    @wpconfig path /wp-config.php /wp-config-sample.php
    respond @wpconfig 404

    # Blokir XML-RPC
    @xmlrpc path /xmlrpc.php
    respond @xmlrpc 404

    # Blokir PHP di uploads
    @uploadphp path_regexp uploadphp (?i)^/wp-content/uploads/.*\.php(?:/.*)?$
    respond @uploadphp 404

    # Reverse proxy
    reverse_proxy 127.0.0.1:8080

    # Simpan Log
    log {
        output file /var/log/caddy/access.log
        format json
    }
}
```
Setelah menyimpan konfigurasi, jalankan:
```
# Validasi konfigurasi
sudo caddy fmt --overwrite /etc/caddy/Caddyfile && caddy validate --config /etc/caddy/Caddyfile

# Reload Caddy
sudo systemctl reload caddy

# Periksa status
sudo systemctl status caddy
```
## Atur permission sertifikat Cloudflare
Ini penting karena file .key adalah private key.
Pastikan Caddy bisa membaca file sertifikat dan key, tetapi user lain tidak bisa membacanya.

Cek user service Caddy:
```
systemctl show caddy -p User -p Group
```
Biasanya hasilnya menggunakan user caddy.

Atur permission:
```
sudo chown root:caddy /etc/cloudflare
sudo chmod 750 /etc/cloudflare

sudo chown root:caddy /etc/cloudflare/app1.pem
sudo chown root:caddy /etc/cloudflare/app1.key

sudo chmod 640 /etc/cloudflare/app1.pem
sudo chmod 640 /etc/cloudflare/app1.key
```
Pastikan Caddy bisa membaca file tersebut:
```
sudo -u caddy test -r /etc/cloudflare/app1.key \
  && echo "Private key readable"
  ```
Jangan pernah memberikan permission 777 pada private key.
```
Catatan Cloudflare: Jika sertifikat tersebut adalah Cloudflare Origin CA, pastikan DNS record menggunakan proxy Cloudflare (awan oranye), lalu pilih mode SSL/TLS Full (strict). Sertifikat Origin CA memang ditujukan untuk koneksi Cloudflare ke origin, bukan untuk dipercaya langsung oleh browser ketika Cloudflare dilewati
```
## Pengujian konfigurasi
Setelah semua konfigurasi selesai:
```
sudo caddy validate \
  --config /etc/caddy/Caddyfile \
  --adapter caddyfile
  ```
Kemudian:
```
sudo systemctl reload caddy
```
Tes sertifikat:
```
openssl s_client \
  -connect 127.0.0.1:443 \
  -servername app1.domainku.com
  ```
Tes proteksi uploads:
```
curl -I https://app1.domainku.com/wp-content/uploads/test.php
```
### Pudin Saepudin
