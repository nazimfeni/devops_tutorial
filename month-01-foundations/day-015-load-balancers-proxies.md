# Day 015: Load Balancers, Proxies & CDN | দিন ১৫: লোড ব্যালান্সার, প্রক্সি ও CDN

> 🔵 **Level:** Intermediate | **Time:** ~2 hours | **লেভেল:** মধ্যম | **সময়:** ~২ ঘণ্টা

[⬅️ Day 014](day-014-firewalls-network-tools.md) | [🏠 Home](../README.md) | [Day 016 ➡️](day-016-git-basics.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand forward vs reverse proxies | ফরওয়ার্ড বনাম রিভার্স প্রক্সি বোঝা
- Understand load balancing algorithms and health checks | লোড ব্যালান্সিং অ্যালগরিদম ও হেলথ চেক
- Compare L4 vs L7 load balancers | L4 বনাম L7 লোড ব্যালান্সার
- Understand CDNs and caching | CDN ও ক্যাশিং বোঝা
- Build a working load balancer with Nginx | Nginx দিয়ে লোড ব্যালান্সার বানানো

---

## 🔁 1. Forward vs Reverse Proxy | ফরওয়ার্ড বনাম রিভার্স প্রক্সি

```mermaid
flowchart LR
    subgraph Forward["Forward proxy: protects CLIENTS"]
        c1["👤 Employee"] --> fp["🧑‍💼 Corporate proxy"] --> i1["🌐 Internet"]
    end
    subgraph Reverse["Reverse proxy: protects SERVERS"]
        u["👤 Users"] --> rp["🛡️ Nginx / ALB"] --> s1["App 1"]
        rp --> s2["App 2"]
    end
```

| | Forward proxy | Reverse proxy |
|--|--------------|---------------|
| EN | Sits in front of **clients**, used for filtering and anonymity | Sits in front of **servers**, used for TLS, routing, caching and load balancing |
| বাংলা | **ক্লায়েন্টের** সামনে — ফিল্টারিং, পরিচয় গোপন | **সার্ভারের** সামনে — TLS, রাউটিং, ক্যাশিং, লোড ব্যালান্সিং |
| Examples | Squid, corporate proxies | Nginx, HAProxy, Traefik, AWS ALB, Cloudflare |

**English:** Reverse proxies are everywhere in DevOps. They terminate TLS, hide backend servers, route `/api` to one service and `/` to another, compress responses and rate-limit abusers.
**বাংলা:** DevOps-এ রিভার্স প্রক্সি সর্বত্র: TLS টার্মিনেট করা, ব্যাকএন্ড লুকানো, `/api`-কে এক সার্ভিসে ও `/`-কে আরেকটিতে পাঠানো, রেসপন্স কম্প্রেস করা, অপব্যবহারকারীদের রেট-লিমিট করা।

## ⚖️ 2. Load Balancing | লোড ব্যালান্সিং

**English:** A load balancer spreads traffic across multiple servers. This gives you **scalability** (add more servers) and **high availability** (if one dies, the others keep serving).
**বাংলা:** লোড ব্যালান্সার একাধিক সার্ভারে ট্রাফিক ভাগ করে দেয় — ফলে **স্কেলেবিলিটি** (আরও সার্ভার যোগ করা যায়) ও **হাই অ্যাভেইলেবিলিটি** (একটি বন্ধ হলেও বাকিরা সেবা দেয়)।

```mermaid
flowchart LR
    U["👥 Users"] --> LB["⚖️ Load Balancer<br/>health checks every 10s"]
    LB --> A["✅ App server 1"]
    LB --> B["✅ App server 2"]
    LB -. "❌ removed (failed health check)" .-> C["💀 App server 3"]
```

### Algorithms | অ্যালগরিদম

| Algorithm | How it works (EN) | কীভাবে কাজ করে (বাংলা) |
|-----------|-------------------|-------------------------|
| **Round robin** | 1 → 2 → 3 → 1 … | পালাক্রমে |
| **Weighted** | Bigger servers get more traffic | বড় সার্ভার বেশি ট্রাফিক পায় |
| **Least connections** | Send to the least busy server | সবচেয়ে কম ব্যস্ত সার্ভারে |
| **IP hash** | Same client IP → same server (sticky) | একই IP সবসময় একই সার্ভারে |

### Health Checks | হেলথ চেক

**English:** The LB regularly calls an endpoint like `GET /health`. If a server fails N checks in a row, it is removed from rotation. When it recovers, it is added back. Your apps should **always** expose a health endpoint.
**বাংলা:** LB নিয়মিত `GET /health` এর মতো এন্ডপয়েন্ট কল করে। পরপর N বার ব্যর্থ হলে সার্ভারটি বাদ পড়ে, সুস্থ হলে আবার যুক্ত হয়। আপনার অ্যাপে **সবসময়** একটি হেলথ এন্ডপয়েন্ট রাখুন।

### L4 vs L7 | L4 বনাম L7

| | L4 (Transport) | L7 (Application) |
|--|----------------|------------------|
| Sees | IP + port only | HTTP path, headers, cookies |
| Routing | `:443 → servers` | `/api/* → api`, `/img/* → s3` |
| Speed | Very fast | Slightly slower, smarter |
| AWS | **NLB** | **ALB** |
| বাংলা | শুধু IP ও পোর্ট দেখে, খুব দ্রুত | HTTP কনটেন্ট দেখে, বুদ্ধিমান রাউটিং |

## 🌍 3. CDN: Content Delivery Network | CDN

**English:** A CDN caches your static content (images, JS, CSS, videos) on **edge servers** around the world. A user in Dhaka gets files from a nearby edge (e.g. Singapore or Mumbai) instead of your origin server in the US. This means lower latency, less load on the origin and DDoS protection.

**বাংলা:** CDN আপনার স্ট্যাটিক কনটেন্ট (ছবি, JS, CSS, ভিডিও) বিশ্বজুড়ে **এজ সার্ভারে** ক্যাশ করে রাখে। ঢাকার ইউজার আমেরিকার অরিজিন সার্ভারের বদলে কাছের এজ (যেমন সিঙ্গাপুর/মুম্বাই) থেকে ফাইল পায় — কম লেটেন্সি, অরিজিনে কম চাপ এবং DDoS সুরক্ষা।

```mermaid
flowchart LR
    BD["👤 User in Dhaka"] --> E1["⚡ Edge: Singapore<br/>cache HIT ✅"]
    UK["👤 User in London"] --> E2["⚡ Edge: London<br/>cache MISS"]
    E2 -- "fetch once" --> O["🏠 Origin server<br/>(US)"]
```

**Examples | উদাহরণ:** Cloudflare, AWS CloudFront, Akamai, Fastly.
**Key header | মূল হেডার:** `Cache-Control: public, max-age=86400` (cache for one day | ১ দিন ক্যাশ)

---

## 🛠️ Hands-on Lab: Nginx Load Balancer | হাতে-কলমে: Nginx লোড ব্যালান্সার

```mermaid
flowchart LR
    C["curl localhost:80"] --> N["Nginx :80"]
    N --> A1["backend :8001"]
    N --> A2["backend :8002"]
    N --> A3["backend :8003"]
```

**Step 1: start 3 backends | ৩টি ব্যাকএন্ড চালু করুন**

```bash
for p in 8001 8002 8003; do
  mkdir -p /tmp/app$p
  echo "Hello from backend $p 👋" > /tmp/app$p/index.html
  echo "OK" > /tmp/app$p/health
  (cd /tmp/app$p && python3 -m http.server $p --bind 127.0.0.1 > /dev/null 2>&1 &)
done
curl localhost:8001; curl localhost:8002; curl localhost:8003
```

**Step 2: configure Nginx | Nginx কনফিগার করুন:** `/etc/nginx/conf.d/lb.conf`

```nginx
upstream backends {
    # least_conn;              # try other algorithms | অন্য অ্যালগরিদম চেষ্টা করুন
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
    server 127.0.0.1:8003 weight=2;
}

server {
    listen 8080;

    location / {
        proxy_pass http://backends;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_connect_timeout 2s;
    }
}
```

```bash
sudo nginx -t && sudo systemctl reload nginx
for i in $(seq 8); do curl -s localhost:8080; done
# You'll see 8001, 8002, 8003, 8003 ... rotating (8003 twice as often)
```

**Step 3: kill a backend and watch failover | একটি ব্যাকএন্ড বন্ধ করে ফেইলওভার দেখুন**

```bash
pkill -f "http.server 8002"
for i in $(seq 6); do curl -s localhost:8080; done   # 8002 is skipped automatically ✅
sudo tail -5 /var/log/nginx/error.log                # see "connection refused" upstream errors
```

> 📝 Open-source Nginx does **passive** health checks (it notices failures from real requests). Active health checks are in Nginx Plus, HAProxy and cloud LBs.
> ওপেন-সোর্স Nginx **প্যাসিভ** হেলথ চেক করে (আসল রিকোয়েস্ট ব্যর্থ হলে বোঝে)।

**Cleanup | পরিষ্কার:** `pkill -f http.server; sudo rm /etc/nginx/conf.d/lb.conf; sudo systemctl reload nginx`

---

## ✅ Exercises | অনুশীলন

1. Switch the algorithm to `ip_hash` and confirm you always hit the same backend. | `ip_hash` দিয়ে দেখুন একই ব্যাকএন্ড আসে কিনা।
2. Add path routing: `/api/` → port 8001 only, everything else → all backends. | পাথভিত্তিক রাউটিং যোগ করুন।
3. Add the response header `X-Upstream: $upstream_addr` (via `add_header`) to see which backend answered. | কোন ব্যাকএন্ড উত্তর দিল তা হেডারে দেখান।
4. Use `curl -I https://www.cloudflare.com` and find the CDN cache headers (`cf-cache-status`). | CDN ক্যাশ হেডার খুঁজুন।

<details>
<summary>✔️ Hint for #2 | ইঙ্গিত #২</summary>

```nginx
upstream api_only { server 127.0.0.1:8001; }
location /api/ { proxy_pass http://api_only/; }
location /     { proxy_pass http://backends; }
```
</details>

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Forward proxy vs reverse proxy? | ফরওয়ার্ড বনাম রিভার্স প্রক্সি?
2. AWS ALB vs NLB: when do you use each? | ALB ও NLB কখন কোনটা?
3. How does a load balancer know a server is unhealthy? | LB কীভাবে বোঝে সার্ভার অসুস্থ?
4. What are sticky sessions and what are their downsides? | স্টিকি সেশন কী এবং এর অসুবিধা কী?
5. How does a CDN improve performance and security? | CDN কীভাবে পারফরম্যান্স ও নিরাপত্তা বাড়ায়?

## 📚 Resources | রিসোর্স

- [Nginx: HTTP Load Balancing](https://docs.nginx.com/nginx/admin-guide/load-balancer/http-load-balancer/)
- [Cloudflare Learning: What is a CDN?](https://www.cloudflare.com/learning/cdn/what-is-a-cdn/)

---

[⬅️ Day 014](day-014-firewalls-network-tools.md) | [🏠 Home](../README.md) | [Day 016 ➡️](day-016-git-basics.md)
