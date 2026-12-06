---
layout: default
title: "One TCP port, two HTTP verdicts"
date: 2026-12-06
permalink: /devlog/20261206-one-tcp-port-two-http-verdicts/
description: "A loopback example of TCP filtering with nftables and HTTP filtering with Envoy."
---

# One TCP port, two HTTP verdicts

How can two requests to the same TCP port get different firewall verdicts? I sketched a laptop example with a plaintext HTTP client and an Envoy listener on `127.0.0.1:10000`.

## L4 · Pick the connection

```nft
table ip demo {
    chain filter_out {
        type filter hook output priority mangle; policy accept;
        ip daddr 127.0.0.1 tcp dport 8080 accept
        ip daddr 127.0.0.1 tcp dport 8081 drop
    }
    chain steer_out {
        type nat hook output priority dstnat; policy accept;
        ip daddr 127.0.0.1 tcp dport 8080 redirect to :10000
    }
}
```

A connection attempt to loopback port 8081 dies in the kernel. Port 8080 passes the filter chain, then the later NAT chain redirects the connection to Envoy. The port selects which bytes Envoy sees. Only Envoy parses them as HTTP.

## L7 · Decide per request

Inside the HTTP connection manager, my virtual host needs just two ordered routes:

```yaml
routes:
  - match: { path: "/hello" }
    direct_response: { status: 200, body: { inline_string: "hello\n" } }
  - match: { prefix: "/" }
    direct_response: { status: 403 }
```

On the same TCP connection, `GET /hello` gets a local `200` and `GET /private` gets a `403` from the catch-all route. That HTTP status is the visible difference from the kernel drop on port 8081, where the client gets no reply.
