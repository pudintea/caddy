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
    email admin2@gmail.com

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

# Logging terpusat
(domain-logs) {
    log {
        output file /var/log/caddy/access.log
        format json
    }
}

# Import seluruh konfigurasi subdomain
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

## Instalasi Fail2ban
```
sudo apt update
sudo apt install fail2ban jq -y
```
Pastikan Caddy sudah membuat log:
```
sudo ls -lh /var/log/caddy/access.log
```
Contoh isi log Caddy yang akan kita proses:
```
{
  "request": {
    "client_ip": "114.xxx.xxx.xxx",
    "host": "example.com",
    "uri": "/login"
  },
  "status": 401
}
```
Fail2ban akan mengambil IP dari request.client_ip, bukan request.remote_ip.

### Buat filter Caddy
Buat file:
```
/etc/fail2ban/filter.d/caddy-auth.conf
```
Masukan
```
[Definition]
failregex = ^.*"client_ip":"<HOST>".*"status":(?:401|403)\b.*$
ignoreregex =
```
Filter ini mendeteksi:
- HTTP 401: Unauthorized.
- HTTP 403: Forbidden.

Saya sengaja tidak memasukkan HTTP 404 karena banyak request 404 yang normal, misalnya pengguna membuka URL yang sudah tidak tersedia.

### Buat konfigurasi jail
Buat file:
```
/etc/fail2ban/jail.d/caddy.local
```
masukan :
```
[caddy-auth]
enabled = true

filter = caddy-auth
logpath = /var/log/caddy/access.log

backend = polling

port = http,https
protocol = tcp

findtime = 10m
maxretry = 10
bantime = 1h

usedns = no
```
Artinya:


4. Konfigurasi logrotate
Untuk setup ini saya merekomendasikan copytruncate.

Alasannya: Caddy dapat terus menulis ke file log yang sama tanpa perlu membuka ulang file setelah rotasi eksternal.
Buat:
```
/etc/logrotate.d/caddy-access
```
Masukan
```
/var/log/caddy/access.log {
    daily
    rotate 14
    missingok
    notifempty
    compress
    delaycompress
    copytruncate
    su caddy caddy
}
```
Penjelasan:
- daily: rotasi setiap hari.
- rotate 14: simpan 14 arsip.
- compress: kompres arsip.
- delaycompress: kompres pada rotasi berikutnya.
- copytruncate: salin log lama lalu kosongkan file aktif tanpa mengganti inode.
- Dengan kombinasi backend = polling dan copytruncate, Fail2ban tetap memantau file aktif setelah rotasi.
- Perlu diketahui, copytruncate memiliki kemungkinan kehilangan sedikit baris log jika ada penulisan tepat ketika proses penyalinan berlangsung. Untuk access log, ini biasanya merupakan kompromi yang dapat diterima.

5. PENTING: Cloudflare mengubah cara melakukan ban
Ada satu hal yang sangat penting untuk server kamu.

Perlu diperhatikan
Karena semua subdomain menggunakan Cloudflare Proxy, koneksi TCP yang sampai ke VPS berasal dari IP edge Cloudflare.
Contohnya:
```
Pengunjung:       114.xxx.xxx.xxx
                       |
                       v
Cloudflare Edge:  172.64.xxx.xxx
                       |
                       v
Caddy VPS:        menerima koneksi dari Cloudflare
Caddy bisa mengetahui IP pengunjung asli melalui CF-Connecting-IP.
```
Namun, jika Fail2ban menggunakan firewall VPS seperti iptables atau nftables untuk memblokir 114.xxx.xxx.xxx, pemblokiran tersebut tidak otomatis menghentikan pengunjung. Paket yang sampai ke VPS berasal dari IP Cloudflare.
Solusi yang tepat: Fail2ban harus mengirimkan IP yang terdeteksi ke Cloudflare melalui Cloudflare API, misalnya menggunakan Cloudflare IP Access Rules atau mekanisme WAF yang sesuai.
Jadi, jangan langsung mengaktifkan action firewall standar untuk jail ini dan menganggap pengunjung sudah terblokir.
Untuk sementara, kamu bisa menggunakan konfigurasi deteksi saja dengan menambahkan:

action =
di bagian [caddy-auth].

Dengan demikian Fail2ban menghitung pelanggaran tanpa melakukan ban yang tidak efektif.

6. Pengujian konfigurasi
Penting memastikan kepemilikan log,
```
sudo chown caddy:caddy /var/log/caddy/access.log
sudo chmod 640 /var/log/caddy/access.log
```
Validasi filter:
```
sudo fail2ban-regex \
    /var/log/caddy/access.log \
    /etc/fail2ban/filter.d/caddy-auth.conf
Validasi konfigurasi Fail2ban:
```

```
sudo fail2ban-client -t
```
Restart:
```
sudo systemctl enable fail2ban
sudo systemctl restart fail2ban
```
Periksa status:
```
sudo fail2ban-client status
```
Periksa jail:
```
sudo fail2ban-client status caddy-auth
```
Uji konfigurasi logrotate tanpa melakukan rotasi:
```
sudo logrotate -d /etc/logrotate.d/caddy-access
```
7. Struktur file akhir
Nantinya struktur konfigurasi kamu seperti ini:
```
/etc/caddy/
├── Caddyfile
└── sites/
    ├── sekolah/
    └── kantor/

/var/log/caddy/
└── access.log

/etc/fail2ban/
├── filter.d/
│   └── caddy-auth.conf
└── jail.d/
    └── caddy.local

/etc/logrotate.d/
└── caddy-access
```

### Selesai
