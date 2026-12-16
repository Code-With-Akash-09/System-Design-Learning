# DNS: resolution, TTL, record types and DNS-based routing

**System Design · Lesson 4 of 69 · Phase 1 Foundations · Week 1**

> How a name like github.com becomes an IP address: the recursive resolver walking root → TLD → authoritative, the main record types, how TTLs drive caching at every layer, and how DNS itself is used to route users (weighted, GeoDNS, failover). We query real public DNS, then build our own authoritative server, caching resolver and app-level cache in Node.

- 🎬 **Video:** [lesson-04-dns-ttl-records.mp4](../../assets/phase-1/week-1/lesson-04-dns-ttl-records.mp4)
- **Demo code:** [demo/](./demo/)
- **PDF:** [lesson-04-notes.pdf](./lesson-04-notes.pdf)
- **Markdown:** [lesson-04-notes.md](./lesson-04-notes.md)
- Notes for Aakash Lakade

<video src="../../assets/phase-1/week-1/lesson-04-dns-ttl-records.mp4" controls width="100%"></video>

[Open or download the video](../../assets/phase-1/week-1/lesson-04-dns-ttl-records.mp4) if it does not play in the preview.

## Contents

1. [Why DNS matters in system design](#01-why-dns-matters-in-system-design)
2. [How a lookup works: recursive vs authoritative](#02-how-a-lookup-works-recursive-vs-authoritative)
3. [Record types](#03-record-types)
4. [Implementation: our own authoritative DNS server](#04-implementation-our-own-authoritative-dns-server)
5. [Implementation: caching resolver and app-level cache](#05-implementation-caching-resolver-and-app-level-cache)
6. [Real demo results](#06-real-demo-results)
7. [DNS-based routing (concept)](#07-dns-based-routing-concept)
8. [Key takeaways](#08-key-takeaways)
9. [Key terms](#09-key-terms)
10. [Self-check questions](#10-self-check-questions)
11. [Answers](#answers)

---

## 01. Why DNS matters in system design

- **First step of almost every request.** No IP, no TCP connection. A slow lookup delays the first byte.
- **Heavily cached** (browser, OS, resolver, app). Changes only spread as caches expire, after up to **TTL** seconds.
- **A routing tool.** The answer can depend on who asks (GeoDNS), on weights (canary releases) or on health checks (failover).
- **A single point of failure** if you only have one provider. Big outages have been DNS outages.

> [!TIP]
> **Mental model:** DNS is a huge, distributed, cached key–value store: key = (name, type), value = records, and each record carries its own expiry (TTL).

## 02. How a lookup works: recursive vs authoritative

```mermaid
sequenceDiagram
    participant B as Browser / OS
    participant R as Recursive resolver (ISP, 8.8.8.8, 1.1.1.1)
    participant Root as Root server
    participant TLD as .com TLD server
    participant A as Authoritative (github.com NS)
    B->>B: check local cache
    B->>R: github.com A?
    R->>Root: github.com A?
    Root-->>R: ask the .com servers (referral)
    R->>TLD: github.com A?
    TLD-->>R: ask github's name servers (referral)
    R->>A: github.com A?
    A-->>R: A record + TTL (authoritative answer)
    R-->>B: IP (cached for TTL)
```

*The resolver does the walking and caches every step; next time it can skip straight to the answer.*

| Role | What it does | Example |
|---|---|---|
| Stub resolver | Library in your OS/app; asks one resolver and waits | `node:dns`, `getaddrinfo` |
| Recursive resolver | Walks the tree for you and caches answers | ISP resolver, 8.8.8.8, 1.1.1.1 |
| Root servers | Know who runs each TLD | `a–m.root-servers.net` |
| TLD servers | Know who is authoritative for each domain | `a.gtld-servers.net` for .com |
| Authoritative server | Owns the zone and gives the final answer (AA flag) | Route 53, NS1, Cloudflare DNS |

### The real chain (captured)

```console
$ node walk.js
. NS            -> l.root-servers.net., h.root-servers.net., e.root-servers.net.   (root servers)
com. NS         -> c.gtld-servers.net., g.gtld-servers.net., i.gtld-servers.net.   (TLD servers for .com)
github.com. NS  -> ns-520.awsdns-01.net., dns3.p08.nsone.net., ns-1283.awsdns-32.org.   (authoritative for github.com)
github.com. A   -> 4.187.247.160   (the final answer)
```

```console
$ dig +https @1.1.1.1 github.com A
github.com.		45	IN	A	140.82.114.3
;; Query time: 7 msec
;; SERVER: 1.1.1.1#443(1.1.1.1) (HTTPS)
```

Cloudflare answered in **7 ms** because it already had github.com cached. Note: `walk.js` asks a public resolver for each level over HTTPS; a real recursive resolver would ask the root, TLD and authoritative servers directly over UDP port 53.

## 03. Record types

| Type | Maps | Typical use |
|---|---|---|
| **A** | name → IPv4 | Point a domain at a server or load balancer |
| **AAAA** | name → IPv6 | Same for IPv6 |
| **CNAME** | name → another name | Aliases: `www` → apex, app → `xyz.vercel-dns.com` |
| **MX** | domain → mail servers + priority | Email delivery (lower number = preferred) |
| **NS** | zone → authoritative servers | Delegation: who answers for this domain |
| **TXT** | name → free text | SPF/DKIM/DMARC, domain verification |
| SRV / CAA / PTR | service / allowed CAs / reverse | Less common, good to know |

### Real records with real TTLs

| Name | Type | TTL | Data |
|---|---|---|---|
| `github.com.` | A | 60 s | `20.207.73.82` |
| `google.com.` | AAAA | 300 s | `2404:6800:4000:1010::64` |
| `google.com.` | AAAA | 300 s | `2404:6800:4000:1010::8a` |
| `www.github.com.` | CNAME | 3134 s | `github.com.` |
| `gmail.com.` | MX | 802 s | `30 alt3.gmail-smtp-in.l.google.com.` |
| `gmail.com.` | MX | 802 s | `20 alt2.gmail-smtp-in.l.google.com.` |
| `github.com.` | NS | 3498 s | `ns-1283.awsdns-32.org.` |
| `github.com.` | NS | 3498 s | `dns3.p08.nsone.net.` |
| `google.com.` | TXT | 197 s | `v=spf1 include:_spf.google.com ~all` |

> [!WARNING]
> **This box's resolver is a sandbox:** The machine used for this lesson has a sandbox resolver (`198.18.0.53`) that returns placeholder IPs in `198.18.x.x` with TTL 30, and MX/TXT lookups fail with ENODATA. So all real public records here came from DNS-over-HTTPS (dns.google, cloudflare-dns.com, 1.1.1.1). On your laptop, `dig` and `node:dns` give real answers.

```console
$ node box-resolver.js
resolver: 198.18.0.53
github.com   A 198.18.128.12  TTL 30
example.com  A 198.18.128.13  TTL 30
gmail.com    MX -> ENODATA
```

## 04. Implementation: our own authoritative DNS server

Zone `shop.test` on `127.0.0.1:5353` (UDP), built with `dgram` and the `dns-packet` npm package.

**demo/auth-server.js**

```js
// auth-server.js - a tiny AUTHORITATIVE DNS server for the zone shop.test
import dgram from "node:dgram";
import packet from "dns-packet";

const zone = {
  "shop.test":     [{ type: "A", ttl: 300, data: "10.0.0.10" },
                    { type: "MX", ttl: 300, data: { preference: 10, exchange: "mail.shop.test" } },
                    { type: "TXT", ttl: 300, data: "v=spf1 ip4:10.0.0.0/24 -all" }],
  "www.shop.test": [{ type: "CNAME", ttl: 300, data: "shop.test" }],
};
const weighted = [{ ip: "10.0.1.1", w: 80 }, { ip: "10.0.2.2", w: 20 }]; // blue 80%, green 20%
const geo = { "127.0.0.1": "10.10.0.1", "127.0.0.2": "10.20.0.1" };      // "India" vs "US"

function answer(q, from) {
  if (q.name === "api.shop.test") {               // weighted routing, short TTL
    let r = Math.random() * 100, pick = weighted[0];
    for (const x of weighted) { if (r < x.w) { pick = x; break; } r -= x.w; }
    return [{ name: q.name, type: "A", ttl: 3, data: pick.ip }];
  }
  if (q.name === "geo.shop.test")                 // GeoDNS: answer depends on who asks
    return [{ name: q.name, type: "A", ttl: 60, data: geo[from] || "10.30.0.1" }];
  const recs = zone[q.name] || [];
  return recs.filter(r => r.type === q.type || r.type === "CNAME").map(r => ({ name: q.name, ...r }));
}

const server = dgram.createSocket("udp4");
server.on("message", (msg, rinfo) => {
  const req = packet.decode(msg);
  const q = req.questions[0];
  const answers = answer(q, rinfo.address);
  console.log("query", q.type.padEnd(5), q.name.padEnd(14), "from", rinfo.address, "->", answers.map(a => JSON.stringify(a.data)).join(" ") || "NXDOMAIN");
  const res = packet.encode({ type: "response", id: req.id, flags: packet.AUTHORITATIVE_ANSWER | (answers.length ? 0 : 3),
    questions: req.questions, answers });
  server.send(res, rinfo.port, rinfo.address);
});
server.bind(5353, "127.0.0.1", () => console.log("authoritative DNS for shop.test on 127.0.0.1:5353 (UDP)"));
```

| Line | What it does |
|---|---|
| **2–3** | `dgram` gives raw UDP sockets; `dns-packet` encodes and decodes the DNS binary format. |
| **5–10** | The **zone**: A, MX and TXT for the apex, a CNAME for `www`. Each record has a TTL (300 s). |
| **11** | **Weighted pool**: 80% blue (10.0.1.1), 20% green (10.0.2.2). |
| **12** | **Geo map**: the source IP picks the answer (127.0.0.1 = pretend India, 127.0.0.2 = pretend US). |
| **15–19** | Weighted pick with a random number; TTL only 3 s so traffic shifts quickly. |
| **20–21** | GeoDNS: answer depends on `rinfo.address` (who is asking). |
| **22–23** | Normal lookup: matching records (or a CNAME) from the zone. |
| **27–30** | Decode the query and build the answers. |
| **32–34** | Reply with the **AUTHORITATIVE_ANSWER** flag; rcode 3 (NXDOMAIN) if nothing matched. |
| **36** | Listen on UDP port 5353 (53 needs root). |

**demo/resolve-local.js**

```js
// resolve-local.js - Node's dns module, pointed at OUR server
import { Resolver } from "node:dns/promises";
const r = new Resolver();
r.setServers(["127.0.0.1:5353"]);

console.log("A     shop.test     ", await r.resolve4("shop.test", { ttl: true }));
console.log("CNAME www.shop.test ", await r.resolveCname("www.shop.test"));
console.log("MX    shop.test     ", await r.resolveMx("shop.test"));
console.log("TXT   shop.test     ", await r.resolveTxt("shop.test"));
try { await r.resolve4("nope.shop.test"); } catch (e) { console.log("A     nope.shop.test ", e.code); }

// weighted routing: ask 100 times, count the answers
const count = {};
for (let i = 0; i < 100; i++) {
  const [ip] = await r.resolve4("api.shop.test");
  count[ip] = (count[ip] || 0) + 1;
}
console.log("api.shop.test x100 ", count);
```

| Line | What it does |
|---|---|
| **3–4** | A separate `Resolver` pointed at our server with `setServers`. |
| **6–9** | `resolve4 / resolveCname / resolveMx / resolveTxt`; `{ ttl: true }` also returns the TTL. |
| **10** | Unknown name: our server says NXDOMAIN, Node throws `ENOTFOUND`. |
| **13–18** | Ask for `api.shop.test` 100 times and count the answers (weighted routing). |

## 05. Implementation: caching resolver and app-level cache

**demo/caching-resolver.js**

```js
// caching-resolver.js - a RECURSIVE-style caching resolver in front of our authoritative server
import dgram from "node:dgram";
import packet from "dns-packet";

const UPSTREAM = { host: "127.0.0.1", port: 5353 };   // the authoritative server
const cache = new Map();                               // "name|type" -> { answers, expiresAt }

function askUpstream(question) {
  return new Promise(resolve => {
    const sock = dgram.createSocket("udp4");
    sock.once("message", msg => { sock.close(); resolve(packet.decode(msg).answers); });
    sock.send(packet.encode({ type: "query", id: 1, questions: [question] }), UPSTREAM.port, UPSTREAM.host);
  });
}

const server = dgram.createSocket("udp4");
server.on("message", async (msg, rinfo) => {
  const req = packet.decode(msg), q = req.questions[0], key = q.name + "|" + q.type;
  let entry = cache.get(key), how = "HIT ";
  if (!entry || entry.expiresAt <= Date.now()) {          // miss or expired
    how = "MISS";
    const answers = await askUpstream(q);
    const ttl = Math.min(...answers.map(a => a.ttl));
    entry = { answers, expiresAt: Date.now() + ttl * 1000 };
    cache.set(key, entry);
  }
  const left = Math.max(0, Math.round((entry.expiresAt - Date.now()) / 1000)); // remaining TTL
  const answers = entry.answers.map(a => ({ ...a, ttl: left }));
  console.log(how, q.name, q.type, "-> TTL left", left + "s");
  server.send(packet.encode({ type: "response", id: req.id, flags: packet.RECURSION_AVAILABLE, questions: req.questions, answers }), rinfo.port, rinfo.address);
});
server.bind(5354, "127.0.0.1", () => console.log("caching resolver on 127.0.0.1:5354 -> upstream 127.0.0.1:5353"));
```

| Line | What it does |
|---|---|
| **5–6** | Upstream = our authoritative server; cache key = `name\|type`. |
| **8–14** | On a miss, forward the question over UDP and wait for the answer. |
| **20–26** | Miss or expired: ask upstream, store with `expiresAt = now + TTL`. |
| **27–28** | On a hit, return the **remaining** TTL, which is why it counts down. |
| **30** | Reply with RECURSION_AVAILABLE (we are a resolver, not the owner). |

**demo/dns-cache.js**

```js
// dns-cache.js - a tiny DNS cache that respects TTL
import { Resolver } from "node:dns/promises";
const r = new Resolver();
r.setServers(["127.0.0.1:5353"]);

const cache = new Map(); // name -> { ip, expiresAt }

async function lookup(name) {
  const t0 = performance.now();
  const hit = cache.get(name);
  if (hit && hit.expiresAt > Date.now()) return { ip: hit.ip, how: "HIT ", ms: performance.now() - t0 };
  const [rec] = await r.resolve4(name, { ttl: true });   // ask the DNS server
  cache.set(name, { ip: rec.address, expiresAt: Date.now() + rec.ttl * 1000 });
  return { ip: rec.address, how: "MISS", ms: performance.now() - t0, ttl: rec.ttl };
}

const start = Date.now();
for (const waitMs of [0, 0, 1000, 1000, 1200, 0]) {
  await new Promise(res => setTimeout(res, waitMs));
  const x = await lookup("api.shop.test");
  const t = ((Date.now() - start) / 1000).toFixed(1);
  console.log("t=" + t + "s", x.how, x.ip.padEnd(9), x.ms.toFixed(3) + " ms", x.ttl ? "(TTL " + x.ttl + "s)" : "");
}
```

| Line | What it does |
|---|---|
| **6** | In-process cache: `name → { ip, expiresAt }`. |
| **11** | **Hit** if present and not expired: no network at all. |
| **12–13** | **Miss**: ask DNS, store with expiry from the record's own TTL. |
| **18** | Lookups at t = 0, 0, 1, 2, 3.2, 3.2 s; the record has TTL 3 s. |

## 06. Real demo results

### Node's dns module against our server

```console
$ node resolve-local.js
A     shop.test      [ { address: '10.0.0.10', ttl: 300 } ]
CNAME www.shop.test  [ 'shop.test' ]
MX    shop.test      [ { exchange: 'mail.shop.test', priority: 10, type: 'MX' } ]
TXT   shop.test      [ [ 'v=spf1 ip4:10.0.0.0/24 -all' ] ]
A     nope.shop.test  ENOTFOUND
api.shop.test x100  { '10.0.1.1': 78, '10.0.2.2': 22 }
```

```console
$ dig @127.0.0.1 -p 5353 www.shop.test A
;; flags: qr aa; QUERY: 1, ANSWER: 1, AUTHORITY: 0, ADDITIONAL: 0
www.shop.test.		300	IN	CNAME	shop.test.
```

The `aa` flag = authoritative answer, straight from the zone's owner.

### TTL counting down in a cache

| Query (2 s apart) | Resolver log | TTL returned |
|---|---|---|
| 1st | MISS (asked authoritative) | 300 s |
| 2nd | HIT | 298 s |
| 3rd | HIT | 296 s |

```console
$ node ttl-countdown.js
13:10:31 www.github.com CNAME github.com.  TTL = 3133 s
13:10:34 www.github.com CNAME github.com.  TTL = 3600 s
13:10:37 www.github.com CNAME github.com.  TTL = 3414 s
13:10:40 www.github.com CNAME github.com.  TTL = 3411 s
```

Real public resolver: TTL values 3133 → 3600 → 3414 → 3411. They jump because dns.google is many separate caches behind one anycast IP; the last two come from the same cache and count down normally.

### App-level DNS cache

```console
$ node dns-cache.js
t=0.0s MISS 10.0.1.1  0.672 ms (TTL 3s)
t=0.0s HIT  10.0.1.1  0.008 ms 
t=1.0s HIT  10.0.1.1  0.025 ms 
t=2.0s HIT  10.0.1.1  0.027 ms 
t=3.2s MISS 10.0.1.1  0.841 ms (TTL 3s)
t=3.2s HIT  10.0.1.1  0.005 ms
```

| Lookup | Real time | Why |
|---|---|---|
| 1st (MISS) | 0.672 ms | UDP round trip to our local DNS server |
| 2nd (HIT) | 0.008 ms | Read from a Map, ≈84× faster |
| at 3.2 s (MISS) | 0.841 ms | TTL of 3 s expired, so ask again |

> [!TIP]
> **Localhost vs real network:** These misses are on localhost. On a real network an uncached lookup often costs 10–100 ms (illustrative), so caching matters even more, but always respect the TTL or you will keep using dead IPs.

### DNS-based routing

| Demo | Configured | Real result |
|---|---|---|
| Weighted (`api.shop.test`, 100 queries) | 80% blue / 20% green | blue 78 · green 22 |
| GeoDNS (`geo.shop.test`) | 127.0.0.1 = "India", 127.0.0.2 = "US" (pretend) | from 127.0.0.1 ("India"): 10.10.0.1 from 127.0.0.2 ("US"): 10.20.0.1 |
| Real: github.com A, 5 queries to dns.google | GitHub's own routing | 3 different IPs (20.207.73.82, 4.187.247.160, 4.186.157.192), TTL 60 s |

```console
$ 5x  ask dns.google: github.com A
20.207.73.82     TTL 60
4.187.247.160    TTL 60
4.187.247.160    TTL 60
20.207.73.82     TTL 60
4.186.157.192    TTL 60
```

## 07. DNS-based routing (concept)

```mermaid
flowchart LR
    U1[User in Mumbai] --> R{{DNS: api.example.com}}
    U2[User in Virginia] --> R
    R -->|GeoDNS: nearest| M[ap-south-1 LB]
    R -->|GeoDNS: nearest| V[us-east-1 LB]
    R -.->|weighted 5%| C[canary v2]
    R -.->|health check failed: removed| X[unhealthy region]
```

*Routing policies such as Route 53 geolocation, latency, weighted and failover records. Concept diagram.*

- **Weighted**: send x% to a new version or region (canary, gradual migration).
- **Geo / latency-based**: send users to the nearest or fastest region.
- **Failover**: health checks remove a dead endpoint from answers.
- **Limits**: clients and resolvers cache for the TTL (some ignore it), so DNS routing is coarse and slow to react. Use short TTLs (30–60 s) on records you may move, and load balancers for fast, per-request decisions.

## 08. Key takeaways

- Recursive resolver walks root → TLD → authoritative and caches every step.
- Know the record types: A, AAAA, CNAME, MX, NS, TXT.
- TTL = how long anyone may cache an answer. **Lower it before a migration**, raise it again after.
- Cache DNS in apps (Node does not cache by default), but respect the TTL.
- DNS can route by weight, location and health, but coarsely, because of caching.

> [!IMPORTANT]
> **Homework:** **You are moving your API to a new server tomorrow. What do you do with the TTL today, and why?** Write your plan before checking the Answers page.

## 09. Key terms

| Term | Meaning |
|---|---|
| **DNS** | Distributed system that maps names to records (IPs, mail servers, text). |
| **Stub resolver** | The client library in your OS/app that asks a resolver. |
| **Recursive resolver** | Server that walks the DNS tree for clients and caches answers. |
| **Root / TLD servers** | Top of the tree: they refer you to the next level down. |
| **Authoritative server** | Owns a zone and gives final answers (AA flag). |
| **Zone** | The set of records a server is authoritative for (e.g. shop.test). |
| **Referral** | "I don't know, ask these servers" response. |
| **TTL** | Seconds an answer may be cached. |
| **NXDOMAIN** | "This name does not exist" (rcode 3). |
| **CNAME** | Alias to another name. |
| **MX priority** | Lower number = preferred mail server. |
| **GeoDNS** | Answer chosen by the client's location. |
| **Weighted routing** | Answers returned in configured proportions. |
| **Anycast** | Many servers share one IP; the network routes you to a nearby one. |
| **DoH** | DNS over HTTPS: DNS queries inside HTTPS requests. |

## 10. Self-check questions

1. What is the difference between a recursive resolver and an authoritative server?
2. Why did `www.github.com` have a much longer TTL than `github.com`'s A record?
3. Our caching resolver returned TTL 300, then 298, then 296. Why does it go down?
4. Why is DNS-based failover slower than load-balancer failover?
5. Why did asking dns.google the same question give TTLs that jumped up and down?

> [!NOTE]
> **Coming next: Lesson 5, latency percentiles:** Why the average lies and p99 matters: timing middleware in Express, real p50/p95/p99 from autocannon, tail-latency amplification with fan-out, plus the Week 1 Request timing lab (fake 100 ms DB delay, Map → SQLite store).

---

## Answers

### Homework (model answer)

1. **Days before** (at least one old TTL ahead): lower the TTL on the record, e.g. 3600 s → 60 s. Caches still hold the old value for up to the *old* TTL, so wait that long.
2. **Migration day**: bring up the new server, test it directly by IP or with a hosts-file entry, then change the A/CNAME record. Within about 60 s most clients use the new IP.
3. **Keep the old server running** for a while (some resolvers and apps ignore TTLs), and watch its traffic drop to near zero.
4. **After it is stable**: raise the TTL again (e.g. 3600 s) to reduce DNS load and lookup latency.
5. Better still: put a load balancer or CDN in front with a stable name, so future moves need no DNS change at all.

### Self-check hints

1. Recursive = asks on your behalf and caches; authoritative = owns the zone and has the real answer.
2. GitHub keeps its A record short (60 s) so it can move traffic between IPs/regions; the alias itself rarely changes.
3. The cache stores an expiry time and returns the remaining seconds.
4. Clients and resolvers cache the old answer for up to the TTL (and some ignore TTLs); a load balancer decides per request.
5. One anycast IP is many servers, each with its own cache filled at different times.
