# HTTP/1.1 vs HTTP/2 vs HTTP/3, keep-alive, status codes, headers

**System Design · Lesson 3 of 69 · Phase 1 Foundations · Week 1**

> What actually changes between HTTP versions, why reusing connections (keep-alive, multiplexing) is a big performance win, how to read headers, and how status codes and caching headers (ETag/304, Cache-Control) let clients skip work.

- 🎬 **Video:** [lesson-03-http-versions-keepalive.mp4](../../assets/phase-1/week-1/lesson-03-http-versions-keepalive.mp4)
- **Demo code:** [demo/](./demo/)
- **PDF:** [lesson-03-notes.pdf](./lesson-03-notes.pdf)
- **Markdown:** [lesson-03-notes.md](./lesson-03-notes.md)
- Notes for Aakash Lakade

<video src="../../assets/phase-1/week-1/lesson-03-http-versions-keepalive.mp4" controls width="100%"></video>

[Open or download the video](../../assets/phase-1/week-1/lesson-03-http-versions-keepalive.mp4) if it does not play in the preview.

## Contents

1. [HTTP versions at a glance](#01-http-versions-at-a-glance)
2. [Anatomy of an HTTP message](#02-anatomy-of-an-http-message)
3. [Status code families](#03-status-code-families)
4. [Implementation: server with caching headers](#04-implementation-server-with-caching-headers)
5. [Real demo results](#05-real-demo-results)
6. [HTTP/3 and QUIC (concept)](#06-http3-and-quic-concept)
7. [Key takeaways](#07-key-takeaways)
8. [Key terms](#08-key-terms)
9. [Self-check questions](#09-self-check-questions)
10. [Answers](#answers)

---

## 01. HTTP versions at a glance

|  | HTTP/1.1 | HTTP/2 | HTTP/3 |
|---|---|---|---|
| Transport | TCP (+TLS) | TCP + TLS (h2) | QUIC over UDP (TLS 1.3 built in) |
| Format | Text | Binary frames | Binary frames |
| Requests per connection | One at a time | Many streams, multiplexed | Many streams, independent |
| Header compression | No | HPACK | QPACK |
| Head-of-line blocking | Per connection | At the TCP level (one lost packet stalls all streams) | Only the affected stream |
| Typical browser connections/site | ~6 | 1 | 1 |

```mermaid
flowchart TB
    subgraph H1["HTTP/1.1: 3 requests, 3 connections"]
      direction LR
      B1[Browser] -->|conn 1: GET /a| S1[Server]
      B1 -->|conn 2: GET /b| S1
      B1 -->|conn 3: GET /c| S1
    end
    subgraph H2["HTTP/2: 3 streams, 1 connection"]
      direction LR
      B2[Browser] ==>|"one TCP+TLS conn: streams 1, 3, 5"| S2[Server]
    end
```

*HTTP/2 multiplexes many requests over one connection, so there are fewer handshakes.*

## 02. Anatomy of an HTTP message

```console
$ curl -v http://localhost:5000/product
> GET /product HTTP/1.1
> Host: localhost:5000
> User-Agent: curl/8.14.1
> Accept: */*
< HTTP/1.1 200 OK
< Cache-Control: public, max-age=60
< ETag: "542166e9f66f"
< Content-Type: application/json
< Date: Wed, 16 Dec 2026 07:25:39 GMT
< Connection: keep-alive
< Keep-Alive: timeout=5
< Content-Length: 39
{ [39 bytes data]
{"id":1,"name":"Keyboard","price":1499}
```

| Part | Example (real) | Meaning |
|---|---|---|
| Request line | `GET /product HTTP/1.1` | Method, path, version |
| Request headers | `Host`, `User-Agent`, `Accept` | Who you are calling, which client, what format you accept |
| Status line | `HTTP/1.1 200 OK` | Version, status code, reason |
| Cache-Control | `public, max-age=60` | Anyone may cache it for 60 s |
| ETag | `"542166e9f66f"` | Fingerprint of this version of the content |
| Connection / Keep-Alive | `keep-alive`, `timeout=5` | TCP connection stays open for reuse (5 s idle) |

## 03. Status code families

| Family | Meaning | Common codes |
|---|---|---|
| **2xx** | Success | 200 OK · 201 Created · 204 No Content |
| **3xx** | Go elsewhere / use cache | 301 Moved Permanently · 302 Found · 304 Not Modified |
| **4xx** | Client's fault | 400 Bad Request · 401 Unauthorized · 403 Forbidden · 404 Not Found · 429 Too Many Requests |
| **5xx** | Server's fault | 500 Internal Error · 502 Bad Gateway · 503 Unavailable · 504 Gateway Timeout |

```console
$ for each url: curl -s -o /dev/null -w '%{http_code}  %{method} %{url_effective}'
200  GET http://localhost:5000/
201  POST http://localhost:5000/users
301  GET http://localhost:5000/old-page
404  GET http://localhost:5000/nope
500  GET http://localhost:5000/boom
```

> [!TIP]
> **Why it matters for system design:** Retries, alerts and caches all depend on the family. Retry 503/504 (with backoff), never blindly retry 400/404, alert on a rising 5xx rate, and only cache successful or 304 responses.

## 04. Implementation: server with caching headers

**demo/server.js**

```js
import http from "node:http";
import crypto from "node:crypto";

const product = JSON.stringify({ id: 1, name: "Keyboard", price: 1499 });
const etag = '"' + crypto.createHash("sha1").update(product).digest("hex").slice(0, 12) + '"';
let connections = 0;

const server = http.createServer((req, res) => {
  if (req.url === "/product") {
    res.setHeader("Cache-Control", "public, max-age=60");
    res.setHeader("ETag", etag);
    if (req.headers["if-none-match"] === etag) { res.statusCode = 304; return res.end(); }
    res.setHeader("Content-Type", "application/json");
    return res.end(product);
  }
  if (req.url === "/users" && req.method === "POST") { res.statusCode = 201; return res.end('{"id":7}'); }
  if (req.url === "/old-page") { res.writeHead(301, { Location: "/product" }); return res.end(); }
  if (req.url === "/boom") { res.statusCode = 500; return res.end('{"error":"server bug"}'); }
  if (req.url === "/") return res.end("ok");
  res.statusCode = 404; res.end('{"error":"not found"}');
});

server.on("connection", () => connections++);
server.keepAliveTimeout = 5000;
server.listen(5000, () => console.log("HTTP/1.1 server on 5000"));
process.on("SIGINT", () => { console.log("TCP connections opened:", connections); process.exit(0); });
```

| Line | What it does |
|---|---|
| **4–5** | The **ETag** is a short SHA-1 hash of the response body. Same content gives the same ETag. |
| **9–10** | `Cache-Control: public, max-age=60`: browsers and CDNs may reuse it for 60 s without asking. |
| **11** | **Conditional request**: if the client's `If-None-Match` equals the current ETag, reply **304** with no body. |
| **15** | `POST /users` returns **201 Created**. |
| **16** | **301** plus a `Location` header redirects to the new URL. |
| **17–19** | **500** for a server bug, `/` gives 200, everything else gives **404**. |
| **22** | Count TCP connections, so keep-alive becomes visible. |
| **23** | Idle keep-alive connections are closed after 5 s. |

**demo/bench-keepalive.js**

```js
// Sends N sequential requests, with and without keep-alive, and reports the time
import http from "node:http";
import https from "node:https";

const [proto, port, N = 500] = [process.argv[2], Number(process.argv[3]), Number(process.argv[4] || 500)];
const lib = proto === "https" ? https : http;

function get(agent) {
  return new Promise((resolve, reject) => {
    lib.get({ host: "127.0.0.1", port, path: "/", agent, rejectUnauthorized: false }, (res) => {
      res.resume(); res.on("end", resolve);
    }).on("error", reject);
  });
}

for (const keepAlive of [false, true]) {
  const agent = new lib.Agent({ keepAlive, maxSockets: 1 });
  const t0 = performance.now();
  for (let i = 0; i < N; i++) await get(agent);
  const ms = performance.now() - t0;
  console.log(proto, "keepAlive=" + keepAlive, N, "requests:", ms.toFixed(0), "ms total,", (ms / N).toFixed(3), "ms/request");
  agent.destroy();
}
```

| Line | What it does |
|---|---|
| **8–14** | One GET, using whatever `Agent` (connection pool) we pass in. |
| **16–17** | `new Agent({ keepAlive, maxSockets: 1 })`: with `keepAlive:false` every request opens and closes a new connection. |
| **19** | Requests are **sequential** (await each one), so only connection setup differs between runs. |

**demo/server-h2.js**

```js
import http2 from "node:http2";
import fs from "node:fs";

const server = http2.createSecureServer({
  key: fs.readFileSync("key.pem"),
  cert: fs.readFileSync("cert.pem"),
  allowHTTP1: true, // fall back to HTTP/1.1 for old clients
});
let sessions = 0;
server.on("session", () => sessions++);

server.on("request", (req, res) => {
  res.end("hello over HTTP/" + req.httpVersion + "\n");
});

server.listen(5443, () => console.log("HTTP/2 (TLS) server on 5443"));
process.on("SIGINT", () => { console.log("TLS connections opened:", sessions); process.exit(0); });
```

| Line | What it does |
|---|---|
| **4–8** | `http2.createSecureServer`: browsers only speak HTTP/2 over TLS. `allowHTTP1` lets old clients fall back. |
| **10** | A **session** = one TLS connection that carries many streams. |
| **12–14** | Same request/response API as `http`; `req.httpVersion` is "2.0". |

## 05. Real demo results

All captured on the box (box (Linux, Node v24.22.3)) on localhost unless noted.

### ETag and 304 Not Modified

| Request | Real status | Body |
|---|---|---|
| 1st: `curl -i /product` | `HTTP/1.1 200 OK` | 39 bytes |
| 2nd: with `If-None-Match: "542166e9f66f"` | `HTTP/1.1 304 Not Modified` | 0 bytes |

### Keep-alive vs a new connection per request

| Protocol | Requests | New connection each time | Keep-alive | Speed-up |
|---|---|---|---|---|
| HTTP | 500 | 162 ms (0.324 ms/req) | 59 ms (0.118 ms/req) | 2.7× |
| HTTPS | 300 | 580 ms (1.934 ms/req) | 50 ms (0.167 ms/req) | 11.6× |

Server-side connection counters: HTTP server saw **501 TCP connections** (500 + 1); HTTPS server saw **301 TLS connections** (300 without keep-alive + 1 with). On a real network every one of those would also cost round trips.

```console
$ node bench-keepalive.js https 5444 300
https keepAlive=false 300 requests: 580 ms total, 1.934 ms/request
https keepAlive=true 300 requests: 50 ms total, 0.167 ms/request
```

### HTTP/2: negotiation and multiplexing

```console
$ curl -kv --http2 https://localhost:5443/
* ALPN: curl offers h2,http/1.1
* ALPN: server accepted h2
* using HTTP/2
* [HTTP/2] [1] OPENED stream for https://localhost:5443/
* [HTTP/2] [1] [:method: GET]
* [HTTP/2] [1] [:scheme: https]
* [HTTP/2] [1] [:authority: localhost:5443]
* [HTTP/2] [1] [:path: /]
* [HTTP/2] [1] [user-agent: curl/8.14.1]
```

| 10 parallel requests | Real result (`count version new_connections`) | Meaning |
|---|---|---|
| HTTP/1.1 | 10 1.1 new_connections=1 | 10 transfers, each opened its own connection |
| HTTP/2 | 9 2 new_connections=0<br>1 2 new_connections=1 | 1 connection, 9 transfers reused it |

### HTTP/3 on the real internet

```console
$ curl -sI https://www.cloudflare.com | grep -iE '^(HTTP|alt-svc)'
HTTP/2 103 
HTTP/2 200 
alt-svc: h3=":443"; ma=86400
```

```console
$ curl --http3-only -m 6 https://www.cloudflare.com
version=0
exit code 28
```

> [!WARNING]
> **HTTP/3 not demoed live:** Cloudflare advertises `h3` via `alt-svc`, but outgoing UDP is blocked on this box, so `--http3-only` timed out (curl exit code 28). The normal request used HTTP/2. The HTTP/3 parts of these notes are conceptual.

## 06. HTTP/3 and QUIC (concept)

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server
    Note over C,S: TCP + TLS 1.3 = 2 RTT before the request
    C->>S: SYN
    S->>C: SYN-ACK
    C->>S: ACK + ClientHello
    S->>C: ServerHello ... Finished
    C->>S: HTTP request
    Note over C,S: QUIC (HTTP/3) = 1 RTT, or 0-RTT on resume
    C->>S: Initial (QUIC + TLS ClientHello)
    S->>C: Handshake (ServerHello ... Finished)
    C->>S: HTTP/3 request
```

*Conceptual comparison; illustrative, not measured on this box.*

- QUIC merges the transport and TLS handshakes, so it needs **1 RTT** (0-RTT when resuming).
- Streams are independent: a lost UDP packet only stalls **its** stream (no TCP head-of-line blocking).
- **Connection IDs** let a connection survive an IP change (Wi-Fi → mobile).

## 07. Key takeaways

- Connection setup is expensive: **reuse connections** (keep-alive, HTTP/2 multiplexing, connection pools).
- HTTP/2 = 1 connection, many streams; HTTP/3 removes TCP head-of-line blocking and speeds up setup.
- Use status code families correctly; they drive retries, alerts and caching.
- `Cache-Control` avoids requests entirely; `ETag`/`304` avoids re-sending unchanged bodies.

> [!IMPORTANT]
> **Homework:** **Your API returns a large product list that changes about once an hour. Which headers would you set, and what happens on the second request?** Answer before checking the Answers page.

## 08. Key terms

| Term | Meaning |
|---|---|
| **Keep-alive** | Reusing one TCP/TLS connection for many HTTP requests. |
| **Connection pool / Agent** | Client-side set of reusable connections. |
| **Multiplexing** | Many concurrent streams over one connection (HTTP/2, HTTP/3). |
| **Stream** | One request/response exchange inside an HTTP/2 or HTTP/3 connection. |
| **Head-of-line blocking** | One stuck/lost item delays everything queued behind it. |
| **HPACK / QPACK** | Header compression for HTTP/2 / HTTP/3. |
| **ALPN** | TLS extension that picks h2 or http/1.1 during the handshake. |
| **QUIC** | UDP-based transport with TLS 1.3 built in; the base of HTTP/3. |
| **alt-svc** | Response header advertising an alternative protocol/endpoint (e.g. h3). |
| **Status code** | 3-digit result: 2xx ok, 3xx redirect/cache, 4xx client error, 5xx server error. |
| **Cache-Control** | Header that says who may cache a response and for how long. |
| **ETag** | Version fingerprint of a response body. |
| **If-None-Match** | Request header carrying the cached ETag. |
| **304 Not Modified** | "Your cached copy is still valid"; no body is sent. |
| **Conditional request** | A request that only returns a body if something changed. |

## 09. Self-check questions

1. Why do browsers open about 6 connections per site with HTTP/1.1 but only 1 with HTTP/2?
2. In our benchmark, why was the keep-alive speed-up much bigger for HTTPS (11.6×) than for HTTP (2.7×)?
3. What is the difference between `Cache-Control: max-age=60` and an ETag?
4. Your service returns 503 under load. Should clients retry? How?
5. What problem does HTTP/3 solve that HTTP/2 cannot, and why?

> [!NOTE]
> **Coming next: Lesson 4, DNS:** How a name becomes an IP: recursive vs authoritative resolvers, record types (A, AAAA, CNAME, MX, TXT, NS), TTLs and caching (with a tiny DNS cache in JS), and DNS-based routing (GeoDNS, weighted).

---

## Answers

### Homework (model answer)

**Q: A large product list changes about once an hour. Which headers, and what happens on the 2nd request?**

1. Set `Cache-Control: public, max-age=300, stale-while-revalidate=60` (or a max-age you are happy to be stale for; up to 3600 if staleness is fine). Browsers/CDNs serve it **without any request** during max-age.
2. Set an `ETag` (hash or version of the list) and/or `Last-Modified`.
3. 2nd request **within max-age**: served from cache, with zero network.
4. 2nd request **after max-age**: the client sends `If-None-Match: "<etag>"`. If the list did not change, the server returns **304 Not Modified** with no body (tiny, fast). If it did change, it returns **200** with the new body and a new ETag.
5. Bonus: compress (`Content-Encoding: br/gzip`), and put a CDN in front so most requests never reach your origin. If responses differ per user, use `private` and `Vary` correctly.

### Self-check hints

1. HTTP/1.1 handles one request at a time per connection, so parallelism needs more connections. HTTP/2 multiplexes streams on one connection.
2. Each new HTTPS connection pays a TCP handshake **plus** a TLS handshake (key exchange + signature crypto). Plain HTTP only pays TCP.
3. max-age = don't even ask until it expires. ETag = when you do ask, the server can answer 304 without the body.
4. Yes, 503 is retryable: use exponential backoff + jitter and respect `Retry-After`; cap the retries to avoid a retry storm.
5. TCP head-of-line blocking: one lost packet stalls all HTTP/2 streams, because TCP delivers bytes in order. QUIC streams are independent over UDP.
