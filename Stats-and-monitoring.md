holyWisp answers two monitoring requests on its own port, `GET /health` and `GET /stats`, and writes a log to stderr. This page covers both, and how to gate a restart on `--check-config`.

The `/stats` fields are written by [`src/server/stats.c`](https://github.com/Fracital/holyWisp/blob/master/src/server/stats.c); their meaning is documented on `hw_server_stats` in [`include/holywisp/server.h`](https://github.com/Fracital/holyWisp/blob/master/include/holywisp/server.h).

## The HTTP endpoints

Both are plain HTTP requests on the same TCP port as the WebSocket upgrade (`port`, 6001 by default). Neither needs a password, an `Origin` or an upgrade, and neither is subject to `connections-limit-per-ip` or `allow-origin`, which apply to upgrades only. The method is not checked. Each reply has `Cache-Control: no-store` and `Connection: close`.

| Path | Reply |
| --- | --- |
| `/health` | `200`, `application/json`, body `{"status":"ok"}` |
| `/stats` | `200`, `application/json`, the counters below; `503` if the server has no memory to build them |
| `/webtransport.json` | With `webtransport` on: the URL and certificate hashes for a browser. See [WebTransport](WebTransport) |
| `/` | With `serve-webclient` on (the default): the built-in web client |
| anything else | `200` with the `non-ws-response` text, or `426` when that is empty |

The path is compared without its query string: `/health?probe=1` is `/health`, and so is `/stats?x` for `/stats`. Another path is not: `/healthz` and `/health/x` get the `non-ws-response` banner, also with status 200. Match the body of a health check as well as the status:

```sh
curl -fsS http://127.0.0.1:6001/health | grep -qx '{"status":"ok"}'
```

`/health` says that a worker accepted the connection and answered it. It does not test DNS, the upstream proxy or WARP; `/stats` has those.

### Who can read /stats

Anyone who can reach the port. The counters name no file, no mark, no secret and no client address, so they are safe to show, but they do show your traffic. To keep them private behind nginx, give the path its own location (see [Reverse-proxy](Reverse-proxy) for the rest of the server block):

```nginx
location = /stats {
    allow 127.0.0.1;
    deny all;
    proxy_pass http://127.0.0.1:6001;
}
```

## Reading /stats

This is the whole reply from a test server on loopback after five client connections: a short echo, a 64 MiB `--bench` run, two CONNECTs to `10.0.0.1:80` (blocked: private address) and one to a closed port. Only the histogram arrays were put on one line.

```json
{
  "uptimeSeconds": 10,
  "connections": {
    "total": 8,
    "active": 1,
    "perWorkerMin": 0,
    "perWorkerMax": 1,
    "webSocket": {
      "total": 5,
      "active": 0
    },
    "webTransport": {
      "total": 0,
      "active": 0
    },
    "httpReplies": 2
  },
  "streams": {
    "total": 5,
    "active": 0
  },
  "bytes": {
    "in": 67108872,
    "out": 67108870
  },
  "refused": {
    "connectionRate": 0,
    "connectionLimit": 0,
    "reputation": 0
  },
  "blocked": {
    "filter": 0,
    "egress": 2
  },
  "throttled": {
    "source": 0,
    "dest": 0,
    "syns": 0,
    "lookups": 0
  },
  "queueBudget": {
    "held": 0,
    "pauses": 0
  },
  "udpWarp": {
    "marked": 0,
    "direct": 0,
    "refused": 0,
    "bypassed": 0
  },
  "tcpWarp": {
    "marked": 0,
    "direct": 0,
    "refused": 0,
    "bypassed": 0
  },
  "tcpRoute": {
    "proxied": 0,
    "direct": 0
  },
  "synSignatures": 0,
  "wsClosedViolations": 0,
  "authFailures": 0,
  "dnsCacheEntries": 0,
  "reputation": {
    "sources": 1,
    "destinations": 0
  },
  "webTransport": {
    "sessions": {
      "total": 0,
      "active": 0
    },
    "handshakes": 0,
    "retries": 0,
    "refusedHandshakes": 0,
    "dropped": 0,
    "quic": {
      "sessionsEnded": 0,
      "packetsSent": 0,
      "packetsReceived": 0,
      "packetsLost": 0,
      "spuriousLost": 0,
      "bytesSent": 0,
      "bytesReceived": 0,
      "congestionEvents": 0,
      "ptos": 0,
      "srttUsSum": 0
    }
  },
  "version": "0.5.4",
  "relayPipes": 0,
  "warpState": {
    "configured": false,
    "canMark": false,
    "usable": false,
    "state": "off",
    "ageSeconds": null,
    "tunnels": {
      "v4": 0,
      "v6": 0
    }
  },
  "streamEnds": {
    "ended": {
      "voluntary": 0,
      "networkError": 0,
      "invalid": 0,
      "unreachable": 0,
      "noResponse": 0,
      "refused": 0,
      "blocked": 0,
      "throttled": 0,
      "other": 0
    },
    "failed": {
      "voluntary": 0,
      "networkError": 0,
      "invalid": 0,
      "unreachable": 0,
      "noResponse": 0,
      "refused": 1,
      "blocked": 2,
      "throttled": 0,
      "other": 0
    },
    "refused": {
      "voluntary": 0,
      "networkError": 0,
      "invalid": 0,
      "unreachable": 0,
      "noResponse": 0,
      "refused": 0,
      "blocked": 0,
      "throttled": 0,
      "other": 0
    },
    "clientClose": {
      "beforeOpen": 0,
      "afterOpen": 0
    },
    "connectionEnd": {
      "beforeOpen": 0,
      "afterOpen": 2
    }
  },
  "timing": {
    "boundsMs": [1,2,5,10,20,50,100,200,500,1000,2000,5000,10000],
    "resolve": {
      "count": 0,
      "sumUs": 0,
      "buckets": [0,0,0,0,0,0,0,0,0,0,0,0,0,0]
    },
    "tcpConnect": {
      "count": 2,
      "sumUs": 799,
      "buckets": [2,0,0,0,0,0,0,0,0,0,0,0,0,0]
    },
    "tcpFirstByte": {
      "count": 2,
      "sumUs": 647,
      "buckets": [2,0,0,0,0,0,0,0,0,0,0,0,0,0]
    },
    "proxiedConnect": {
      "count": 0,
      "sumUs": 0,
      "buckets": [0,0,0,0,0,0,0,0,0,0,0,0,0,0]
    },
    "proxiedFirstByte": {
      "count": 0,
      "sumUs": 0,
      "buckets": [0,0,0,0,0,0,0,0,0,0,0,0,0,0]
    },
    "udpFirstByte": {
      "count": 0,
      "sumUs": 0,
      "buckets": [0,0,0,0,0,0,0,0,0,0,0,0,0,0]
    }
  },
  "warpTunnels": []
}
```

Reading that reply: `connections.total` is 8 because the five Wisp clients, one earlier `/health` and one earlier `/stats` (the two `httpReplies`) and the request that read this one all count. `active` is 1: the request that read it. The 64 MiB echo is in `bytes.in` and `bytes.out`. The two blocked CONNECTs are in `blocked.egress` and in `streamEnds.failed.blocked`, the closed port in `streamEnds.failed.refused` (`0x44`), and the two streams that worked ended when their client closed its connection (`connectionEnd.afterOpen`).

### Counters and gauges

Most numbers are counters: they start at 0 when the process starts and only go up. A restart resets them, which `uptimeSeconds` going down shows. To graph a rate, take the difference between two polls. A few numbers are gauges, a value now:

- `connections.active`, `connections.perWorkerMin`, `connections.perWorkerMax`, `connections.webSocket.active`, `connections.webTransport.active`
- `streams.active`
- `queueBudget.held`
- `dnsCacheEntries`, `reputation.sources`, `reputation.destinations`
- `webTransport.sessions.active`, `webTransport.handshakes`
- `relayPipes`
- everything in `warpState`
- in each `workers` entry: `connections`, `streams`, `queuedBytes`, `loopAgeMs` (its `bytesIn` and `bytesOut` are counters)
- everything in `liveness`, `drain` and `memory`

Fields are only ever added in new versions, never renamed or moved, so a poller that reads fields by name keeps working across upgrades.

### Connections and traffic

| Field | What it counts |
| --- | --- |
| `uptimeSeconds` | Seconds since the server started |
| `version` | The running build, as `holywisp --version` prints it (a nightly carries its suffix) |
| `connections.total`, `.active` | Every accepted TCP connection and every WebTransport CONNECT, health and stats polls included |
| `connections.perWorkerMin`, `.perWorkerMax` | Connections on the least and the most loaded worker. A new connection goes to the worker with the fewest, so these stay within one of each other while connections only arrive |
| `connections.webSocket.total`, `.active` | Connections upgraded to a WebSocket (Wisp clients) |
| `connections.webTransport.total`, `.active` | WebTransport sessions (the same numbers as `webTransport.sessions`) |
| `connections.httpReplies` | Requests answered with plain HTTP: `/health`, `/stats`, pages, and refused upgrades (400, 403, 426, 429, 503) |
| `streams.total`, `.active` | Wisp streams (TCP, UDP and terminal) |
| `bytes.in` | DATA payload bytes from clients toward remotes |
| `bytes.out` | DATA payload bytes from remotes toward clients |
| `relayPipes` | Relay pipes open now (Linux). Each costs two file descriptors |

### Refusals, blocks and throttles

| Field | Counts | Caused by |
| --- | --- | --- |
| `refused.connectionRate` | Upgrades answered 429 | `connections-limit-per-ip` within `connection-window-s` |
| `refused.connectionLimit` | Upgrades answered 429 or 503, and connections closed at accept with 429 | `max-concurrent-connections-per-ip`, `max-concurrent-connections`, `max-handshakes-per-ip` |
| `refused.reputation` | Upgrades answered 403 | A client address at the strict reputation tier |
| `blocked.filter` | CONNECTs closed `0x48` | `allow-host`, `block-host`, `allow-port`, `block-port` |
| `blocked.egress` | Streams closed `0x48` | The address classes (private, loopback, link-local, reserved...) and `allow-direct-ip` |
| `throttled.source` | CONNECTs closed `0x49` | `max-connects-per-source-per-second`, and `max-streams-per-conn` (or the throttle tier's cap of 16) |
| `throttled.dest` | Streams closed `0x49` | `max-connects-per-dest-per-second` and `-per-minute` |
| `throttled.syns` | Streams closed `0x49` | `max-in-flight-syns` and `max-in-flight-syns-per-ip` |
| `throttled.lookups` | CONNECTs closed `0x49` | `max-pending-lookups-per-ip` |
| `synSignatures` | Clients closed for the SYN-flood signature | `syn-signature` |
| `wsClosedViolations` | Clients closed after `ws-close-after-violations` violations | |
| `authFailures` | Failed v2 logins: a wrong password, or none where `password-required` is on | |
| `queueBudget.held` | Bytes now held of `server-queue-max`, counted in whole MiB per connection | |
| `queueBudget.pauses` | Times a connection was paused for `server-queue-max` or `server-queue-max-per-ip` | |
| `dnsCacheEntries` | Names in the DNS cache now | |
| `reputation.sources`, `.destinations` | Addresses and destinations the reputation table tracks now | |

[Security-and-limits](Security-and-limits) explains each limit. A refusal caused by a limit every client shares (`throttled.dest`, the server-wide SYN cap) is counted here and not held against the client.

### Why streams ended

`streamEnds` counts every stream end by the close reason the server sent, in three groups:

| Group | Streams that |
| --- | --- |
| `ended` | Were open and were closed by the server: the remote ended (`voluntary`, `0x02`), a network error (`0x03`), a full queue (`0x49`) |
| `failed` | Were closed by the server before they opened: resolving, the egress policy, the destination limits, the dial, the proxy |
| `refused` | Were turned away at the CONNECT, before a stream existed: an invalid CONNECT, the host and port filters, the per-client limits |

Each group has one field per reason:

| Field | Close reason |
| --- | --- |
| `voluntary` | `0x02`, the remote closed |
| `networkError` | `0x03` |
| `invalid` | `0x41`, invalid CONNECT |
| `unreachable` | `0x42`, unresolvable or unreachable |
| `noResponse` | `0x43`, connect timeout |
| `refused` | `0x44`, connection refused |
| `blocked` | `0x48`, blocked by policy |
| `throttled` | `0x49`, throttled |
| `other` | `0x01` and anything else |

Ends the client made are counted apart, split by whether the stream had opened: `clientClose` for the client's own CLOSE packet and `connectionEnd` for streams that were still there when the client's connection ended. [Protocol](Protocol) lists the close reasons; [Troubleshooting](Troubleshooting) says what each one means for a user.

A rising `failed.unreachable` or `failed.noResponse` while traffic stays the same points at DNS or the uplink; a rising `failed.blocked` is clients asking for private addresses (any web page can make a browser do that); `ended.throttled` is remotes that cannot take what clients send.

### Timing histograms

`timing` holds six histograms:

| Histogram | Measures |
| --- | --- |
| `resolve` | Resolving a name, a cached one included |
| `tcpConnect` | TCP dialled here: from the first dial to open, failed addresses included |
| `tcpFirstByte` | TCP dialled here: the first byte from the remote, from the later of open and the client's first DATA |
| `proxiedConnect` | TCP through `proxy`: the same as `tcpConnect`, the proxy's handshake included |
| `proxiedFirstByte` | TCP through `proxy`: the same as `tcpFirstByte` |
| `udpFirstByte` | UDP: the first datagram from the remote |

Each has `count`, `sumUs` (the sum in microseconds) and 14 `buckets`. Bucket `i` counts the times up to `boundsMs[i]` milliseconds (inclusive) and above the bound before it; the last bucket counts everything over 10000 ms. The mean is `sumUs / count`:

```sh
curl -s http://127.0.0.1:6001/stats | jq '.timing.tcpConnect | if .count > 0 then .sumUs / .count / 1000 else null end'
```

That prints the mean TCP connect time in milliseconds (0.3995 for the reply above).

### WebTransport

| Field | What it counts |
| --- | --- |
| `webTransport.sessions.total`, `.active` | Sessions opened, and open now |
| `webTransport.handshakes` | QUIC handshakes in progress now |
| `webTransport.retries` | Retry packets sent (past `webtransport-retry-threshold`) |
| `webTransport.refusedHandshakes` | Handshakes refused by the per-worker or per-address cap |
| `webTransport.dropped` | Datagrams for no connection, and Wisp packets in datagrams that were not UDP DATA |
| `webTransport.quic.*` | Sums over the sessions that have ended: `sessionsEnded`, `packetsSent`, `packetsReceived`, `packetsLost`, `spuriousLost`, `bytesSent`, `bytesReceived`, `congestionEvents`, `ptos`, and `srttUsSum`, the sum of each session's last smoothed RTT in microseconds |

The mean RTT of ended sessions is `srttUsSum / sessionsEnded`, and the loss rate `packetsLost / packetsSent`. [WebTransport](WebTransport) covers the listener.

### Upstream proxy and WARP

| Field | What it counts |
| --- | --- |
| `tcpRoute.proxied` | TCP streams that went through `proxy` |
| `tcpRoute.direct` | TCP streams dialled here although a proxy is set (they did not resolve into `proxy-only-to`) |
| `udpWarp.marked` | UDP streams sent through a WARP tunnel |
| `udpWarp.direct` | UDP streams sent unmarked with `udp-warp-marks` set: no usable state, or `udp-warp-fallback direct` |
| `udpWarp.refused` | UDP streams refused: no tunnel for the family and `udp-warp-fallback refuse` |
| `udpWarp.bypassed` | UDP streams to a `warp-bypass-host` name |
| `tcpWarp.marked`, `.direct`, `.refused`, `.bypassed` | The same for TCP dialled here with `tcp-warp` |
| `warpState.configured` | `udp-warp-marks` is set |
| `warpState.canMark` | The process may mark sockets (`CAP_NET_ADMIN`) |
| `warpState.usable` | Streams are being marked from the state file |
| `warpState.state` | `off` (not configured), `noCapability`, `ok`, `missing`, `unreadable`, `malformed` or `stale` (older than `udp-warp-state-max-age-s`) |
| `warpState.ageSeconds` | Seconds since the state file was last rewritten, or `null` |
| `warpState.tunnels.v4`, `.v6` | Tunnels usable now, per address family |
| `warpTunnels[]` | One entry per `udp-warp-marks` mark, in that order: `index`, `name` (the router's name for it when the state lists it now, else `null`; never the mark), `tcp.streams`, `tcp.connectFailed`, `tcp.connect` and `tcp.firstByte` histograms, `udp.streams` and a `udp.firstByte` histogram |

The state is what the workers were given at the last look, once a second. Without `CAP_NET_ADMIN`:

```json
"warpState": {"configured": true, "canMark": false, "usable": false, "state": "noCapability", "ageSeconds": null, "tunnels": {"v4": 0, "v6": 0}}
```

and with a fresh state file listing one IPv4 tunnel:

```json
"warpState": {"configured": true, "canMark": true, "usable": true, "state": "ok", "ageSeconds": 1, "tunnels": {"v4": 1, "v6": 0}}
```

[Proxies-and-WARP](Proxies-and-WARP) explains the state file.

### Workers and liveness

New in 0.5.4. The server is one process with one event loop per worker thread, and every `/stats` reply describes all of them, whichever worker answers it. From a two-worker server on loopback with `worker-watchdog-s = 60` and `drain-timeout-s = 10`, the histogram arrays on one line:

```json
"workers": [
  {
    "index": 0, "state": "running", "connections": 1, "streams": 0,
    "bytesIn": 0, "bytesOut": 0, "queuedBytes": 0, "loopAgeMs": 15,
    "loopLag": { "count": 1, "sumUs": 1000, "buckets": [1,0,0,0,0,0,0,0,0,0,0,0,0,0] }
  },
  {
    "index": 1, "state": "running", "connections": 0, "streams": 0,
    "bytesIn": 0, "bytesOut": 0, "queuedBytes": 0, "loopAgeMs": 12,
    "loopLag": { "count": 1, "sumUs": 4000, "buckets": [0,0,1,0,0,0,0,0,0,0,0,0,0,0] }
  }
],
"liveness": { "workerLoopAgeMaxMs": 15, "maintenanceAgeMs": 15, "watchdogSeconds": 60 },
"drain": { "draining": false, "leftMs": null, "timeoutSeconds": 10 },
"memory": { "cgroupBytes": 38701268992, "cgroupMaxBytes": null, "serverQueueMax": 4294967296 }
```

| Field | Meaning |
| --- | --- |
| `workers[i].state` | `starting`, `running`, `draining`, `drained` or `stopped` |
| `workers[i].connections`, `.streams` | What the worker holds now. A new connection goes to the worker with the fewest, so these stay level |
| `workers[i].bytesIn`, `.bytesOut` | Counters, as `bytes.in` and `bytes.out` but for this worker |
| `workers[i].queuedBytes` | Bytes its connections hold queued, toward their clients and toward their remotes |
| `workers[i].loopAgeMs` | Milliseconds since the worker's heartbeat, a timer due every 500 ms, last ran. A busy worker stays on time; one stuck in a callback stops it, and the age grows from then on |
| `workers[i].loopLag` | Histogram (bounds in `timing.boundsMs`) of how late each heartbeat ran: how long the loop was busy with something else first |
| `liveness.workerLoopAgeMaxMs` | The stalest worker's `loopAgeMs`: the one number for a probe |
| `liveness.maintenanceAgeMs` | Age of the maintenance thread's last round (evictions, reputation saves, file reloads), due once a second; `null` when it is not running |
| `liveness.watchdogSeconds` | `worker-watchdog-s`, 0 when off |
| `drain.draining`, `.leftMs`, `.timeoutSeconds` | Whether a drain is under way, how long it has left (`null` when not draining) and `drain-timeout-s` |
| `memory.cgroupBytes`, `.cgroupMaxBytes` | What the process's cgroup is charged, and the tightest `memory.max` over it (`null` when none, or not Linux with cgroup v2). Under systemd that is the unit's own cgroup; run from a shell, the login session's, as above |
| `memory.serverQueueMax` | The `server-queue-max` in force, after the server held it to half of `memory.max` |

`perWorkerMin` and `perWorkerMax` under `connections` remain, for pollers that read them.

[Running in production](Running-in-production) is how these fit together with the watchdog, crash reports and the drain.

### What to alert on

| Check | Why |
| --- | --- |
| `/health` fails or does not return `{"status":"ok"}` | The process is down or its workers are stuck |
| `uptimeSeconds` went down | The server restarted (systemd restarts it on failure after 2 s) |
| `warpState.usable` is `false` while `warpState.configured` is `true` | UDP goes out unmarked, and TCP dialled here with `tcp-warp` follows `tcp-warp-fallback` (refused by default). `state` says why; `stale` means the router stopped rewriting the file |
| `connections.webSocket.active` plus `connections.webTransport.active` near `max-concurrent-connections` (50000) | The server-wide connection cap is close; past it upgrades get 503 |
| `refused.connectionLimit` rising | Clients are being turned away by the connection caps; compare with the per-IP caps first |
| `queueBudget.pauses` rising | Connections are pausing for the server-wide queue budget: memory pressure from slow clients or remotes |
| `failed.unreachable` or `failed.noResponse` share of `streams.total` rising | DNS, the uplink or the proxy is failing |
| `relayPipes` high, or `accept` warnings in the log | File descriptors are running out; see [Troubleshooting](Troubleshooting) |
| `liveness.workerLoopAgeMaxMs` above 5000 | A worker's loop is stuck: its clients hang while `/health` from the others still answers. `workers[].loopAgeMs` says which. With `worker-watchdog-s` the process crashes with that thread's report and restarts |
| counts in `workers[].loopLag` buckets from 100 ms up | A worker stalls now and then, before it shows as an age |
| `liveness.maintenanceAgeMs` above 5000 | Evictions, reputation saves and file reloads have stopped |
| `memory.cgroupBytes` above 80% of `memory.cgroupMaxBytes` | The kernel's OOM killer is close; see [Running in production](Running-in-production#memory-sizing-the-unit) |
| one entry of `workers[].connections` far from the rest | Placement is not levelling connections |

A poller that keeps state can be a few lines of shell. This one prints the streams opened and the bytes relayed in the last minute:

```sh
prev=$(curl -s http://127.0.0.1:6001/stats)
sleep 60
cur=$(curl -s http://127.0.0.1:6001/stats)
jq -n --argjson a "$prev" --argjson b "$cur" \
  '{streams: ($b.streams.total - $a.streams.total), bytesOut: ($b.bytes.out - $a.bytes.out)}'
```

## Logging

The server writes its log to stderr, one line per message, each line in one `write(2)`, so lines from different worker threads never mix. Under the systemd unit the lines go to the journal:

```sh
journalctl -u holywisp -f
```

A line is a UTC timestamp with milliseconds, the level, a tag naming the part of the server, and the message:

```text
2026-11-20T00:57:19.690Z [info] server: holywisp 0.5.4 starting
2026-11-20T00:57:19.690Z [info] server: listening on *:5803 with 2 workers, flood protection on, reputation on
2026-11-20T00:57:21.239Z [info] egress: 127.0.0.1: blocked 10.0.0.1:80 (private)
2026-11-20T01:00:22.360Z [info] auth: [::ffff:127.0.0.1]:47168: bad password
```

### Levels

`log-level` sets the least severe level written (`info` by default); SIGUSR1 and SIGUSR2 change it while the server runs ([Configuration](Configuration#log-level-at-runtime)). What each level adds:

| Level | What is written |
| --- | --- |
| `error` | The server cannot do something it was configured to: a configuration refused at start, a `policy-file` that fails to load, a worker loop that failed, a WebTransport UDP bind, a certificate that does not load, `udp-warp-marks` without `CAP_NET_ADMIN` |
| `warn` | Something is wrong but the server carries on: out of file descriptors (`accept: worker N: out of file descriptors, not accepting`), a client closed after its violations, a SYN-flood match, a client or destination refused by reputation, a terminal stream asked for without a login, a WARP fallback taken, a reputation store that cannot be saved or loaded, an address or a destination rising into a higher reputation tier (one line per rise: `reputation: 203.0.113.7: entered tier warn (synSignature)`) |
| `info` | Start, `listening on`, `shutting down`; policy and WARP state changes; a client closed for `client-write-timeout-s`; a stream blocked by the egress policy or a filter, with the client address and the destination; a failed login, with the client's address; a connection from an address in the throttle tier; every failed dial with `log-blocked-dials`; one-time notes at start (`buffer-remaining` capped, `client-recv-buffer` not applied or capped by the kernel, `upload-credit` not offered) |
| `debug` | Every connection accepted and closed, every stream opened and closed with its destination, every idle close |
| `none` | Nothing |

At `info`, the log holds client addresses next to the destinations they were refused. At `debug`, it holds every destination every client opened: on a public relay, that is a record of what each client visited. Turn `debug` on for as long as you need it, and keep the log's retention short.

### Lines a client can cause

The log statements that a client can trigger at will (a blocked CONNECT, a reputation refusal, a rise into a reputation tier, a flood match, a terminal stream asked for without a login) each write at most 20 lines a second. Lines past that are counted, and the next line written from the same statement is preceded by one such as:

```text
2026-11-20T01:07:53.408Z [info] egress: 39 lines like the next were not written (at most 20 a second)
```

Every control byte in a line (below `0x20`, and `0x7f`) is written as `\xNN`, so a hostname a client sent cannot start a log line of its own or send an escape sequence to a terminal.

### What is never logged

- Passwords, and the user name a failed login tried (a password typed into the wrong field ends up there).
- The values of `trusted-proxy-secret`, `proxy-client-key-secret`, `password-user` and `webtransport-path`, in errors as anywhere else.
- The configuration file as a whole.
- The `proxy` URL, in a configuration error or at start. When the proxy's host does not resolve, the start error says `proxy: cannot resolve the proxy's host (not shown: the proxy setting may hold a secret)`, and `--check-config` says `proxy: its host does not resolve`.

## Using --check-config before a restart

`holywisp --check-config` parses a configuration, applies every check a start makes that needs no socket, and exits 0 when the server would start with it, 1 when it would not, with the reason on stderr. It binds nothing, so it runs beside the server it is about to replace. [Configuration](Configuration#checking-a-configuration) lists what it checks and what it cannot.

A deploy step that refuses to restart into a broken configuration:

```sh
#!/bin/sh
set -e
new=/etc/holywisp/holywisp.conf.new
install -m 0640 -o root -g wisp holywisp.conf "$new"
if ! holywisp --config "$new" --check-config; then
    rm -f "$new"
    exit 1
fi
mv "$new" /etc/holywisp/holywisp.conf
systemctl restart holywisp
sleep 1
curl -fsS http://127.0.0.1:6001/health
```

On success the check prints one line to stdout, `holywisp 0.5.4: configuration ok`. On failure:

```text
holywisp: configuration refused: proxy-client-key-secret must be at least 16 characters
```

Two things pass the check and can still stop or change a start: the port being taken (by any process, another `holywisp` included), and a missing `CAP_NET_ADMIN` for the WARP marks (the server starts and logs an error). The `policy-file` is loaded and checked as a start loads it, so a policy file that would keep the server from starting fails the check with `configuration refused: policy-file: ...`. While the server runs, `[info] policy: ... entries in force` in the log means an edit loaded, and `[error] policy: ... the policy in force stays` means it did not and the next restart would fail; `--check-config` tells you the same before the restart.

## Troubleshooting

| Symptom | Cause | Fix |
| --- | --- | --- |
| The health check gets the banner text instead of `{"status":"ok"}` | The URL names another path (`/healthz`, `/health/`) | Request `/health`; a query string after it is fine |
| `/stats` is reachable from the internet | It is served on the Wisp port to anyone | Deny the path at the reverse proxy |
| SIGUSR1 does nothing visible | The level was already `debug`, or two signals arrived as one | Read the `log level` line the server writes for each change; send one signal at a time |
| `warpState.state` is `noCapability` | The process lacks `CAP_NET_ADMIN` | Grant it in the unit (see [Proxies-and-WARP](Proxies-and-WARP)) or remove `udp-warp-marks` |
| `warpState.state` is `stale` | The router has not rewritten the state file for `udp-warp-state-max-age-s` | Check the router; meanwhile UDP goes out unmarked and TCP dialled here follows `tcp-warp-fallback` |
| No log lines at all | `log-level = none`, or stderr is closed | Set `log-level = info`; under systemd read `journalctl -u holywisp` |
