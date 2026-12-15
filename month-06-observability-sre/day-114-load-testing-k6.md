# Day 114: Load & Performance Testing (k6) | দিন ১১৪: লোড ও পারফরম্যান্স টেস্টিং

> 🟠 **Level:** Advanced | **Time:** ~3 hours | **লেভেল:** অ্যাডভান্সড | **সময়:** ~৩ ঘণ্টা

[⬅️ Day 113](day-113-chaos-engineering.md) | [🏠 Home](../README.md) | [Day 115 ➡️](day-115-backup-dr-ha.md)

---

## 🎯 Learning Goals | শেখার লক্ষ্য

- Choose the right test type: smoke, load, stress, spike, soak, breakpoint | সঠিক টেস্টের ধরন
- Write **k6** scripts with scenarios, checks and **SLO-based thresholds** | k6 স্ক্রিপ্ট ও থ্রেশহোল্ড
- Stream k6 results into Prometheus/Grafana next to server metrics | k6 ফলাফল Grafana-তে
- Watch the HPA react and find the system's breaking point | HPA ও ভাঙনের বিন্দু
- Run performance gates in CI | CI-তে পারফরম্যান্স গেট

---

## 🏋️ 1. Test Types | টেস্টের ধরন

```text
  VUs/RPS
    ▲            stress ────╮        spike ╷
    │           ╱            ╲             │╲
    │  load ───╱──────────╮   ╲            │ ╲         soak ─────────────────────────
    │        ╱             ╲   ╲      ─────╯  ╲─      (hours, normal load)
    │ smoke ▁▁                                                          breakpoint ╱ (until it breaks)
    └──────────────────────────────────────────────────────────────────────────────▶ time
```

| Type | Question it answers (EN) | প্রশ্ন (বাংলা) | Typical shape |
|------|--------------------------|----------------|---------------|
| **Smoke** | Does the script & system work at all? | আদৌ কাজ করে? | 1-2 VUs, 30 s |
| **Load** | Do we meet SLOs at **expected** traffic? | প্রত্যাশিত লোডে SLO? | Ramp to normal peak, hold 5-30 min |
| **Stress** | How do we behave **above** normal? Graceful? | স্বাভাবিকের বেশি লোডে? | Ramp to 2-3× peak |
| **Spike** | Sudden burst (sale, viral post)? Autoscaling fast enough? | হঠাৎ ভিড়? | 0 → 10× in seconds |
| **Soak** | Leaks/degradation over **hours**? | ঘণ্টার পর ঘণ্টা? | Normal load, 2-12 h |
| **Breakpoint** | Where exactly does it break? (capacity) | কোথায় ভাঙে? | Increase until thresholds fail |

> 🎯 **Closed vs open model | বন্ধ বনাম খোলা মডেল:** *VUs* (closed: each user waits for a response before the next request) slow down when the server slows, which hides problems. *Arrival rate* (open: N requests/s regardless) mimics real internet traffic. k6 supports both (`ramping-vus` vs `constant/ramping-arrival-rate`).
> arrival-rate মডেল বাস্তব ইন্টারনেট ট্রাফিকের মতো।

---

## 🛠️ Hands-on Lab | হাতে-কলমে ল্যাব

Install k6 natively (it needs to reach `*.localtest.me` → 127.0.0.1) | k6 ইনস্টল: `brew install k6` · `sudo apt install k6` (after adding Grafana's repo) · `winget install k6`, see [k6 installation](https://grafana.com/docs/k6/latest/set-up/install-k6/).

> 💻 **Lab caveat | সতর্কতা:** k6, the kind cluster and Traefik all share **your laptop**. Absolute numbers measure your laptop, not a production design. The *method* (SLO thresholds, finding the bottleneck, watching autoscaling) is what transfers. We test **`notes-dev`**, never prod.
> সব একই ল্যাপটপে — সংখ্যা নয়, **পদ্ধতিটা** গুরুত্বপূর্ণ।

### Step 1: A load test with SLO thresholds | ধাপ ১: SLO থ্রেশহোল্ডসহ লোড টেস্ট

`~/notes-stack/perf/load.js`
```javascript
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE = __ENV.BASE_URL || 'http://dev.notes.localtest.me:8080';

export const options = {
  scenarios: {
    browse: {                                   // readers | পাঠক
      executor: 'ramping-vus',
      exec: 'browse',
      startVUs: 0,
      stages: [
        { duration: '1m', target: 20 },          // ramp up | বাড়ানো
        { duration: '3m', target: 20 },          // hold | ধরে রাখা
        { duration: '30s', target: 0 },          // ramp down | কমানো
      ],
    },
    write: {                                    // writers at a fixed rate | নির্দিষ্ট হারে লেখা
      executor: 'constant-arrival-rate',
      exec: 'write',
      rate: 2, timeUnit: '1s',
      duration: '4m30s',
      preAllocatedVUs: 5,
    },
  },
  // Thresholds = our SLOs (Day 111). Fail the run if violated | থ্রেশহোল্ড = SLO
  thresholds: {
    http_req_failed: ['rate<0.001'],                          // 99.9% success
    'http_req_duration{scenario:browse}': ['p(95)<300', 'p(99)<800'],
    'http_req_duration{name:create}': ['p(95)<500'],
    checks: ['rate>0.99'],
  },
};

// default = used by quick CLI runs like `k6 run --vus 1 --duration 20s load.js` | দ্রুত স্মোক
export default function () { browse(); }

export function browse() {
  const res = http.get(`${BASE}/api/notes`, { tags: { name: 'list' } });
  check(res, {
    'status 200': (r) => r.status === 200,
    'is JSON array': (r) => Array.isArray(r.json()),
  });
  sleep(Math.random() * 2 + 0.5);              // think time 0.5-2.5 s | চিন্তার সময়
}

export function write() {
  const res = http.post(`${BASE}/api/notes`,
    JSON.stringify({ text: `k6 note ${__VU}-${__ITER}` }),
    { headers: { 'Content-Type': 'application/json' }, tags: { name: 'create' } });
  check(res, { 'created 201': (r) => r.status === 201 });
}
```

```bash
cd ~/notes-stack/perf
k6 run --vus 1 --duration 20s load.js     # smoke: CLI flags replace the scenarios | স্মোক
k6 run load.js                            # full load test | পূর্ণ লোড টেস্ট
```

Read the summary | সারাংশ পড়ুন:
```text
✓ http_req_duration{scenario:browse}...: avg=… p(95)=…  p(99)=…
✓ http_req_failed......................: 0.00%
✗ http_req_duration{name:create}.......: p(95)=612ms   ← threshold crossed: exit code 99
```


### Step 2: k6 metrics in Prometheus & Grafana | ধাপ ২: k6 মেট্রিক Grafana-তে

Enable Prometheus' remote-write receiver: add to `kps-values.yaml` under `prometheus.prometheusSpec` | যোগ করুন:
```yaml
    enableRemoteWriteReceiver: true
```
```bash
helm upgrade kps prometheus-community/kube-prometheus-stack -n monitoring -f ~/notes-stack/platform/kps-values.yaml

K6_PROMETHEUS_RW_SERVER_URL=http://prometheus.localtest.me:8080/api/v1/write \
K6_PROMETHEUS_RW_TREND_STATS="p(95),p(99),avg" \
k6 run -o experimental-prometheus-rw --tag testid=load-$(date +%H%M) load.js
```
In Grafana, import the official **k6 Prometheus** dashboard (Dashboards → New → Import → search "k6 Prometheus" on grafana.com, ID 19665), and put it side by side with **Notes API** (`notes-dev`) and *Kubernetes / Compute Resources / Namespace (Pods)*. | পাশাপাশি দেখুন।

**English:** Correlate: as VUs rise, does **api CPU** hit its request/limit? Do **throttling** (Day 102 query 11) or **DB latency** (traces) rise first? The resource that saturates first is your **bottleneck**.
**বাংলা:** VU বাড়লে api CPU কি সীমায় পৌঁছায়? থ্রটলিং না DB লেটেন্সি আগে বাড়ে? যা প্রথমে পূর্ণ হয়, সেটাই **বটলনেক**।

### Step 3: Spike + HPA | ধাপ ৩: স্পাইক ও HPA

`perf/spike.js`
```javascript
import http from 'k6/http';
import { check } from 'k6';
const BASE = __ENV.BASE_URL || 'http://dev.notes.localtest.me:8080';
export const options = {
  scenarios: {
    spike: {
      executor: 'ramping-arrival-rate',
      startRate: 5, timeUnit: '1s',
      preAllocatedVUs: 50, maxVUs: 300,
      stages: [
        { duration: '30s', target: 5 },
        { duration: '10s', target: 150 },   // 💥 30× in 10 s
        { duration: '3m', target: 150 },
        { duration: '30s', target: 5 },
      ],
    },
  },
  thresholds: { http_req_failed: ['rate<0.01'] },
};
export default function () {
  check(http.get(`${BASE}/api/notes`), { '200': (r) => r.status === 200 });
}
```
```bash
kubectl -n notes-dev get hpa api -w &          # watch replicas | রেপ্লিকা দেখুন
k6 run spike.js
```
Questions | প্রশ্ন: How long until new pods were **Ready**? How many errors during that gap? Which knobs help: `minReplicas`, HPA `behavior.scaleUp`, faster startup (startup probe), **over-provisioning**, KEDA on request rate? | কোন সেটিং সাহায্য করে?

### Step 4: Breakpoint (capacity) | ধাপ ৪: ভাঙনের বিন্দু

```javascript
// perf/breakpoint.js: increase until the SLO breaks, then stop automatically
export const options = {
  scenarios: {
    breakpoint: {
      executor: 'ramping-arrival-rate',
      startRate: 10, timeUnit: '1s', preAllocatedVUs: 50, maxVUs: 500,
      stages: [{ duration: '10m', target: 500 }],
    },
  },
  thresholds: {
    http_req_failed: [{ threshold: 'rate<0.01', abortOnFail: true }],
    http_req_duration: [{ threshold: 'p(95)<500', abortOnFail: true, delayAbortEval: '30s' }],
  },
};
// (same default function as spike.js)
```
Record the **RPS at which it aborted** and the number of api pods at that moment → **RPS per pod**. That number, plus your expected peak, is your capacity plan (and the right HPA target). | ভাঙনের RPS ও পড সংখ্যা থেকে ক্যাপাসিটি পরিকল্পনা।

### Step 5: Performance gate in CI | ধাপ ৫: CI-তে পারফরম্যান্স গেট

```yaml
# .github/workflows/perf-smoke.yml: run after deploying to a reachable staging URL
name: Perf smoke
on: { workflow_dispatch: {}, schedule: [{ cron: "0 4 * * *" }] }
jobs:
  k6:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: grafana/setup-k6-action@v1
      - uses: grafana/run-k6-action@v1
        env:
          BASE_URL: ${{ vars.STAGING_URL }}          # e.g. https://staging.notes.example.com
        with:
          path: perf/load.js
```
**English:** Thresholds make k6 exit non-zero, so the job fails when performance regresses. Keep CI tests **short** (smoke/short load). Run long soak/stress tests on a schedule in a production-like environment.
**বাংলা:** থ্রেশহোল্ড ভাঙলে k6 ব্যর্থ হয় — CI-তে ছোট টেস্ট, লম্বা টেস্ট নির্ধারিত সময়ে।

### Commit | কমিট

```bash
cd ~/notes-stack && git add perf platform .github && git commit -m "perf: k6 load/spike/breakpoint tests, prometheus remote write"
```

---

## ✅ Exercises | অনুশীলন

1. Run a 30-minute **soak** test at moderate load. Does api memory grow steadily (a leak)? Does the Postgres table size matter? | সোক টেস্ট।
2. Fix one bottleneck you found (e.g. raise CPU requests, add a DB index for search, tune gunicorn threads) and show the before/after p95. | একটি বটলনেক ঠিক করুন।
3. Use k6 `group()` and a realistic **user journey**: open page → list notes → create note → list again. | ইউজার জার্নি।
4. Compare k6 with **Locust** (Python) for the same scenario: which would your team prefer and why? | Locust-এর সাথে তুলনা।

## 🧠 Interview Questions | ইন্টারভিউ প্রশ্ন

1. Load vs stress vs soak vs spike testing? | পার্থক্য?
2. How do you decide pass/fail for a load test? | পাস/ফেলের মাপকাঠি?
3. What's the difference between VU-based and arrival-rate load models? | VU বনাম arrival-rate?
4. How would you find the bottleneck during a load test? | বটলনেক কীভাবে খুঁজবেন?
5. How do you do capacity planning for a service? | ক্যাপাসিটি পরিকল্পনা?

## 📚 Resources | রিসোর্স

- [Grafana k6 docs](https://grafana.com/docs/k6/latest/)
- [k6 test types](https://grafana.com/docs/k6/latest/testing-guides/test-types/)
- [k6 Prometheus remote write](https://grafana.com/docs/k6/latest/results-output/real-time/prometheus-remote-write/)
- [Open and closed models](https://grafana.com/docs/k6/latest/using-k6/scenarios/concepts/open-vs-closed/)

---

[⬅️ Day 113](day-113-chaos-engineering.md) | [🏠 Home](../README.md) | [Day 115 ➡️](day-115-backup-dr-ha.md)
