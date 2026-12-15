# Day 012: DNS, HTTP/HTTPS & TLS | দিন ১২: DNS, HTTP/HTTPS ও TLS

> 🟢 **Level:** Beginner → Intermediate | **Time:** ~2-3 hours | **লেভেল:** শুরু → মধ্যম | **সময়:** ~২-৩ ঘণ্টা

[⬅️ Day 011](day-011-networking-fundamentals.md) | [🏠 Home](../README.md) | [Day 013 ➡️](day-013-ssh.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Understand how DNS resolution works and the main record types | DNS কীভাবে কাজ করে ও রেকর্ডের ধরন
- Understand HTTP requests, responses, methods and status codes | HTTP রিকোয়েস্ট, রেসপন্স, মেথড ও স্ট্যাটাস কোড
- Understand how HTTPS/TLS and certificates work | HTTPS/TLS ও সার্টিফিকেট কীভাবে কাজ করে
- Debug with `dig`, `curl` and `openssl` | `dig`, `curl`, `openssl` দিয়ে ডিবাগ

---

## 🌐 1. What Happens When You Type a URL? | URL টাইপ করলে কী ঘটে?

**English:** This is one of the most common interview questions. Here is the full journey:
**বাংলা:** এটি সবচেয়ে কমন ইন্টারভিউ প্রশ্নগুলোর একটি। পুরো যাত্রাটি দেখুন:

```mermaid
sequenceDiagram
    participant B as 🧑 Browser
    participant D as 📖 DNS
    participant S as 🖥️ Server (example.com)
    B->>D: 1. What is the IP of example.com?
    D-->>B: 2. 93.184.215.14
    B->>S: 3. TCP handshake (port 443)
    B->>S: 4. TLS handshake (verify certificate 🔒)
    B->>S: 5. HTTP GET / 
    S-->>B: 6. 200 OK + HTML
    B->>B: 7. Render page, load CSS/JS/images
```

## 📖 2. DNS: The Internet's Phone Book | DNS: ইন্টারনেটের ফোনবুক

**English:** Humans remember names (`github.com`), computers need IPs. **DNS** translates names into IPs. Resolution is hierarchical and cached at every level.
**বাংলা:** মানুষ নাম মনে রাখে (`github.com`), কম্পিউটারের দরকার IP। **DNS** নামকে IP-তে রূপান্তর করে। এটি স্তরভিত্তিক এবং প্রতিটি স্তরে ক্যাশ করা হয়।

```mermaid
flowchart LR
    C["💻 Client"] --> R["🔁 Recursive resolver<br/>(ISP / 8.8.8.8 / 1.1.1.1)"]
    R -- "1" --> Root["🌳 Root server (.)"]
    R -- "2" --> TLD["🏷️ TLD server (.com)"]
    R -- "3" --> Auth["📜 Authoritative server<br/>(example.com — e.g. Route 53)"]
    Auth -- "IP + TTL" --> R --> C
```

### DNS Record Types | DNS রেকর্ডের ধরন

| Record | Purpose (EN) | উদ্দেশ্য (বাংলা) | Example |
|--------|--------------|------------------|---------|
| `A` | Name → IPv4 | নাম → IPv4 | `app.example.com → 1.2.3.4` |
| `AAAA` | Name → IPv6 | নাম → IPv6 | `→ 2606:2800::1` |
| `CNAME` | Alias to another name | অন্য নামের উপনাম | `www → example.com` |
| `MX` | Mail server | মেইল সার্ভার | `→ mail.example.com` |
| `TXT` | Text (verification, SPF) | টেক্সট (যাচাই) | `"v=spf1 ..."` |
| `NS` | Authoritative name servers | অথরিটেটিভ সার্ভার | `→ ns1.provider.com` |

**TTL (Time To Live):** how long (seconds) resolvers cache a record. Lower the TTL **before** a migration so changes spread fast!
**TTL:** রিসলভার কতক্ষণ (সেকেন্ড) রেকর্ড ক্যাশ রাখবে। মাইগ্রেশনের **আগে** TTL কমান যাতে পরিবর্তন দ্রুত ছড়ায়!

> 😅 DevOps joke: *"It's not DNS. There's no way it's DNS. ... It was DNS."*

## 📨 3. HTTP | HTTP

```text
➡️ REQUEST | রিকোয়েস্ট
GET /api/users?id=5 HTTP/1.1          ← method, path, version
Host: api.example.com                 ← headers | হেডার
Authorization: Bearer eyJhbGc...
Accept: application/json

⬅️ RESPONSE | রেসপন্স
HTTP/1.1 200 OK                       ← status code
Content-Type: application/json
Cache-Control: max-age=60

{"id": 5, "name": "Karim"}            ← body | বডি
```

| Method | Use (EN) | ব্যবহার (বাংলা) |
|--------|----------|-----------------|
| `GET` | Read data | ডেটা পড়া |
| `POST` | Create | তৈরি করা |
| `PUT` / `PATCH` | Replace / update | পরিবর্তন করা |
| `DELETE` | Delete | মুছে ফেলা |

| Status | Meaning (EN) | অর্থ (বাংলা) | Who to blame 😄 |
|--------|--------------|--------------|-----------------|
| **2xx** `200`, `201`, `204` | Success | সফল | — |
| **3xx** `301`, `302`, `304` | Redirect / not modified | রিডাইরেক্ট | — |
| **4xx** `400`, `401`, `403`, `404`, `429` | Client error | ক্লায়েন্টের ভুল | Client |
| **5xx** `500`, `502`, `503`, `504` | Server error | সার্ভারের ভুল | Server / DevOps! |

**English:** As a DevOps engineer, learn the 5xx codes well: **502 Bad Gateway** means the proxy couldn't reach the backend app. **503 Service Unavailable** means the backend is overloaded or down. **504 Gateway Timeout** means the backend was too slow.
**বাংলা:** DevOps হিসেবে 5xx ভালো করে চিনুন: **502** = প্রক্সি ব্যাকএন্ডে পৌঁছাতে পারেনি; **503** = ব্যাকএন্ড ব্যস্ত/বন্ধ; **504** = ব্যাকএন্ড খুব ধীর।

## 🔒 4. HTTPS & TLS | HTTPS ও TLS

**English:** HTTPS = HTTP + **TLS** encryption. TLS provides:
1. **Encryption**, so no one can read the traffic
2. **Integrity**, so no one can modify it
3. **Authentication**, so you know you're talking to the real server (via a **certificate** signed by a trusted **Certificate Authority (CA)**)

**বাংলা:** HTTPS = HTTP + **TLS** এনক্রিপশন। TLS দেয়:
১. **এনক্রিপশন** — কেউ পড়তে পারবে না
২. **ইন্টিগ্রিটি** — কেউ পরিবর্তন করতে পারবে না
৩. **অথেনটিকেশন** — আসল সার্ভারের সাথেই কথা হচ্ছে (বিশ্বস্ত **CA** স্বাক্ষরিত **সার্টিফিকেট** দিয়ে)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    C->>S: ClientHello (TLS versions, ciphers)
    S->>C: ServerHello + 📜 Certificate
    C->>C: Verify cert: trusted CA? name matches? not expired?
    C->>S: Key exchange (ECDHE)
    Note over C,S: 🔐 Both derive the same session key
    C->>S: Encrypted HTTP request
    S->>C: Encrypted HTTP response
```

**Certificate chain | সার্টিফিকেট চেইন:**
```mermaid
flowchart LR
    Root["🏛️ Root CA<br/>(in your OS/browser)"] --> Int["🏢 Intermediate CA<br/>(e.g. Let's Encrypt R11)"] --> Leaf["📜 example.com cert"]
```

> 🚨 **#1 cause of outages:** expired certificates! Automate renewal with Let's Encrypt (Day 022) and monitor expiry dates.
> সার্টিফিকেটের মেয়াদ শেষ হওয়া আউটেজের অন্যতম প্রধান কারণ! নবায়ন অটোমেট ও মনিটর করুন।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

### DNS
```bash
sudo apt install -y dnsutils
dig github.com                    # Full answer | পূর্ণ উত্তর
dig +short github.com             # Just the IP | শুধু IP
dig github.com MX +short          # Mail records
dig www.github.com CNAME +short
dig @1.1.1.1 example.com          # Ask a specific resolver | নির্দিষ্ট রিসলভারকে জিজ্ঞেস
dig +trace example.com            # Watch root → TLD → authoritative 🔍
cat /etc/resolv.conf              # Your resolver | আপনার রিসলভার
```

### HTTP with curl
```bash
curl -I https://github.com                    # Headers only | শুধু হেডার
curl -v https://example.com 2>&1 | less       # Verbose: DNS, TCP, TLS, HTTP
curl -L http://github.com -o /dev/null -w "%{http_code} %{url_effective}\n"   # Follow redirect
curl -s -o /dev/null -w "dns:%{time_namelookup} connect:%{time_connect} tls:%{time_appconnect} total:%{time_total}\n" https://google.com
curl -X POST https://httpbin.org/post -H "Content-Type: application/json" -d '{"name":"rahim"}'
```

### TLS certificates
```bash
# View a site's certificate | সাইটের সার্টিফিকেট দেখুন
echo | openssl s_client -connect github.com:443 -servername github.com 2>/dev/null \
  | openssl x509 -noout -subject -issuer -dates

# Days until expiry | মেয়াদ শেষ হতে কত দিন
EXP=$(echo | openssl s_client -connect github.com:443 -servername github.com 2>/dev/null | openssl x509 -noout -enddate | cut -d= -f2)
echo $(( ( $(date -d "$EXP" +%s) - $(date +%s) ) / 86400 )) days left

# Create a self-signed cert (for testing) | টেস্টের জন্য সেলফ-সাইনড সার্টিফিকেট
openssl req -x509 -newkey rsa:2048 -nodes -keyout key.pem -out cert.pem -days 30 -subj "/CN=localhost"
```

---

## ✅ Exercises | অনুশীলন

1. Use `dig +trace` and draw the path for a domain you like. | `dig +trace` দিয়ে একটি ডোমেইনের পথ আঁকুন।
2. Write `certcheck.sh` that takes a list of domains and warns if any certificate expires in < 30 days. | ৩০ দিনের মধ্যে মেয়াদ শেষ হলে সতর্ক করার স্ক্রিপ্ট লিখুন।
3. Use `curl -w` timing to compare which step (DNS/connect/TLS) is slowest for 3 websites. | ৩টি সাইটের কোন ধাপ সবচেয়ে ধীর তুলনা করুন।
4. Add `127.0.0.1 myapp.local` to `/etc/hosts` and `curl http://myapp.local:8000`. | `/etc/hosts` দিয়ে লোকাল ডোমেইন বানান।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. What happens when you type `https://google.com` in your browser? | ব্রাউজারে google.com টাইপ করলে কী ঘটে?
2. Difference between an A record and a CNAME? | A রেকর্ড ও CNAME-এর পার্থক্য?
3. What is TTL and why lower it before a migration? | TTL কী এবং মাইগ্রেশনের আগে কেন কমাবেন?
4. 502 vs 503 vs 504? | 502, 503, 504 এর পার্থক্য?
5. How does a browser know a certificate is valid? | ব্রাউজার কীভাবে বোঝে সার্টিফিকেট বৈধ?

## 📚 Resources | রিসোর্স

- [How DNS works (comic)](https://howdns.works/)
- [MDN: HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP)
- [The Illustrated TLS 1.3 Connection](https://tls13.xargs.org/)

---

[⬅️ Day 011](day-011-networking-fundamentals.md) | [🏠 Home](../README.md) | [Day 013 ➡️](day-013-ssh.md)
