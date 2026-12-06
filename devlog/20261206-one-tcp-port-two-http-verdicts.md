---
layout: default
title: "One TCP port, two HTTP verdicts"
date: 2026-12-06
permalink: /devlog/20261206-one-tcp-port-two-http-verdicts/
description: "Following a local TCP connection through nftables and an HTTP request through Envoy."
---

# One TCP port, two HTTP verdicts

## Setting Some Context

When I type `curl http://127.0.0.1:8080/hello`, I give curl an IP address, a port, and a path in one line. I wanted to understand when each of those becomes available to a firewall. Could I drop a connection to the SSH port, allow a connection to port `8080`, and still decide which paths the client can access?

The small example I have in mind fits on a Linux laptop. The client connects to loopback. Envoy listens on `127.0.0.1:10000`. There is no application server behind it. Envoy can return a short response itself, which is enough for me to see which HTTP route matched.

I split this into two parts. First, nftables looks at the destination of a TCP packet and decides whether to drop it or let it continue. Then, for the connection I want Envoy to handle, the kernel redirects it to the local listener. Once Envoy can read an HTTP request, I can make a decision using the path.

## Realistic Outcome

These are the three cases I want to be able to explain.

| What I try on loopback | Expected result | Who makes the decision? |
|---|---|---|
| Connect to TCP port `22` | The connection attempt times out | nftables |
| Request `/hello` on port `8080` | `200 OK` with the body `hello` | Envoy |
| Request `/private` on port `8080` | `403 Forbidden` | Envoy |

For the first case I can give the SSH client a short connection timeout.

```sh
ssh -o ConnectTimeout=3 -p 22 127.0.0.1
```

For the other two I can ask curl to print just the URL and response code. Giving curl both URLs in one invocation also lets it reuse the first connection.

```sh
curl --noproxy '*' --http1.1 -sS -w '%{url_effective} %{http_code}\n' \
  -o /dev/null http://127.0.0.1:8080/hello \
  -o /dev/null http://127.0.0.1:8080/private
```

With the rules below, the expected HTTP results are:

```text
http://127.0.0.1:8080/hello 200
http://127.0.0.1:8080/private 403
```

## Filtering TCP Packets With nftables

The client and the listener are on the same machine. A packet created by the client goes through the kernel's `output` hook. That gives me a place to match it while it still has the destination port the client asked for.

These are the two chains in my example.

```nft
table ip demo {
    chain filter_out {
        type filter hook output priority mangle; policy accept;
        ip daddr 127.0.0.1 tcp dport 22 drop
        ip daddr 127.0.0.1 tcp dport 8080 accept
    }

    chain steer_out {
        type nat hook output priority dstnat; policy accept;
        ip daddr 127.0.0.1 tcp dport 8080 redirect to :10000
    }
}
```

I can read the SSH rule from left to right.

```text
ip daddr 127.0.0.1   destination IPv4 address is loopback
tcp dport 22         destination TCP port is 22
drop                 discard the packet
```

Suppose the SSH client picks local port `51000`. Its first packet is a TCP SYN from `127.0.0.1:51000` to `127.0.0.1:22`. That packet already contains everything the rule needs. The kernel drops the SYN before a listening socket gets it. A retry has the same destination and matches the same rule, so the client eventually gives up.

I can reason about this case even on a laptop with no SSH server running. Ordinarily a connection to a closed TCP port on loopback gets a reset and the client reports “connection refused.” Here the drop happens before the kernel reaches that socket lookup. The client waits because it gets no reply. Port `22` is the usual port for SSH, but any TCP client connecting to that address and port would hit the same rule.

For port `8080`, the verdict in `filter_out` is `accept`. The chain already has an accept policy, so the explicit rule is there to make the two cases easy to read. Other destinations fall through to the chain policy. In particular, the drop rule above applies only to TCP port `22` at this one IPv4 address.

## Getting The Connection To Envoy

There is a detail here that took me a second read. If I already accepted the packet, how can another rule still redirect it?

Both base chains are attached to `output`. Their priorities decide the order. The named priority `mangle` comes before `dstnat`, so the filter sees port `8080` first. An accept verdict finishes that chain and allows processing to continue. The later NAT chain can still see the packet. A drop ends processing for that packet immediately.

For a new TCP connection to port `8080`, this is the rule that changes where it goes:

```nft
ip daddr 127.0.0.1 tcp dport 8080 redirect to :10000
```

From the client's point of view, the destination is still `127.0.0.1:8080`. Locally, the kernel delivers the connection to the socket on port `10000`. The NAT rule establishes that mapping on the first packet. Connection tracking applies it to subsequent packets and handles the reverse translation for replies. Envoy can send its response on the connection it accepted, and curl sees a reply from the endpoint it contacted.

So what does “send HTTP traffic to Envoy” mean here? I picked port `8080` for a plaintext HTTP service. The redirect matches TCP traffic sent to that port. It would steer the connection to the same listener even if the client sent bytes that Envoy could not parse as HTTP. Valid HTTP is something Envoy can determine once it has bytes to read.

## Reading The HTTP Request

For a request to `/hello`, the part of the HTTP/1.1 message I care about looks roughly like this:

```http
GET /hello HTTP/1.1
Host: 127.0.0.1:8080

```

The destination TCP port was in the header of the very first packet. The string `/hello` arrives later, as part of the request line in the TCP byte stream. The client can even split that line across multiple packets. Envoy's HTTP connection manager parses the stream and gives the route matcher a request with a method, an authority, and a path.

The `Host` header still contains port `8080`. curl built it from the URL. Changing the destination port in the kernel leaves the HTTP bytes alone. A wildcard virtual host keeps the example about one question: which route matches the path?

## Matching A Path In Envoy

This is the route configuration inside the HTTP connection manager on port `10000`.

```yaml
route_config:
  name: local_routes
  virtual_hosts:
    - name: loopback
      domains: ["*"]
      routes:
        - match: { path: "/hello" }
          direct_response:
            status: 200
            body: { inline_string: "hello\n" }
        - match: { prefix: "/" }
          direct_response:
            status: 403
```

Envoy checks the routes in order and uses the first match. For `GET /hello`, the exact path matches the first entry. The `direct_response` action tells Envoy to write the status and body to the client itself. This gives me a successful request without having to run another process behind the proxy.

For `GET /private`, the first comparison fails. The next route matches paths beginning with `/`, so Envoy writes a `403`. The order matters here. Putting the prefix match first would also catch `/hello`, and the client would get a `403` for both requests.

A small detail about that first match: `/hello?name=world` also matches because Envoy removes the query string for an exact path comparison. `/hello/` has a different path and falls through. The rule only checks the path, so a method such as `POST` to `/hello` would also select the first route. Those outcomes follow from the one field I chose to match.

## Two Requests On One Connection

The part I find easiest to miss is what happens when curl reuses the connection. Suppose it sends the first request, reads the entire response, and then asks for `/private` on the same socket.

```text
client                     kernel                       Envoy
  |--- TCP SYN to :8080 ---->|--- redirect to :10000 ----->|
  |<------------------- TCP connection established ------>|
  |-------------------- GET /hello ---------------------->|
  |<------------------- 200 OK, hello --------------------|
  |-------------------- GET /private -------------------->|
  |<------------------- 403 Forbidden --------------------|
```

There is one handshake in that sequence. The source port, destination port, and NAT mapping all stay the same between the two requests. At L4, the kernel is still handling packets on the connection it allowed. At L7, the end of the first HTTP message gives Envoy a boundary. When the next request arrives, Envoy runs the route lookup again.

That also explains what I can learn from the client alone. Getting a `403` here tells me the TCP handshake completed, an HTTP request arrived, and Envoy parsed enough of it to choose a route. With the SSH drop, the client never gets far enough to exchange even an SSH version string. In this example both outcomes enforce a rule, but they happen at different points in the conversation.

## What I Want To Remember

I started with one URL. Reading it alongside the rules, I can now point to where each part matters. The kernel uses `127.0.0.1:8080` to select a TCP connection for redirection. Envoy uses `/hello` to decide what to do with one request on that connection. Changing just the path is enough to change the HTTP response. Changing the destination port to `22` means the connection never reaches Envoy at all.
