# Konfigurasi Caddy untuk Wrodpress yang saya gunakan.
## Struktur Folder
Berikut adalah struktir Folder yang saya gunakan,
```
/etc/caddy/
│
├── Caddyfile
│
└── sites/
    ├── sekolah/
    │   ├── tk.caddy
    │   ├── sd.caddy
    │   └── smp.caddy
    │
    └── kantor/
        ├── grafana.caddy
        ├── prometheus.caddy
        └── uptime.caddy
```
## Konfigurasi Caddyfile
Buka file nya
```
sudo nano /etc/caddy/Caddyfile
```
Berikut Konfigurasinya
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

{
    email admin2@gmail.com
}

# Logging terpusat untuk seluruh subdomain
(domain-logs) {
    log {
        output file /var/log/caddy/access.log
        format json
    }
}

import /etc/caddy/sites/sekolah/*.caddy
import /etc/caddy/sites/kantor/*.caddy

```
Keterangan
- Gunakan trusted_proxies pada global options. Caddy akan mempercayai header CF-Connecting-IP hanya jika request berasal dari IP Cloudflare yang tepercaya.

## Konfigurasi salah satu domian, misal domain sekolah
```
sudo nano /etc/caddy/sites/sekolah/tk.caddy
```
Isi Konfigurasinya :
```

www.tk.sch.id, tk.sch.id {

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
    import domain-logs
}
```
Jadi, semua subdomain yang menggunakan import domain-logs akan masuk ke file yang sama:
```
/var/log/caddy/access.log
```

## Buat direktori log dan atur permission
```
sudo mkdir -p /var/log/caddy && sudo chown caddy:caddy /var/log/caddy && sudo chmod 750 /var/log/caddy
```

## Validasi konfigurasi
```
sudo caddy fmt --overwrite /etc/caddy/Caddyfile && sudo caddy validate --config /etc/caddy/Caddyfile && sudo systemctl reload caddy
```

## Periksa log:
```
sudo tail -f /var/log/caddy/access.log
```
Untuk melihat IP pengunjung saja:
```
sudo tail -f /var/log/caddy/access.log | jq -r '.request.client_ip'
```
Untuk melihat IP dan domain:
```
sudo tail -f /var/log/caddy/access.log | jq -r '[.request.client_ip, .request.host, .status] | @tsv'
```

## Satu hal yang perlu diperhatikan untuk Banyak subdomain yang dikelola
Saya menyarankan menggunakan logrotate agar file log tidak terus membesar.
Buat:
```
nano /etc/logrotate.d/caddy-access
```
```
/var/log/caddy/access.log {
    daily
    rotate 14
    compress
    delaycompress
    missingok
    notifempty
    create 0640 caddy caddy
}
```
Jalankan pengujian:
```
sudo logrotate -d /etc/logrotate.d/caddy-access
```

