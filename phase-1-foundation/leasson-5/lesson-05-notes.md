# Latency percentiles: why p99 matters more than the average

**System Design · Lesson 5 of 69 · Phase 1 Foundations · Week 1**

> How to measure latency properly: timing middleware, p50/p95/p99 instead of averages, how fan-out turns rare slow calls into common slow pages, and the Week 1 Request timing lab (fake 100 ms DB delay vs throughput, and replacing Lesson 1's in-memory Map with a SQLite store).

- 🎬 **Video:** [lesson-05-latency-percentiles.mp4](../../assets/phase-1/week-1/lesson-05-latency-percentiles.mp4)
- **Demo code:** [demo/](./demo/)
- **PDF:** [lesson-05-notes.pdf](./lesson-05-notes.pdf)
- **Markdown:** [lesson-05-notes.md](./lesson-05-notes.md)
- Notes for Aakash Lakade

<video src="../../assets/phase-1/week-1/lesson-05-latency-percentiles.mp4" controls width="100%"></video>

[Open or download the video](../../assets/phase-1/week-1/lesson-05-latency-percentiles.mp4) if it does not play in the preview.

## Contents

1. [Average vs percentiles](#01-average-vs-percentiles)
2. [Implementation: the latency lab server](#02-implementation-the-latency-lab-server)
3. [Real results: one backend call](#03-real-results-one-backend-call)
4. [Tail latency amplification (fan-out)](#04-tail-latency-amplification-fan-out)
5. [Week 1 Request timing lab: implementation](#05-week-1-request-timing-lab-implementation)
6. [Lab results: fake DB delay vs throughput](#06-lab-results-fake-db-delay-vs-throughput)
7. [Key takeaways](#07-key-takeaways)
8. [Key terms](#08-key-terms)
9. [Self-check questions](#09-self-check-questions)
10. [Answers](#answers)

---

## 01. Average vs percentiles

| Metric | Meaning | Watch out |
|---|---|---|
| **Average** | sum ÷ count | Pulled up by a few very slow requests; describes almost nobody |
| **p50** (median) | 50% of requests are faster | The typical request; hides the tail |
| **p95** | 95% faster, 1 in 20 slower | Common SLO target |
| **p99** | 99% faster, 1 in 100 slower | What heavy users and big pages feel |
| **max** | slowest single request | Noisy; good for spotting outliers |

> [!TIP]
> **Why 1 in 100 is not rare:** One page load can make dozens of API calls, and a busy API serves millions of requests a day. At 1M requests/day, p99 = **10,000** slow requests every day.

Percentile by **nearest rank**: sort the samples, take the value at position `ceil(p/100 × n)`. Production tools (Prometheus, Datadog, HdrHistogram) use histograms to approximate this cheaply.

## 02. Implementation: the latency lab server

**demo/server.js**

```js
// server.js - Express API with per-request timing and injected slow requests
import express from "express";
import fs from "node:fs";
import { summary } from "./percentiles.js";
const app = express();
const samples = [];                                   // duration of every request (ms)

app.use((req, res, next) => {                         // timing middleware
  const start = process.hrtime.bigint();
  res.on("finish", () => {
    if (req.path !== "/stats") samples.push(Number(process.hrtime.bigint() - start) / 1e6);
  });
  next();
});

const sleep = ms => new Promise(r => setTimeout(r, ms));
function backendDelay() {                             // simulated backend call (injected)
  const r = Math.random();
  if (r < 0.01) return 200 + Math.random() * 100;    // 1%  very slow: 200-300 ms
  if (r < 0.05) return 50 + Math.random() * 30;      // 4%  slow:      50-80 ms
  return 5 + Math.random() * 5;                      // 95% fast:      5-10 ms
}

app.get("/item", async (req, res) => {                // one backend call
  await sleep(backendDelay());
  res.json({ ok: true });
});

app.get("/fanout", async (req, res) => {              // n backend calls in parallel
  const n = Number(req.query.n || 10);
  await Promise.all(Array.from({ length: n }, () => sleep(backendDelay())));
  res.json({ calls: n });
});

app.get("/stats", (req, res) => {                     // our own percentiles
  fs.writeFileSync("samples-" + (req.query.name || "run") + ".json", JSON.stringify(samples));
  res.json(summary(samples));
  samples.length = 0;
});

app.listen(4000, () => console.log("latency lab on http://localhost:4000"));
```

| Line | What it does |
|---|---|
| **6** | Every request's duration (ms) goes into this array. |
| **8–14** | **Timing middleware**: `process.hrtime.bigint()` (nanosecond clock) at the start; on the response `finish` event, push the elapsed time. |
| **17–22** | **Injected** backend delay: 95% 5–10 ms, 4% 50–80 ms, 1% 200–300 ms. A simulation of a DB or service call, not a real one. |
| **24–27** | `/item`: one backend call per request. |
| **29–33** | `/fanout?n=10`: n backend calls in **parallel**; the response waits for the slowest. |
| **35–39** | `/stats`: save the raw samples and return avg/p50/p95/p99/max, then reset. |

**demo/percentiles.js**

```js
// percentiles.js - compute avg / p50 / p95 / p99 from raw samples
export function percentile(sorted, p) {
  // nearest-rank: the value below which p% of samples fall
  const rank = Math.ceil((p / 100) * sorted.length);
  return sorted[Math.max(0, rank - 1)];
}

export function summary(samples) {
  const s = [...samples].sort((a, b) => a - b);
  const avg = s.reduce((a, b) => a + b, 0) / s.length;
  const r = x => Math.round(x * 10) / 10;
  return { count: s.length, avg: r(avg), p50: r(percentile(s, 50)), p95: r(percentile(s, 95)),
           p99: r(percentile(s, 99)), max: r(s[s.length - 1]) };
}
```

| Line | What it does |
|---|---|
| **2–6** | Nearest-rank percentile on a **sorted** array. |
| **8–14** | Sort a copy, compute the average, and round to 0.1 ms. |

## 03. Real results: one backend call

```console
$ autocannon -c 10 -d 10 http://localhost:4000/item
┌─────────┬──────┬──────┬───────┬───────┬─────────┬──────────┬────────┐
│ Stat    │ 2.5% │ 50%  │ 97.5% │ 99%   │ Avg     │ Stdev    │ Max    │
├─────────┼──────┼──────┼───────┼───────┼─────────┼──────────┼────────┤
│ Latency │ 4 ms │ 7 ms │ 69 ms │ 79 ms │ 11.3 ms │ 26.03 ms │ 296 ms │
└─────────┴──────┴──────┴───────┴───────┴─────────┴──────────┴────────┘
┌───────────┬────────┬────────┬────────┬────────┬────────┬─────────┬────────┐
│ Stat      │ 1%     │ 2.5%   │ 50%    │ 97.5%  │ Avg    │ Stdev   │ Min    │
├───────────┼────────┼────────┼────────┼────────┼────────┼─────────┼────────┤
│ Req/Sec   │ 741    │ 741    │ 847    │ 915    │ 844.91 │ 50.83   │ 741    │
└───────────┴────────┴────────┴────────┴────────┴────────┴─────────┴────────┘
9k requests in 11.02s, 2.28 MB read
```

```console
$ curl localhost:4000/stats  (our middleware)
{"count":9298,"avg":11.7,"p50":7.3,"p95":10.2,"p99":79.6,"max":296.7}
```

```console
$ node analyze.js samples-item.json
requests: 9298
avg 11.7 ms | p50 7.3 | p95 10.2 | p99 79.6 | max 296.7
requests slower than the average: 4.8%
<= 10 ms   #########################################################     8792
<= 20 ms   #                                                             65
<= 50 ms   #                                                             5
<= 100 ms  ###                                                           347
<= 200 ms  #                                                             2
<= 400 ms  #                                                             87
```

|  | autocannon | our middleware |
|---|---|---|
| requests | ~9k in 10 s | 9298 |
| avg | 11.3 ms | 11.7 ms |
| p50 | 7 ms | 7.3 ms |
| p95 | n/a (prints 97.5%: 69 ms) | 10.2 ms |
| p99 | 79 ms | 79.6 ms |
| max | 296 ms | 296.7 ms |
| throughput | 844.91 req/s avg |  |

> [!WARNING]
> **The average lies:** Average 11.7 ms is **higher than the median** (7.3 ms), yet only **4.8%** of requests were slower than it. p99 (79.6 ms) is ≈11× the median, and the average does not show that tail at all.

## 04. Tail latency amplification (fan-out)

```mermaid
flowchart LR
    U[User request] --> G[API gateway / page]
    G --> S1[svc 1: 8 ms]
    G --> S2[svc 2: 7 ms]
    G --> S3[svc 3: 260 ms - slow!]
    G --> S4[svc 4: 9 ms]
    S1 & S2 & S3 & S4 --> W[Wait for ALL = 260 ms]
```

*With parallel calls, the user waits for the slowest one (illustrative numbers).*

**demo/fanout-sim.js**

```js
// fanout-sim.js - tail latency amplification (simulation with real random sampling)
const TRIALS = 100000;
const SLOW = 0.01;                                    // each backend call: 1% chance of being slow

for (const n of [1, 5, 10, 50, 100]) {
  let slowUsers = 0;
  for (let t = 0; t < TRIALS; t++) {
    let anySlow = false;
    for (let i = 0; i < n; i++) if (Math.random() < SLOW) { anySlow = true; break; }
    if (anySlow) slowUsers++;                         // user waits for the slowest call
  }
  const measured = (100 * slowUsers / TRIALS).toFixed(1);
  const formula = (100 * (1 - (1 - SLOW) ** n)).toFixed(1);
  console.log("fan-out " + String(n).padStart(3) + ": " + measured.padStart(5) + "% of user requests hit a slow call  (formula 1-0.99^n = " + formula + "%)");
}
```

| Line | What it does |
|---|---|
| **2–3** | 100,000 simulated user requests; each backend call is slow with probability 1%. |
| **5–11** | For each fan-out n, a user request is slow if **any** of its n calls is slow. |
| **12–14** | Compare the measured share with the formula `1 − 0.99^n`. |

| Fan-out n | Measured (simulation) | Formula 1 − 0.99ⁿ |
|---|---|---|
| 1 | 1.0% | 1.0% |
| 5 | 4.9% | 4.9% |
| 10 | 9.6% | 9.6% |
| 50 | 39.4% | 39.5% |
| 100 | 63.4% | 63.4% |

### Measured on the real server: /item vs /fanout?n=10

```console
$ autocannon -c 10 -d 10 'http://localhost:4000/fanout?n=10'
┌─────────┬──────┬──────┬────────┬────────┬──────────┬──────────┬────────┐
│ Stat    │ 2.5% │ 50%  │ 97.5%  │ 99%    │ Avg      │ Stdev    │ Max    │
├─────────┼──────┼──────┼────────┼────────┼──────────┼──────────┼────────┤
│ Latency │ 8 ms │ 9 ms │ 273 ms │ 289 ms │ 49.27 ms │ 70.83 ms │ 300 ms │
└─────────┴──────┴──────┴────────┴────────┴──────────┴──────────┴────────┘
┌───────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ Stat      │ 1%      │ 2.5%    │ 50%     │ 97.5%   │ Avg     │ Stdev   │ Min     │
├───────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ Req/Sec   │ 186     │ 186     │ 194     │ 221     │ 199.6   │ 12.06   │ 186     │
└───────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
2k requests in 10.01s, 491 kB read
```

| Metric (our middleware) | /item (1 call) | /fanout?n=10 |
|---|---|---|
| avg | 11.7 ms | 49.6 ms |
| p50 | 7.3 ms | 9.7 ms |
| p95 | 10.2 ms | 252.7 ms |
| p99 | 79.6 ms | 289.8 ms |
| max | 296.7 ms | 300 ms |
| slower than avg | 4.8% | 40.7% |
| throughput (autocannon) | 844.91 req/s | 199.6 req/s |

> [!TIP]
> **Fixes for tail latency:** Fewer calls per request (batch, denormalise), **timeouts** with fallbacks, **hedged requests** (send a second copy if the first is slow), caching, and isolating slow dependencies. "Your backend's p99 becomes your user's median" once fan-out is around 70+ calls.

## 05. Week 1 Request timing lab: implementation

**demo/users-server.js**

```js
// users-server.js - Week 1 lab: timing middleware + fake DB delay + SQLite store
import express from "express";
import { store } from "./store.js";
const app = express();
app.use(express.json());
const DB_DELAY = Number(process.env.DB_DELAY || 0);   // fake extra DB latency (ms)
const LOG = process.env.LOG === "1";

app.use((req, res, next) => {                         // timing middleware
  const start = process.hrtime.bigint();
  res.on("finish", () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    if (LOG) console.log(req.method, req.originalUrl, res.statusCode, ms.toFixed(1) + " ms");
  });
  next();
});

const db = async fn => { if (DB_DELAY) await new Promise(r => setTimeout(r, DB_DELAY)); return fn(); };

app.post("/users", async (req, res) => res.status(201).json(await db(() => store.add(req.body))));
app.get("/users", async (req, res) => res.json(await db(() => store.list())));
app.get("/users/:id", async (req, res) => {
  const u = await db(() => store.get(Number(req.params.id)));
  if (!u) return res.status(404).json({ error: "Not found" });
  res.json(u);
});

app.listen(4100, () => console.log("users API on 4100, DB_DELAY=" + DB_DELAY + " ms"));
```

| Line | What it does |
|---|---|
| **6–7** | `DB_DELAY` = fake extra latency per DB call (ms); `LOG=1` prints each request. |
| **9–16** | Timing middleware: method, URL, status and time for every request. |
| **18** | `db(fn)`: wait `DB_DELAY` ms (like a network hop to a remote DB), then run the query. |
| **20–26** | Routes call the SQLite `store` instead of Lesson 1's `Map`; 404 if not found. |

```console
$ LOG=1 DB_DELAY=100 node users-server.js   # then: curl /users/1 ; curl /users/999 ; curl /users
users API on 4100, DB_DELAY=100 ms
GET /users/1 200 104.1 ms
GET /users/999 404 101.4 ms
GET /users 200 101.3 ms
```

**demo/store.js**

```js
// store.js - replaces Lesson 1's in-memory Map with a SQLite file
import { DatabaseSync } from "node:sqlite";
const db = new DatabaseSync("users.db");
db.exec("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT)");

const insert = db.prepare("INSERT INTO users (name, email) VALUES (?, ?)");
const byId = db.prepare("SELECT * FROM users WHERE id = ?");
const all = db.prepare("SELECT * FROM users ORDER BY id");

export const store = {
  add: ({ name, email = null }) => byId.get(insert.run(name, email).lastInsertRowid),
  get: id => byId.get(id),
  list: () => all.all(),
};
```

| Line | What it does |
|---|---|
| **2–4** | Built-in `node:sqlite` (Node 22.5+): open `users.db` and create the table once. |
| **6–8** | **Prepared statements**: parsed once, reused; `?` placeholders prevent SQL injection. |
| **10–14** | Same small API the routes use: add / get / list. |

## 06. Lab results: fake DB delay vs throughput

| Run (GET /users/1, 5 s) | Connections | p50 | p99 | avg req/s |
|---|---|---|---|---|
| DB_DELAY=0 | 10 | 0 ms | 1 ms | 24,929.6 |
| DB_DELAY=100 | 10 | 101 ms | 108 ms | 98 |
| DB_DELAY=100 | 50 | 101 ms | 147 ms | 480 |

```console
$ DB_DELAY=100  autocannon -c 10 -d 5 http://localhost:4100/users/1
┌─────────┬────────┬────────┬────────┬────────┬───────────┬─────────┬────────┐
│ Stat    │ 2.5%   │ 50%    │ 97.5%  │ 99%    │ Avg       │ Stdev   │ Max    │
├─────────┼────────┼────────┼────────┼────────┼───────────┼─────────┼────────┤
│ Latency │ 100 ms │ 101 ms │ 103 ms │ 108 ms │ 101.07 ms │ 1.26 ms │ 108 ms │
└─────────┴────────┴────────┴────────┴────────┴───────────┴─────────┴────────┘
┌───────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┬─────────┐
│ Stat      │ 1%      │ 2.5%    │ 50%     │ 97.5%   │ Avg     │ Stdev   │ Min     │
├───────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┼─────────┤
│ Req/Sec   │ 90      │ 90      │ 100     │ 100     │ 98      │ 4       │ 90      │
└───────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┴─────────┘
500 requests in 5.02s, 141 kB read
```

> [!NOTE]
> **Little's law:** **throughput = concurrency ÷ latency**. 10 connections ÷ 0.1 s = 100 req/s (measured 98); 50 ÷ 0.1 s = 500 req/s (measured 480). Without the delay the same server did 24,929.6 req/s: a slow dependency caps throughput unless you add concurrency (more connections, more instances, async work, caching).

Note: autocannon reports latency in whole milliseconds, so the no-delay run shows 0–1 ms.

### Map → SQLite: survives a restart

| Step | SQLite server (users-server.js) | Lesson 1 Map server (map-server.js) |
|---|---|---|
| POST 2 users | `{"id":1,"name":"Aakash","email":null} {"id":2,"name":"Riya","email":null}` | `{"id":"1","name":"Aakash"} {"id":"2","name":"Riya"}` |
| restart, GET /users | `[{"id":1,"name":"Aakash","email":null},{"id":2,"name":"Riya","email":null}]` | `[]` (data lost) |

> [!TIP]
> **Why it matters:** Memory is fast but forgets on every deploy or crash, and is not shared between servers. A database survives restarts and can be shared by many app servers, which you need before you can scale horizontally.

## 07. Key takeaways

- Measure every request (timing middleware, `hrtime`, `finish` event).
- Report **p50, p95, p99** (and max), not just the average.
- Fan-out amplifies the tail: P(slow) = 1 − (1 − p)ⁿ.
- Little's law: throughput = concurrency ÷ latency; slow dependencies cap throughput.
- Persist state in a database, not process memory.

> [!IMPORTANT]
> **Homework:** **A page calls 20 services in parallel, and each has a p99 of 500 ms. Roughly what share of page loads wait at least 500 ms, and what would you do about it?** Work it out before checking the Answers page.

## 08. Key terms

| Term | Meaning |
|---|---|
| **Latency** | Time from request sent to response received. |
| **Throughput** | Requests completed per second. |
| **Percentile (pN)** | Value below which N% of samples fall. |
| **Median (p50)** | The middle value. |
| **Tail latency** | The slow end of the distribution (p99, p99.9, max). |
| **SLO** | Service level objective, e.g. "p99 < 200 ms over 30 days". |
| **Fan-out** | One request calling many backends. |
| **Hedged request** | Sending a duplicate request if the first is slow, then using whichever answers first. |
| **Little's law** | L = λ × W: concurrency = throughput × latency. |
| **Timing middleware** | Code that wraps every request to measure its duration. |
| **autocannon** | Node HTTP load-testing tool. |
| **Prepared statement** | Pre-parsed SQL with placeholders; fast and injection-safe. |

## 09. Self-check questions

1. Why was our average (11.7 ms) higher than the median (7.3 ms)?
2. Why did the fan-out p50 barely change while p95/p99 jumped?
3. With 1% slow calls, what share of requests with fan-out 50 hit a slow call?
4. With a 100 ms DB call and 10 connections, what is the maximum throughput? Why?
5. Name two reasons to move from an in-memory Map to a database.

> [!NOTE]
> **Week 1 complete:** You now have the foundations: client–server flow, TCP/UDP/TLS, HTTP versions and caching, DNS, and latency measurement. Week 2 builds on these.

---

## Answers

### Homework (model answer)

1. Each service is ≥ 500 ms in 1% of calls, so P(page waits ≥ 500 ms) = 1 − 0.99²⁰ ≈ **18%**, nearly **1 in 5** page loads (assuming independent services).
2. So the page's p80 is about the services' p99. Fixes: **reduce fan-out** (aggregate, batch, cache responses), set **timeouts** with fallbacks or partial rendering, use **hedged requests** for idempotent reads, make slow services faster (indexes, caching), and render non-critical parts asynchronously.
3. Measure the page end to end with percentiles, not only each service.

### Self-check hints

1. A few 200–300 ms requests pull the sum up; most requests are about 7 ms.
2. Most requests still have all-fast calls (p50); but 1 − 0.99¹⁰ ≈ 9.6% hit a very slow call and ≈40% hit at least a 50–80 ms call.
3. ≈ 39.5% (simulation measured 39.4%).
4. ≈ 10 ÷ 0.1 s = 100 req/s, because each connection waits 100 ms per request (Little's law).
5. Data survives restarts and deploys; it can be shared by many server instances (plus queries, indexes, transactions).
