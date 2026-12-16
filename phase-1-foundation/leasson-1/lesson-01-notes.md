# What is System Design? + the client–server model

**System Design · Lesson 1 of 69 · Phase 1 Foundations**

> How the pieces of an app fit together, how one request travels from the browser to the database and back, and why latency, throughput and cost are always traded against each other.

- 🎬 **Video:** [lesson-01-what-is-system-design.mp4](../../assets/phase-1/week-1/lesson-01-what-is-system-design.mp4)
- 💻 **Demo code:** [demo/server.js](./demo/server.js)
- 📄 **PDF version:** [lesson-01-notes.pdf](./lesson-01-notes.pdf)
- Notes for Aakash Lakade

<video src="../../assets/phase-1/week-1/lesson-01-what-is-system-design.mp4" controls width="100%"></video>

[Open or download the video](../../assets/phase-1/week-1/lesson-01-what-is-system-design.mp4) if it does not play in the preview.

## Contents

1. [What system design is](#01-what-system-design-is)
2. [The client–server model](#02-the-clientserver-model)
3. [Life of a request](#03-life-of-a-request)
4. [Latency vs throughput](#04-latency-vs-throughput)
5. [Implementation: the smallest system](#05-implementation-the-smallest-system)
6. [Real demo results](#06-real-demo-results)
7. [Why the in-memory Map breaks in production](#07-why-the-in-memory-map-breaks-in-production)
8. [Key terms](#08-key-terms)
9. [Self-check questions](#09-self-check-questions)
10. [Answers](#answers)

---

## 01. What system design is

- **System design** means deciding how the pieces of an app (clients, servers, databases, caches, queues…) fit together so it stays **fast**, **cheap** and **reliable** as users grow.
- **Code** answers: *"How does this function work?"* **System design** answers: *"What happens when 1 lakh users hit this at once?"*
- Every design is a set of **trade-offs**. There is no perfect design, only one that fits your traffic, budget and reliability needs.

## 02. The client–server model

```mermaid
flowchart LR
    C["Client<br/>Browser · React / Next.js"] -- "HTTP request" --> S["Server<br/>Node.js · Express API"]
    S -- "query" --> D[("Database<br/>MongoDB / Postgres")]
    D -. "data" .-> S
    S -. "HTTP response" .-> C
```

*Request goes in → response comes out. Every big system (Instagram, Swiggy…) is this idea with many more boxes in between.*

- **Client**: your browser running a React / Next.js app. It *sends requests*.
- **Server**: e.g. a Node.js + Express API. It runs your logic.
- **Database**: e.g. MongoDB / Postgres. It stores data so it survives restarts.
- Later lessons add boxes in between: load balancers, caches (Redis), CDNs, queues and replicas.

## 03. Life of a request

```mermaid
sequenceDiagram
    autonumber
    participant B as Browser (React app)
    participant DNS as DNS resolver
    participant S as Server (Express)
    participant DB as Database
    B->>DNS: DNS lookup: api.example.com? (~30 ms*)
    DNS-->>B: IP address
    B->>S: TCP handshake SYN / SYN-ACK / ACK (~25 ms*)
    B->>S: TLS handshake for HTTPS (~35 ms*)
    B->>S: HTTP request GET /users/1 (~20 ms*)
    Note over S: Server handler runs your route code (~5 ms*)
    S->>DB: DB read (~15 ms*)
    DB-->>S: user row
    S-->>B: HTTP response 200 JSON (~20 ms*)
    Note over B,DB: Total ≈ 150 ms* = latency (*illustrative example values)
```

| # | Step | What happens | Example time* |
|---|---|---|---|
| 1 | **DNS lookup** | Browser turns a domain name (e.g. api.example.com) into an IP address. | 30 ms |
| 2 | **TCP handshake** | Opens a reliable connection with the server (SYN → SYN-ACK → ACK). | 25 ms |
| 3 | **TLS handshake** | Sets up encryption so the connection is HTTPS. | 35 ms |
| 4 | **HTTP request** | The actual request (method, path, headers, body) travels to the server. | 20 ms |
| 5 | **Server handler** | Your Express route code runs. | 5 ms |
| 6 | **DB read** | The handler reads or writes data in the database. | 15 ms |
| 7 | **Response** | The JSON/HTML response travels back to the browser. | 20 ms |
| | **Total** | Start to finish = **latency** | **150 ms** |

*\* Illustrative example values only, not measurements. Real numbers depend on distance, network and hardware.*

> [!TIP]
> **Key idea:** Every hop adds time. The total time from start to finish is **latency**. To make a system faster, **remove hops** (e.g. reuse connections, cache data) or **make each hop shorter** (e.g. a CDN closer to users, an indexed DB query).

## 04. Latency vs throughput

| | Latency | Throughput |
|---|---|---|
| **What** | How long **one** request takes | How many requests the system handles **every second** |
| **Unit** | milliseconds per request | requests per second (req/sec) |
| **Better** | Lower ↓ | Higher ↑ |
| **Reported as** | average and percentiles (p50, p97.5, p99, max) | average / min / percentiles per second |

- They **compete**: pushing more requests through at once makes requests queue, so each one can wait longer (latency goes up).
- Getting **both** low latency and high throughput usually costs more: more servers, more caching, more money.
- Almost every design decision trades off between **latency ⇄ throughput ⇄ cost ₹**.

## 05. Implementation: the smallest system

A complete Express API whose "database" is an in-memory JavaScript `Map`. File: `demo/server.js` (ES modules, `"type": "module"`).

```js
import express from "express";
const app = express();
app.use(express.json());
const users = new Map();

app.post("/users", (req, res) => {
  const id = String(users.size + 1);
  users.set(id, { id, ...req.body });
  res.status(201).json(users.get(id));
});

app.get("/users/:id", (req, res) => {
  const u = users.get(req.params.id);
  if (!u) return res.status(404).json({ error: "Not found" });
  res.json(u);
});

app.listen(3000, () => console.log("listening on 3000"));
```

| Line | What it does |
|---|---|
| **1–2** | Import Express and create the app. `app` is the server that receives HTTP requests. |
| **3** | `express.json()` middleware parses JSON request bodies into `req.body`. Without it `req.body` is `undefined`. |
| **4** | Our "database": a `Map` that lives in the Node process's **memory (RAM)**. This is the weak point of the whole design. |
| **6** | `POST /users`: route for creating a user. |
| **7** | Makes a new id from the Map's size (`"1"`, `"2"`…). Simple, but unsafe if users are ever deleted or if there are several servers. |
| **8** | Stores the user: the id plus every field from the JSON body (spread `...req.body`). |
| **9** | Replies **201 Created** with the stored user. |
| **12–13** | `GET /users/:id`: `:id` is a route parameter, read through `req.params.id`, and the user is looked up in the Map. |
| **14** | If the user is missing, return early with **404 Not Found** and a JSON error. |
| **15** | Otherwise reply 200 with the user. |
| **18** | Start listening on port **3000** and log once ready. |

> [!NOTE]
> **Try it yourself:** `npm i express` → `node server.js` → in another terminal run the curl commands below, then `npx autocannon -c 50 -d 5 localhost:3000/users/1`.

## 06. Real demo results

Every value below was captured from real runs on the box (client and server on the **same machine**, so no internet hops). These are the same runs shown in the video.

### curl requests

| Request | Real response | Meaning |
|---|---|---|
| <code>POST /users</code> with <code>{"name":"Aakash","role":"dev"}</code> | <code>{"id":"1","name":"Aakash","role":"dev"}</code> | 201 Created, id "1" assigned |
| <code>GET /users/1</code> | <code>{"id":"1","name":"Aakash","role":"dev"}</code> | 200 OK, user found in the Map |
| <code>GET /users/42</code> | <code>HTTP/1.1 404 Not Found<br>{"error":"Not found"}</code> | 404, the user does not exist |
| <code>curl -w %{time_total}</code> on <code>GET /users/1</code> | <code>status=200 time_total=0.000786s</code> | **0.79 ms** latency on localhost |

```console
$ curl -s -o /dev/null -w 'status=%{http_code} time_total=%{time_total}s\n' localhost:3000/users/1
status=200 time_total=0.000786s
```

### Load test: autocannon (50 connections, 5 s)

```console
$ npx autocannon -c 50 -d 5 localhost:3000/users/1
```

| Metric | Real value | What it tells you |
|---|---|---|
| Throughput, avg | **34,225.6 req/s** | Requests handled per second (min 28,438, 50th percentile 35,551) |
| Latency, avg | **1.08 ms** | Typical time per request under load (p50 1 ms, p99 3 ms) |
| Latency, max | **45 ms** | Slowest request: tail latency matters to real users |
| Total requests | **171k** | in 5.02s (46.9 MB read) |

<details><summary>Full raw autocannon output</summary>

```text
Running 5s test @ http://localhost:3000/users/1
50 connections


┌─────────┬──────┬──────┬───────┬──────┬─────────┬─────────┬───────┐
│ Stat    │ 2.5% │ 50%  │ 97.5% │ 99%  │ Avg     │ Stdev   │ Max   │
├─────────┼──────┼──────┼───────┼──────┼─────────┼─────────┼───────┤
│ Latency │ 1 ms │ 1 ms │ 2 ms  │ 3 ms │ 1.08 ms │ 0.91 ms │ 45 ms │
└─────────┴──────┴──────┴───────┴──────┴─────────┴─────────┴───────┘
┌───────────┬─────────┬─────────┬─────────┬─────────┬──────────┬──────────┬─────────┐
│ Stat      │ 1%      │ 2.5%    │ 50%     │ 97.5%   │ Avg      │ Stdev    │ Min     │
├───────────┼─────────┼─────────┼─────────┼─────────┼──────────┼──────────┼─────────┤
│ Req/Sec   │ 28,447  │ 28,447  │ 35,551  │ 36,031  │ 34,225.6 │ 2,906.82 │ 28,438  │
├───────────┼─────────┼─────────┼─────────┼─────────┼──────────┼──────────┼─────────┤
│ Bytes/Sec │ 7.79 MB │ 7.79 MB │ 9.74 MB │ 9.87 MB │ 9.38 MB  │ 796 kB   │ 7.79 MB │
└───────────┴─────────┴─────────┴─────────┴─────────┴──────────┴──────────┴─────────┘

Req/Bytes counts sampled once per second.
# of samples: 5

171k requests in 5.02s, 46.9 MB read
```

</details>

> [!TIP]
> **Reading the numbers:** A tiny Express server on one machine handled about **34,225.6** requests per second (throughput) at about **1.08 ms** each (latency). Over the real internet each request would also pay DNS + TCP + TLS + distance, so tens to hundreds of ms.

### Restart test

```console
# stop the server (Ctrl+C), then start it again
$ node server.js
listening on 3000

$ curl -s localhost:3000/users/1
{"error":"Not found"}
```

User 1 was created a moment earlier, but after the restart the server answers `{"error":"Not found"}`. **The data is gone.**

## 07. Why the in-memory Map breaks in production

- The `Map` lives inside **one Node process's RAM**. When the process stops, everything in it disappears, as the restart test showed.
- There is **only one server**. If it goes down, the whole app goes down with it.
- RAM is limited: millions of users will not fit inside one process.

Fixing these problems is what **scaling** is about. That is Lesson 2.

> [!IMPORTANT]
> **📝 Homework:** Name two problems with storing users in a `Map` in production.
> Write your answer before looking at the [Answers](#answers) at the end.

## 08. Key terms

| Term | Meaning |
|---|---|
| **System design** | Deciding how an app's components fit together to meet speed, cost and reliability goals at scale. |
| **Client** | The program that sends requests (browser, mobile app, React frontend). |
| **Server** | The program that receives requests and runs logic (e.g. Node/Express). |
| **Database** | Durable storage for data (MongoDB, Postgres…). |
| **DNS** | Domain Name System: turns a domain name into an IP address. |
| **TCP handshake** | 3-step exchange (SYN, SYN-ACK, ACK) that opens a reliable connection. |
| **TLS** | Encryption layer that turns HTTP into HTTPS. |
| **Hop** | One step a request passes through; each adds time. |
| **Latency** | Time for one request, in ms. Lower is better. |
| **Throughput** | Requests handled per second. Higher is better. |
| **Percentile (p99)** | 99% of requests were faster than this value; shows tail latency. |
| **Status codes** | 201 Created, 200 OK, 404 Not Found. |
| **In-memory storage** | Data kept in process RAM; fast but lost on restart. |
| **Single point of failure** | One component whose failure takes down the whole system. |
| **Load test** | Firing many requests (e.g. autocannon) to measure throughput and latency. |

## 09. Self-check questions

1. List the 7 steps of a request, from typing a URL to seeing the response. Which of them could a CDN or connection reuse make shorter?
2. Explain latency and throughput in one sentence each. Which number in the autocannon table is which?
3. Why can raising throughput (more concurrent requests) make latency worse on the same server?
4. Why did `curl` measure under 1 ms here, while a real user in another city would see much more?
5. What does the restart test prove about where data should live?

> [!NOTE]
> **Coming next: Lesson 2, Scaling.** Vertical vs horizontal scaling, load balancers, and **stateless servers**: we move the data out of the server so we can run many copies of it behind a load balancer and survive one crashing.

---

## Answers

### Homework (model answer)

**Q: Name two problems with storing users in a Map in production.** Any two of these are good answers. A strong answer names several and says why:

1. **Data lost on restart or crash.** The Map lives in process RAM, so a deploy, restart or crash wipes every user (our restart test proved it).
2. **No persistence / durability.** Nothing is written to disk or a database, so there are no backups and no recovery.
3. **Single point of failure.** One process holds all the data. If it dies, the app and its data are gone.
4. **Memory limits.** RAM is finite (and Node's heap is limited by default). Millions of users will not fit, and a large heap also slows garbage collection.
5. **Can't scale horizontally.** If you run 2+ servers behind a load balancer, **each has its own Map**. A user created on server A shows up as 404 on server B, so the servers are stateful and out of sync.
6. **No concurrency safety across processes.** With multiple processes (cluster mode / PM2), ids like `String(users.size + 1)` collide, and there are no transactions or locks.

> [!TIP]
> **The fix (preview):** Move state out of the server into a shared, durable store (MongoDB/Postgres, with Redis for cache). Then servers become **stateless** and you can run many of them. That is Lesson 2.

### Self-check hints

1. DNS → TCP → TLS → HTTP request → handler → DB → response. A CDN shortens the distance; keep-alive / connection reuse skips TCP+TLS on later requests.
2. Latency: time per request (autocannon "Latency" row, 1.08 ms avg). Throughput: requests per second ("Req/Sec" row, 34,225.6 avg).
3. One server has limited CPU. Extra requests wait in a queue, so each waits longer.
4. Same machine: no DNS, no long network path, no TLS. A remote user pays all of those plus distance.
5. Data must live outside the process, in a durable shared store.
