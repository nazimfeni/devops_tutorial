# Day 022: Nginx Reverse Proxy & HTTPS | দিন ২২: Nginx রিভার্স প্রক্সি ও HTTPS

> 🔵 **Level:** Intermediate | **Time:** ~2-3 hours | **লেভেল:** মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 021](day-021-nginx-web-servers.md) | [🏠 Home](../README.md) | [Day 023 ➡️](day-023-python-basics.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Put Nginx in front of an application as a reverse proxy | অ্যাপের সামনে Nginx রিভার্স প্রক্সি
- Pass the correct headers and timeouts | সঠিক হেডার ও টাইমআউট
- Enable HTTPS with Let's Encrypt (certbot) and auto-renewal | Let's Encrypt দিয়ে HTTPS ও অটো-রিনিউ
- Add security headers and rate limiting | সিকিউরিটি হেডার ও রেট লিমিটিং

---

## 📖 1. Why a Reverse Proxy in Front of Apps? | অ্যাপের সামনে কেন রিভার্স প্রক্সি?

**English:** App servers (Gunicorn, Node.js, Tomcat) are good at running code, but not at handling the internet directly. Nginx in front of them handles **TLS**, serves static files, buffers slow clients, compresses responses, adds security headers, rate-limits abusers and lets you run many apps behind one IP.

**বাংলা:** অ্যাপ সার্ভার (Gunicorn, Node.js, Tomcat) কোড চালাতে ভালো, কিন্তু সরাসরি ইন্টারনেট সামলাতে নয়। সামনে থাকা Nginx **TLS** সামলায়, স্ট্যাটিক ফাইল দেয়, ধীর ক্লায়েন্ট বাফার করে, কম্প্রেস করে, সিকিউরিটি হেডার যোগ করে, অপব্যবহার রেট-লিমিট করে এবং এক IP-র পেছনে অনেক অ্যাপ চালাতে দেয়।

```mermaid
flowchart LR
    U["🌐 Client"] -- "HTTPS :443 🔒" --> N["🟩 Nginx<br/>TLS termination"]
    N -- "HTTP :8000<br/>(private, localhost)" --> A["🐍 App"]
    N -- "HTTP :3000" --> B["🟨 Another app"]
    U -. "HTTP :80" .-> N
    N -. "301 → https" .-> U
```

## 📨 2. Important Proxy Headers | গুরুত্বপূর্ণ প্রক্সি হেডার

**English:** Behind a proxy, the app only sees requests coming from `127.0.0.1`. Forward the real client info in headers:
**বাংলা:** প্রক্সির পেছনে অ্যাপ সব রিকোয়েস্ট `127.0.0.1` থেকে আসছে দেখে। আসল ক্লায়েন্টের তথ্য হেডারে পাঠান:

| Header | Purpose (EN) | উদ্দেশ্য (বাংলা) |
|--------|--------------|------------------|
| `Host` | Original domain requested | মূল ডোমেইন |
| `X-Real-IP` | Client's real IP | ক্লায়েন্টের আসল IP |
| `X-Forwarded-For` | Chain of IPs (client, proxies) | IP-র চেইন |
| `X-Forwarded-Proto` | `http` or `https` (app builds correct URLs) | মূল প্রোটোকল |

---

## 🛠️ Hands-on Lab 1: Reverse Proxy a Python App | হাতে-কলমে ১: পাইথন অ্যাপ রিভার্স প্রক্সি

**Step 1: a tiny app on port 8000 | পোর্ট ৮০০০-এ ছোট অ্যাপ**

```bash
mkdir -p ~/proxyapp && cd ~/proxyapp
cat > app.py <<'EOF'
from http.server import BaseHTTPRequestHandler, HTTPServer
class H(BaseHTTPRequestHandler):
    def do_GET(self):
        body = (f"Hello from app!\nPath: {self.path}\n"
                f"Client IP seen by app: {self.client_address[0]}\n"
                f"X-Real-IP header: {self.headers.get('X-Real-IP')}\n"
                f"X-Forwarded-Proto: {self.headers.get('X-Forwarded-Proto')}\n")
        self.send_response(200); self.send_header("Content-Type", "text/plain"); self.end_headers()
        self.wfile.write(body.encode())
HTTPServer(("127.0.0.1", 8000), H).serve_forever()
EOF
python3 app.py &
curl localhost:8000/test
```

**Step 2: Nginx config | Nginx কনফিগ:** `/etc/nginx/sites-available/app`

```nginx
upstream app_backend {
    server 127.0.0.1:8000;
    keepalive 16;
}

server {
    listen 80;
    server_name app.local;

    location / {
        proxy_pass http://app_backend;
        proxy_http_version 1.1;
        proxy_set_header Connection "";
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;

        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;     # 504 if app slower than this | এর চেয়ে ধীর হলে 504
    }

    location /static/ {
        alias /var/www/app-static/;    # Nginx serves static directly | সরাসরি স্ট্যাটিক
    }
}
```

```bash
sudo ln -sf /etc/nginx/sites-available/app /etc/nginx/sites-enabled/
echo "127.0.0.1 app.local" | sudo tee -a /etc/hosts
sudo nginx -t && sudo systemctl reload nginx
curl http://app.local/hello          # see the forwarded headers | হেডার দেখুন

kill %1                              # stop the app | অ্যাপ বন্ধ
curl -I http://app.local             # 502 Bad Gateway, now you know why! | এখন বুঝলেন কেন!
```

## 🔒 3. HTTPS with Let's Encrypt | Let's Encrypt দিয়ে HTTPS

**English:** **Let's Encrypt** is a free, automated Certificate Authority. **certbot** proves you control the domain (HTTP-01 challenge), gets a 90-day certificate, edits your Nginx config and installs a timer for auto-renewal.

**বাংলা:** **Let's Encrypt** একটি ফ্রি, স্বয়ংক্রিয় সার্টিফিকেট অথরিটি। **certbot** প্রমাণ করে ডোমেইনটি আপনার নিয়ন্ত্রণে (HTTP-01 চ্যালেঞ্জ), ৯০ দিনের সার্টিফিকেট আনে, Nginx কনফিগ ঠিক করে দেয় এবং অটো-রিনিউর টাইমার বসায়।

```mermaid
sequenceDiagram
    participant C as certbot (your server)
    participant LE as Let's Encrypt CA
    C->>LE: I want a cert for app.example.com
    LE->>C: Prove it: serve token at /.well-known/acme-challenge/XYZ
    C->>C: Put token file (via Nginx)
    LE->>C: GET http://app.example.com/.well-known/acme-challenge/XYZ
    C-->>LE: token ✅
    LE-->>C: 📜 Certificate (valid 90 days)
    Note over C: systemd timer renews ~every 60 days 🔁
```

> ⚠️ **Requirements | প্রয়োজনীয়তা:** a **real domain** with an A record pointing to a **public server**, and port 80 open. On a laptop, use the self-signed option below instead.
> একটি **আসল ডোমেইন** যার A রেকর্ড **পাবলিক সার্ভারে** নির্দেশ করে এবং পোর্ট ৮০ খোলা। ল্যাপটপে নিচের সেলফ-সাইনড পদ্ধতি ব্যবহার করুন।

```bash
sudo apt install -y certbot python3-certbot-nginx
sudo certbot --nginx -d app.example.com --redirect -m you@example.com --agree-tos
sudo certbot renew --dry-run            # test auto-renewal | অটো-রিনিউ পরীক্ষা
systemctl list-timers | grep certbot
```

## 🛠️ Hands-on Lab 2: HTTPS Locally (Self-Signed) | হাতে-কলমে ২: লোকাল HTTPS

```bash
sudo mkdir -p /etc/nginx/ssl
sudo openssl req -x509 -nodes -days 365 -newkey rsa:2048 \
  -keyout /etc/nginx/ssl/app.key -out /etc/nginx/ssl/app.crt -subj "/CN=app.local"
```

Replace `/etc/nginx/sites-available/app` with this production-style config | প্রোডাকশন-স্টাইল কনফিগ:

```nginx
# Rate limit zone: 10 requests/sec per IP | প্রতি IP-তে সেকেন্ডে ১০ রিকোয়েস্ট
limit_req_zone $binary_remote_addr zone=perip:10m rate=10r/s;

upstream app_backend { server 127.0.0.1:8000; }

# HTTP → HTTPS redirect
server {
    listen 80;
    server_name app.local;
    return 301 https://$host$request_uri;
}

server {
    listen 443 ssl;
    http2 on;
    server_name app.local;

    ssl_certificate     /etc/nginx/ssl/app.crt;
    ssl_certificate_key /etc/nginx/ssl/app.key;
    ssl_protocols TLSv1.2 TLSv1.3;

    # Security headers | সিকিউরিটি হেডার
    add_header Strict-Transport-Security "max-age=31536000" always;
    add_header X-Content-Type-Options nosniff always;
    add_header X-Frame-Options DENY always;
    add_header Referrer-Policy strict-origin-when-cross-origin always;
    server_tokens off;                 # hide Nginx version | ভার্সন লুকান

    location / {
        limit_req zone=perip burst=20 nodelay;
        proxy_pass http://app_backend;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
    }
}
```

```bash
cd ~/proxyapp && python3 app.py &
sudo nginx -t && sudo systemctl reload nginx
curl -I http://app.local                 # 301 → https
curl -k https://app.local/secure         # -k = accept self-signed | সেলফ-সাইনড মেনে নিন
curl -kI https://app.local | grep -i strict

# Test rate limiting | রেট লিমিট পরীক্ষা
for i in $(seq 50); do curl -k -s -o /dev/null -w "%{http_code} " https://app.local; done; echo
# You'll see some 503s, meaning the rate limit is working ✅ | কিছু 503 দেখবেন
```

> 💡 Test public sites' TLS quality at [SSL Labs](https://www.ssllabs.com/ssltest/) and aim for an **A+**.

---

## ✅ Exercises | অনুশীলন

1. Route `/api/` to port 8000 and `/` to static files in `/var/www/app`. | `/api/` অ্যাপে, `/` স্ট্যাটিক ফাইলে পাঠান।
2. Change the rate-limit status code from 503 to 429 (`limit_req_status 429;`). | 429 স্ট্যাটাস দিন।
3. Add a custom JSON 502 page: `{"error":"backend down"}`. | কাস্টম JSON 502 পেজ যোগ করুন।
4. Use your Day 012 `certcheck.sh` against `app.local:443`. | Day 012-এর স্ক্রিপ্ট দিয়ে সার্টিফিকেট চেক করুন।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What does "TLS termination at the proxy" mean? | প্রক্সিতে TLS টার্মিনেশন মানে কী?
2. Why must you set `X-Forwarded-For` / `X-Forwarded-Proto`? | এই হেডারগুলো কেন দরকার?
3. How does Let's Encrypt verify domain ownership? | Let's Encrypt কীভাবে ডোমেইনের মালিকানা যাচাই করে?
4. What does the HSTS header do? | HSTS হেডার কী করে?
5. Users see 504 errors. Where do you look? | ইউজাররা 504 দেখছে — কোথায় দেখবেন?

## 📚 Resources | রিসোর্স

- [Certbot instructions](https://certbot.eff.org/)
- [Mozilla SSL Config Generator](https://ssl-config.mozilla.org/)
- [securityheaders.com](https://securityheaders.com/)

---

[⬅️ Day 021](day-021-nginx-web-servers.md) | [🏠 Home](../README.md) | [Day 023 ➡️](day-023-python-basics.md)
