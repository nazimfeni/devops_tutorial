# Day 021: Web Servers & Nginx | দিন ২১: ওয়েব সার্ভার ও Nginx

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 020](../month-01-foundations/day-020-month1-project.md) | [🏠 Home](../README.md) | [Day 022 ➡️](day-022-nginx-reverse-proxy-https.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand what a web server does and compare Nginx vs Apache | ওয়েব সার্ভার কী করে, Nginx বনাম Apache
- Understand Nginx architecture and config structure | Nginx আর্কিটেকচার ও কনফিগ কাঠামো
- Host multiple static websites with server blocks | সার্ভার ব্লক দিয়ে একাধিক ওয়েবসাইট হোস্ট
- Use `location`, logs, gzip, caching headers and custom error pages | location, লগ, gzip, ক্যাশ হেডার ও কাস্টম এরর পেজ

---

## 📖 1. What is a Web Server? | ওয়েব সার্ভার কী?

**English:** A web server listens for HTTP requests (port 80/443) and returns responses. It can serve **static files** (HTML, CSS, images) directly, or forward requests to an **application server** (Python, Node.js, Java) that generates dynamic content.

**বাংলা:** ওয়েব সার্ভার HTTP রিকোয়েস্টের জন্য অপেক্ষা করে (পোর্ট ৮০/৪৪৩) এবং রেসপন্স ফেরত দেয়। এটি সরাসরি **স্ট্যাটিক ফাইল** (HTML, CSS, ছবি) সার্ভ করতে পারে, অথবা ডাইনামিক কনটেন্টের জন্য রিকোয়েস্ট **অ্যাপ্লিকেশন সার্ভারে** (Python, Node.js, Java) পাঠাতে পারে।

```mermaid
flowchart LR
    B["🌐 Browser"] --> N["🟩 Nginx :80/:443"]
    N -- "/static/*, /index.html" --> F["📁 /var/www/site<br/>(static files)"]
    N -- "/api/*" --> A["🐍 App server<br/>(Gunicorn :8000)"]
    A --> DB[("🗄️ Database")]
```

| | **Nginx** | **Apache httpd** |
|--|-----------|------------------|
| Architecture | Event-driven, async (few workers, many connections) | Process/thread per connection (classic) |
| Static files | ⚡ Very fast | Good |
| Config | Central config files | Central + `.htaccess` per folder |
| Popular as | Reverse proxy, load balancer, K8s Ingress | Traditional hosting (PHP) |
| বাংলা | ইভেন্ট-ভিত্তিক, কম রিসোর্সে বেশি কানেকশন | প্রতি কানেকশনে প্রসেস/থ্রেড |

## 🏗️ 2. Nginx Architecture | Nginx আর্কিটেকচার

**English:** One **master process** (runs as root) reads the config and manages **worker processes** (run as `www-data`). Each worker uses an event loop to handle thousands of connections at once.
**বাংলা:** একটি **মাস্টার প্রসেস** (root হিসেবে) কনফিগ পড়ে ও **ওয়ার্কার প্রসেস** (`www-data` হিসেবে) পরিচালনা করে। প্রতিটি ওয়ার্কার ইভেন্ট লুপ দিয়ে একসাথে হাজার হাজার কানেকশন সামলায়।

```mermaid
flowchart TB
    M["👑 Master process (root)<br/>reads config, binds ports"] --> W1["⚙️ Worker 1"]
    M --> W2["⚙️ Worker 2"]
    M --> W3["⚙️ Worker N<br/>(= CPU cores)"]
    W1 --> C1["1000s of connections"]
```

## 🗂️ 3. Config Structure | কনফিগ কাঠামো

```text
/etc/nginx/
├── nginx.conf              # main config | মূল কনফিগ
├── conf.d/*.conf           # extra configs (auto-included) | অতিরিক্ত কনফিগ
├── sites-available/        # (Debian/Ubuntu) all site configs | সব সাইট
├── sites-enabled/          # symlinks to active sites | চালু সাইটের লিংক
└── mime.types
/var/log/nginx/access.log, error.log
/var/www/html/              # default web root
```

```nginx
# Config is hierarchical | কনফিগ স্তরভিত্তিক
http {                         # global HTTP settings
    server {                   # one virtual host (site) | একটি সাইট
        listen 80;
        server_name example.com;
        location / {           # rules for a URL path | URL পাথের নিয়ম
            root /var/www/example;
        }
    }
}
```

## 📍 4. Location Matching | location মেলানো

| Syntax | Meaning (EN) | অর্থ (বাংলা) | Priority |
|--------|--------------|--------------|----------|
| `location = /exact` | Exact match | হুবহু মিল | 1️⃣ highest |
| `location ^~ /images/` | Prefix, stop searching regex | প্রিফিক্স, regex খুঁজবে না | 2️⃣ |
| `location ~ \.php$` | Regex (case-sensitive) | regex | 3️⃣ |
| `location ~* \.(jpg\|png)$` | Regex (case-insensitive) | regex (বড়/ছোট হাতের অক্ষর উপেক্ষা) | 3️⃣ |
| `location /` | Prefix (longest wins) | প্রিফিক্স (দীর্ঘতমটি জেতে) | 4️⃣ lowest |

**`root` vs `alias`:**
```nginx
location /img/ { root  /data;      }   # /img/a.png → /data/img/a.png
location /img/ { alias /data/pics/; }  # /img/a.png → /data/pics/a.png
```

---

## 🛠️ Hands-on Lab: Host Two Websites | হাতে-কলমে: দুটি ওয়েবসাইট হোস্ট

### Step 1: Install & explore | ইনস্টল ও পরিদর্শন

```bash
sudo apt update && sudo apt install -y nginx
nginx -v
sudo systemctl enable --now nginx
ps aux | grep [n]ginx              # master + workers
curl -I http://localhost
```

### Step 2: Create two sites | দুটি সাইট তৈরি

```bash
sudo mkdir -p /var/www/{blog,shop}
echo "<h1>📝 My Blog | আমার ব্লগ</h1>" | sudo tee /var/www/blog/index.html
echo "<h1>🛒 My Shop | আমার দোকান</h1>" | sudo tee /var/www/shop/index.html
echo "<h1>😢 404: Page not found | পেজ পাওয়া যায়নি</h1>" | sudo tee /var/www/shop/404.html
```

`/etc/nginx/sites-available/blog`
```nginx
server {
    listen 80;
    server_name blog.local;
    root /var/www/blog;
    index index.html;

    access_log /var/log/nginx/blog.access.log;
    error_log  /var/log/nginx/blog.error.log;

    location / {
        try_files $uri $uri/ =404;
    }
}
```

`/etc/nginx/sites-available/shop`
```nginx
server {
    listen 80;
    server_name shop.local;
    root /var/www/shop;
    index index.html;

    error_page 404 /404.html;

    # Cache static assets for 30 days | স্ট্যাটিক ফাইল ৩০ দিন ক্যাশ
    location ~* \.(css|js|png|jpg|svg|woff2)$ {
        expires 30d;
        add_header Cache-Control "public";
    }

    # Block hidden files like .git, .env | লুকানো ফাইল ব্লক
    location ~ /\. {
        deny all;
    }

    location / {
        try_files $uri $uri/ =404;
    }
}
```

### Step 3: Enable & test | চালু ও পরীক্ষা

```bash
sudo ln -s /etc/nginx/sites-available/blog /etc/nginx/sites-enabled/
sudo ln -s /etc/nginx/sites-available/shop /etc/nginx/sites-enabled/
sudo nginx -t                         # ⚠️ ALWAYS test first | সবসময় আগে টেস্ট
sudo systemctl reload nginx           # reload = no downtime | ডাউনটাইম ছাড়া

echo "127.0.0.1 blog.local shop.local" | sudo tee -a /etc/hosts
curl http://blog.local
curl http://shop.local
curl http://shop.local/missing        # custom 404 page
curl -I http://shop.local/.env        # 403 Forbidden ✅
```

**English:** How does Nginx know which site to serve? It reads the `Host` header of the request and matches it against `server_name`. This is called **name-based virtual hosting**.
**বাংলা:** Nginx কীভাবে বোঝে কোন সাইট দেখাবে? রিকোয়েস্টের `Host` হেডার পড়ে `server_name`-এর সাথে মেলায় — একে বলে **name-based virtual hosting**।

```bash
curl -H "Host: blog.local" http://127.0.0.1    # same IP, different site!
```

### Step 4: Enable gzip compression | gzip কম্প্রেশন

In `/etc/nginx/nginx.conf` inside `http { }`:
```nginx
gzip on;
gzip_types text/plain text/css application/json application/javascript image/svg+xml;
gzip_min_length 1024;
```

```bash
sudo nginx -t && sudo systemctl reload nginx
curl -H "Accept-Encoding: gzip" -I http://shop.local   # look for Content-Encoding: gzip
```

### Step 5: Read the logs | লগ পড়ুন

```bash
sudo tail -f /var/log/nginx/blog.access.log
# In another terminal | অন্য টার্মিনালে: for i in $(seq 5); do curl -s blog.local >/dev/null; done
# Use your Day 005 analyze.sh on it! | Day 005-এর analyze.sh দিয়ে বিশ্লেষণ করুন!
```

## ⚙️ 5. reload vs restart | reload বনাম restart

| Command | Effect (EN) | প্রভাব (বাংলা) |
|---------|-------------|----------------|
| `nginx -t` | Test config syntax | কনফিগ সিনট্যাক্স পরীক্ষা |
| `systemctl reload nginx` | New workers with new config, old ones finish requests: **zero downtime** | শূন্য ডাউনটাইম |
| `systemctl restart nginx` | Full stop + start, drops connections | কানেকশন ড্রপ হয় |

---

## ✅ Exercises | অনুশীলন

1. Add a third site `docs.local` that serves files from `/srv/docs` using `alias` on `/docs/`. | `alias` দিয়ে তৃতীয় সাইট যোগ করুন।
2. Add a `location = /health` that returns `200 OK` text without a file (`return 200 "OK\n";`). | ফাইল ছাড়া হেলথ এন্ডপয়েন্ট যোগ করুন।
3. Redirect `www.shop.local` to `shop.local` with a 301. | 301 রিডাইরেক্ট করুন।
4. Add basic auth to `/admin` on the blog (`htpasswd` from `apache2-utils`). | `/admin`-এ পাসওয়ার্ড সুরক্ষা দিন।

<details>
<summary>✔️ Solutions | সমাধান</summary>

```nginx
# 2
location = /health { add_header Content-Type text/plain; return 200 "OK\n"; }

# 3
server { listen 80; server_name www.shop.local; return 301 http://shop.local$request_uri; }

# 4  (sudo htpasswd -c /etc/nginx/.htpasswd admin)
location /admin { auth_basic "Restricted"; auth_basic_user_file /etc/nginx/.htpasswd; }
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Why is Nginx faster than Apache for many concurrent connections? | অনেক কানেকশনে Nginx কেন দ্রুত?
2. What is the difference between `root` and `alias`? | `root` ও `alias` এর পার্থক্য?
3. How does Nginx decide which `server` block handles a request? | Nginx কীভাবে সঠিক server block বেছে নেয়?
4. `reload` vs `restart`: which do you use in production and why? | প্রোডাকশনে কোনটা এবং কেন?

## 📚 Resources | রিসোর্স

- [Nginx Beginner's Guide](https://nginx.org/en/docs/beginners_guide.html)
- [Nginx config generator (DigitalOcean)](https://www.digitalocean.com/community/tools/nginx)

---

[⬅️ Day 020](../month-01-foundations/day-020-month1-project.md) | [🏠 Home](../README.md) | [Day 022 ➡️](day-022-nginx-reverse-proxy-https.md)
