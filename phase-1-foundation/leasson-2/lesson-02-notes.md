# TCP vs UDP, handshakes and TLS

**System Design · Lesson 2 of 69 · Phase 1 Foundations · Week 1**

> How bytes actually travel: TCP's reliable, ordered connection versus UDP's fire-and-forget datagrams, what the 3-way handshake and the TLS 1.3 handshake cost, and how to measure both.

- 🎬 **Video:** [lesson-02-tcp-udp-tls.mp4](../../assets/phase-1/week-1/lesson-02-tcp-udp-tls.mp4)
- **Demo code:** [demo/](./demo/)
- **PDF:** [lesson-02-notes.pdf](./lesson-02-notes.pdf)
- **Markdown:** [lesson-02-notes.md](./lesson-02-notes.md)
- Notes for Aakash Lakade

<video src="../../assets/phase-1/week-1/lesson-02-tcp-udp-tls.mp4" controls width="100%"></video>

[Open or download the video](../../assets/phase-1/week-1/lesson-02-tcp-udp-tls.mp4) if it does not play in the preview.

## Contents

1. [TCP vs UDP](#01-tcp-vs-udp)
2. [The TCP 3-way handshake](#02-the-tcp-3-way-handshake)
3. [TLS 1.3 on top of TCP](#03-tls-13-on-top-of-tcp)
4. [Implementation: TCP echo server and client](#04-implementation-tcp-echo-server-and-client)
5. [Implementation: UDP and a simulated bad network](#05-implementation-udp-and-a-simulated-bad-network)
6. [Implementation: HTTPS server with a self-signed certificate](#06-implementation-https-server-with-a-self-signed-certificate)
7. [Real demo results](#07-real-demo-results)
8. [Key takeaways](#08-key-takeaways)
9. [Key terms](#09-key-terms)
10. [Self-check questions](#10-self-check-questions)
11. [Answers](#answers)

---

## 01. TCP vs UDP

|  | TCP | UDP |
|---|---|---|
| Connection | Yes: 3-way handshake first | No: just send datagrams |
| Delivery | Guaranteed: lost segments are retransmitted | Best effort: may be lost |
| Order | In order (every byte numbered) | May arrive out of order |
| Overhead | Higher (handshake, ACKs, congestion control) | Very low |
| Used by | HTTP/1.1, HTTP/2, SSH, databases, email | DNS, video calls, games, streaming, HTTP/3 (QUIC) |

- Use **TCP** when every byte must arrive correctly and in order (web pages, APIs, payments).
- Use **UDP** when speed matters more than perfection. In real-time media a **late packet is often worse than a lost one**.
- UDP apps that need some reliability build it themselves on top (QUIC/HTTP/3 does exactly this).

## 02. The TCP 3-way handshake

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (port 4000)
    C->>S: SYN (my starting sequence number)
    S->>C: SYN-ACK (ok + my sequence number)
    C->>S: ACK (connection open)
    C->>S: data, e.g. GET /users/1
    Note over C,S: 1 round trip (RTT) before the first byte of data
```

*The handshake costs one full round trip before any data can flow.*

- **SYN** = synchronise: the client proposes a starting sequence number.
- **SYN-ACK**: the server acknowledges it and sends its own sequence number.
- **ACK**: the client acknowledges, and the connection is open.
- Cost = **1 RTT**. A server 80 ms away (*illustrative*) adds 80 ms just to say hello, which is why **connection reuse** (keep-alive, pooling) matters.

## 03. TLS 1.3 on top of TCP

```mermaid
sequenceDiagram
    participant C as Client
    participant S as Server (key + certificate)
    Note over C,S: TCP handshake already done (1 RTT)
    C->>S: Client Hello (ciphers + key share)
    S->>C: Server Hello + Certificate + CertificateVerify + Finished
    Note over C,S: both derive the same session keys (never sent)
    C->>S: Finished
    C->>S: encrypted HTTP request
```

*TLS 1.3 adds one more round trip after TCP. TLS 1.2 needed two.*

- **Encryption**: nobody in between can read or change the traffic.
- **Identity**: the certificate, signed by a trusted CA, proves the server is who it claims to be.
- **Key exchange** (e.g. X25519): both sides compute the same secret without ever sending it.
- Total before the first HTTPS byte: TCP (1 RTT) + TLS 1.3 (1 RTT) = **2 RTT**. Resumption/0-RTT and HTTP/3 reduce this.

## 04. Implementation: TCP echo server and client

**demo/tcp-server.js**

```js
import net from "node:net";

const server = net.createServer((socket) => {
  console.log("client connected:", socket.remotePort);
  socket.on("data", (chunk) => socket.write("echo: " + chunk));
  socket.on("end", () => console.log("client left:", socket.remotePort));
});

server.listen(4000, () => console.log("TCP echo server on 4000"));
```

| Line | What it does |
|---|---|
| **3** | `net.createServer` runs the callback once per **TCP connection** (after the kernel completes the handshake). |
| **5** | Echo: write back every chunk received, prefixed with `echo: `. |
| **9** | Listen on port 4000. |

**demo/tcp-client.js**

```js
import net from "node:net";

const port = Number(process.argv[2] || 4000);
const count = Number(process.argv[3] || 5);
const t0 = performance.now();
const socket = net.connect(port, "127.0.0.1");

socket.on("connect", () => {
  console.log("connected in", (performance.now() - t0).toFixed(3), "ms");
  for (let i = 1; i <= count; i++) socket.write("msg " + i + "\n");
  socket.end();
});

let got = "", failed = false;
socket.on("data", (d) => (got += d));
socket.on("close", () => {
  if (failed) return;
  const lines = got.trim().split("\n").map((l) => l.replace("echo: ", ""));
  console.log("received", lines.length + "/" + count, "in order:", lines.join(", "));
});
socket.on("error", (e) => { failed = true; console.log("error:", e.code); });
```

| Line | What it does |
|---|---|
| **6** | `net.connect` asks the kernel to open a TCP connection, which sends the SYN. |
| **8–10** | `'connect'` fires when the 3-way handshake is complete, so we print the elapsed time. |
| **11** | Write N messages as one byte stream; TCP keeps them in order. |
| **12** | `end()` sends FIN: we are done writing. |
| **15–21** | Collect the echoes and, on close, print how many arrived and in what order. |
| **22** | `ECONNREFUSED` if nobody listens: TCP tells you immediately. |

## 05. Implementation: UDP and a simulated bad network

**demo/udp-client.js**

```js
import dgram from "node:dgram";

const port = Number(process.argv[2] || 4001);
const sock = dgram.createSocket("udp4");
let sent = 0;
for (let i = 1; i <= 20; i++) {
  sock.send("msg " + i, port, "127.0.0.1", (err) => {
    sent++;
    if (err) console.log("error:", err.code);
    if (sent === 20) { console.log("sent 20 datagrams to port", port, "- no error, no handshake"); sock.close(); }
  });
}
```

| Line | What it does |
|---|---|
| **3** | `dgram` socket: no connect step at all. |
| **6** | Each `send` is an independent datagram. The callback only means *handed to the OS*, not *delivered*. |

**demo/lossy-relay.js**

```js
// SIMULATED bad network: forwards UDP 4002 -> 4001,
// drops ~25% of datagrams and adds 0-60 ms random delay (so some arrive out of order)
import dgram from "node:dgram";

const relay = dgram.createSocket("udp4");
relay.on("message", (msg) => {
  if (Math.random() < 0.25) return console.log("relay dropped:", String(msg));
  setTimeout(() => relay.send(msg, 4001, "127.0.0.1"), Math.random() * 60);
});
relay.bind(4002, () => console.log("lossy relay on 4002 -> 4001"));
```

| Line | What it does |
|---|---|
| **7** | Drops about 25% of datagrams (**simulated** loss; the box has no netem). |
| **8** | Random 0–60 ms delay, so datagrams overtake each other (reordering). |

## 06. Implementation: HTTPS server with a self-signed certificate

```console
$ openssl req -x509 -newkey ec -pkeyopt ec_paramgen_curve:prime256v1 -nodes \
  -keyout key.pem -out cert.pem -days 30 -subj /CN=localhost
created key.pem + cert.pem
```

**demo/https-server.js**

```js
import https from "node:https";
import fs from "node:fs";

const options = {
  key: fs.readFileSync("key.pem"),   // private key (keep secret)
  cert: fs.readFileSync("cert.pem"), // self-signed certificate
};

https.createServer(options, (req, res) => {
  res.end("hello over TLS (" + req.socket.getProtocol() + ")\n");
}).listen(4443, () => console.log("HTTPS server on 4443"));
```

| Line | What it does |
|---|---|
| **4–7** | TLS needs a **private key** (secret) and a **certificate** (public, contains the public key). |
| **9** | `https.createServer` = TCP + TLS handshake + HTTP. |
| **10** | `req.socket.getProtocol()` reports the negotiated TLS version. |

## 07. Real demo results

All captured on the box (box (Linux, Node v24.22.3)). Loopback traffic never leaves the machine, so times are tiny.

### TCP

| Test | Real output | Meaning |
|---|---|---|
| 5 messages | connected in 2.263 ms<br>received 5/5 in order: msg 1, msg 2, msg 3, msg 4, msg 5 | Complete and in order |
| 20 messages | received 20/20 in order: msg 1, msg 2, msg 3, msg 4, msg 5, … | All 20, in order |
| Port with no listener | error: ECONNREFUSED | TCP reports failure immediately |

```console
$ sudo tcpdump -i lo -nn -ttt -c 3 'tcp port 4000'   # seq/win/options trimmed
 00:00:00.000000 IP 127.0.0.1.50572 > 127.0.0.1.4000: Flags [S], length 0
 00:00:00.000016 IP 127.0.0.1.4000 > 127.0.0.1.50572: Flags [S.], ack 4118721522, length 0
 00:00:00.000013 IP 127.0.0.1.50572 > 127.0.0.1.4000: Flags [.], ack 1, length 0
```

Three packets: **[S]** SYN → **[S.]** SYN-ACK → **[.]** ACK. Gaps between packets (`-ttt`): 16 µs and 13 µs, so the whole handshake took ≈ **0.029 ms** on loopback. (Node's own `connected in` figure, 2.263 ms, also includes JavaScript and event-loop overhead.)

### UDP

| Test | Real output | Meaning |
|---|---|---|
| Send to port 4999 (nobody listening) | sent 20 datagrams to port 4999 - no error, no handshake | No error: sender never knows |
| Direct on localhost | received 20/20: 1, 2, 3, 4, 5, 6, 7, 8, 9, 10, 11, 12, 13, 14, 15, 16, 17, 18, 19, 20 | Loopback: nothing lost |
| Through lossy relay (**simulated** 25% loss + jitter) | received 15/20: 13, 15, 18, 2, 4, 20, 12, 7, 5, 10, 3, 11, 16, 19, 6<br>missing: 1, 8, 9, 14, 17<br>in order? false | Lost and reordered; UDP does not fix it |

### TLS handshake (curl -vk, filtered)

```console
$ curl -vk https://localhost:4443/
* ALPN: curl offers h2,http/1.1
* TLSv1.3 (OUT), TLS handshake, Client hello (1):
* TLSv1.3 (IN), TLS handshake, Server hello (2):
* TLSv1.3 (IN), TLS change cipher, Change cipher spec (1):
* TLSv1.3 (IN), TLS handshake, Encrypted Extensions (8):
* TLSv1.3 (IN), TLS handshake, Certificate (11):
* TLSv1.3 (IN), TLS handshake, CERT verify (15):
* TLSv1.3 (IN), TLS handshake, Finished (20):
* TLSv1.3 (OUT), TLS change cipher, Change cipher spec (1):
* TLSv1.3 (OUT), TLS handshake, Finished (20):
* SSL connection using TLSv1.3 / TLS_AES_256_GCM_SHA384 / X25519MLKEM768 / id-ecPublicKey
* ALPN: server accepted http/1.1
*  subject: CN=localhost
* Connected to localhost (::1) port 4443
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
* TLSv1.3 (IN), TLS handshake, Newsession Ticket (4):
< HTTP/1.1 200 OK
hello over TLS (TLSv1.3)
```

```console
$ openssl s_client -connect localhost:4443 -brief
Connecting to ::1
CONNECTION ESTABLISHED
Protocol version: TLSv1.3
Ciphersuite: TLS_AES_256_GCM_SHA384
Peer certificate: CN=localhost
Hash used: SHA256
Signature type: ecdsa_secp256r1_sha256
Verification error: self-signed certificate
Negotiated TLS1.3 group: X25519MLKEM768
```

### Timing: curl -w time_connect vs time_appconnect

| Target | TCP connected | TLS done | Total |
|---|---|---|---|
| localhost:4443 (self-signed) | 0.12 ms | 3.14 ms | 3.55 ms |
| example.com | 1.13 ms* | 19.05 ms | 31.43 ms |
| www.google.com | 0.78 ms* | 18.50 ms | 99.52 ms |
| github.com | 0.81 ms* | 1165.67 ms | 3194.42 ms |

> [!WARNING]
> **Why TCP connect is ~1 ms for real websites here:** *On this box a transparent network proxy answers the TCP handshake locally, so `time_connect` is not the real distance to the server. The TLS handshake is end-to-end (the real certificate is verified), so `time_appconnect` does include the trip to the real server. On your own laptop both numbers reflect the real network.

> [!TIP]
> **Reading the numbers:** On localhost TLS still took about 3.01 ms after TCP: that is pure cryptography (key exchange, signature). Against real sites the TLS step costs ≈ 19.05 ms (example.com) because it is a network round trip. **Round trips add up**, so reuse connections.

## 08. Key takeaways

- TCP = connection + reliability + ordering, paid for with a handshake RTT and some overhead.
- UDP = no connection, no guarantees; the app must handle loss and ordering if it cares.
- TLS 1.3 = encryption + identity, +1 RTT on top of TCP (TLS 1.2: +2 RTT).
- Connection reuse (keep-alive, pools) avoids paying TCP + TLS again and again. That is next lesson's topic.

> [!IMPORTANT]
> **Homework:** **Why do video calls use UDP instead of TCP, and what must the app handle by itself because of that?** Answer before checking the Answers page.

## 09. Key terms

| Term | Meaning |
|---|---|
| **TCP** | Transmission Control Protocol: connection-oriented, reliable, ordered byte stream. |
| **UDP** | User Datagram Protocol: connectionless, best-effort datagrams. |
| **Datagram** | One self-contained UDP message. |
| **Segment** | One TCP unit of data with sequence numbers. |
| **3-way handshake** | SYN, SYN-ACK, ACK: opens a TCP connection. |
| **RTT** | Round-trip time: there and back for one packet. |
| **Retransmission** | TCP re-sending data that was not acknowledged. |
| **FIN** | TCP flag meaning 'I'm done sending'. |
| **ECONNREFUSED** | Error when no process listens on the TCP port. |
| **TLS** | Transport Layer Security: encryption + identity on top of TCP. |
| **Certificate** | Public key + identity, signed by a Certificate Authority. |
| **Self-signed** | Certificate signed by itself; browsers do not trust it. |
| **Key share / X25519** | Ephemeral key-exchange data so both sides derive the same secret. |
| **ALPN** | TLS extension to agree on the HTTP version (h2, http/1.1). |
| **QUIC** | UDP-based transport with built-in TLS 1.3, used by HTTP/3. |

## 10. Self-check questions

1. Draw the TCP 3-way handshake and name each packet's flag.
2. Why did `node udp-client.js 4999` report no error, while the TCP client got ECONNREFUSED?
3. In the lossy test, 15/20 datagrams arrived. What would a TCP app have seen instead, and why?
4. Before the first HTTPS byte, how many round trips does TCP + TLS 1.3 need? And TCP + TLS 1.2?
5. Why is `time_connect` misleading on this box, and which number is trustworthy?

> [!NOTE]
> **Coming next: Lesson 3, HTTP/1.1 vs HTTP/2 vs HTTP/3:** Keep-alive and connection reuse measured for real, headers and status codes, caching with ETag/304 and Cache-Control, and how HTTP/3 runs over QUIC (UDP).

---

## Answers

### Homework (model answer)

**Q: Why do video calls use UDP instead of TCP, and what must the app handle by itself?**

1. **Latency beats completeness.** A frame that arrives 300 ms late is useless. TCP would hold back *all later data* until a lost segment is retransmitted (**head-of-line blocking**), causing freezes. UDP lets the app skip the lost packet and keep playing.
2. **No handshake per stream, low overhead.** Media can start immediately and does not wait for retransmissions.
3. **The app must handle:** packet loss (concealment, FEC/forward error correction, selective re-requests), **reordering** (sequence numbers + a jitter buffer), **timing** (timestamps, RTP), **congestion control** (adapting bitrate to the network so it is not flooded), and **encryption** (DTLS/SRTP, since there is no TLS-over-TCP).

### Self-check hints

1. Client→SYN, Server→SYN-ACK, Client→ACK.
2. UDP has no connection, so nobody reports the missing listener (only a possible ICMP 'port unreachable', which unconnected sockets ignore). TCP's SYN gets an RST, which shows up as ECONNREFUSED.
3. TCP would deliver all 20 in order: the kernel retransmits lost segments and reorders by sequence number, at the cost of extra delay.
4. TCP 1 RTT + TLS 1.3 1 RTT = 2 RTT. With TLS 1.2: 1 + 2 = 3 RTT.
5. A local proxy answers TCP, so `time_connect` ≈ 1 ms. `time_appconnect` (TLS done) includes the real trip to the server.
