---
layout: default
title: "One TCP port, two HTTP verdicts"
date: 2026-12-06
permalink: /devlog/20261206-one-tcp-port-two-http-verdicts/
description: "Following a TCP connection between two Linux VMs through nftables and an HTTP request through Envoy."
---

# One TCP port, two HTTP verdicts

## Setting Some Context

When I type `curl http://192.168.64.20:8080/hello`, I give curl an IP address, a port, and a path in one line. I wanted to understand when each of those becomes available to a firewall. Could I reject a connection to the SSH port, allow a connection to port `8080`, and still decide which paths the client can access?

For this example I’m using two Linux VMs on a MacBook. Both guests have an interface on the same private virtual network. I’ll use example addresses so I can connect by IP. The MacBook’s Wi-Fi and DNS don’t enter into the packet path.

```text
Client VM                 private VM network           Server VM
192.168.64.10  --------------------------------------  192.168.64.20
ssh, curl                                              sshd listening on :22
                                                       Envoy listening on :10000
```

Port `8080` is the addressable HTTP entry point on the server VM. Envoy binds to `192.168.64.20:10000` and returns a short response itself. That is enough for me to see which HTTP route matched.

I split this into two parts. First, nftables looks at the destination of a TCP packet and decides whether to reject it or let it continue. Then, for the connection I want Envoy to handle, the kernel redirects it to the local listener. Once Envoy can read an HTTP request, I can make a decision using the path.

## Realistic Outcome

These are the three cases I want to be able to explain.

| What I try from the client VM | Expected result | Who makes the decision? |
|---|---|---|
| Connect to TCP port `22` | Connection refused (TCP reset) | nftables |
| Request `/hello` on port `8080` | `200 OK` with the body `hello` | Envoy |
| Request `/private` on port `8080` | `403 Forbidden` | Envoy |

For the first case I run the SSH client on the first VM and point it at the second.

```sh
ssh -p 22 192.168.64.20
```

For the other two I can ask curl to print just the URL and response code. Giving curl both URLs in one invocation also lets it reuse the first connection.

```sh
curl --noproxy '*' --http1.1 -sS -w '%{url_effective} %{http_code}\n' \
  -o /dev/null http://192.168.64.20:8080/hello \
  -o /dev/null http://192.168.64.20:8080/private
```

With the rules below, the expected HTTP results are:

```text
http://192.168.64.20:8080/hello 200
http://192.168.64.20:8080/private 403
```

## Filtering TCP Packets With nftables

I put both nftables chains on the server VM. The client sends a packet over the virtual network. When it arrives at the server, the kernel first runs the `prerouting` hook, decides where to deliver the packet, and then runs the `input` hook for local delivery.

```nft
table ip demo {
    chain steer_in {
        type nat hook prerouting priority dstnat; policy accept;
        ip daddr 192.168.64.20 tcp dport 8080 redirect to :10000
    }

    chain filter_in {
        type filter hook input priority filter; policy accept;
        ip daddr 192.168.64.20 tcp dport 22 reject with tcp reset
        ip daddr 192.168.64.20 tcp dport 10000 ct original proto-dst 8080 accept
    }
}
```

Suppose the SSH client picks source port `51000`. Its first packet is a TCP SYN from `192.168.64.10:51000` to `192.168.64.20:22`. The redirect only matches port `8080`, so the SSH packet reaches the input chain with its destination unchanged.

I can read the SSH rule from left to right.

```text
ip daddr 192.168.64.20   packet addressed to the server VM
tcp dport 22             TCP connection attempt to the SSH port
reject with tcp reset    send a TCP reset back to the client
```

Even with sshd listening, the server kernel can refuse that connection before sshd gets a chance to accept it. On the other VM, the SSH client gets the reset and reports “Connection refused.” A silent `drop` at the same point would leave the client waiting for a reply. Choosing `reject` gives me an immediate result to compare with the HTTP responses below.

## Getting The Connection To Envoy

For the HTTP case, curl sends a SYN to `192.168.64.20:8080`. This time the packet matches the redirect in `prerouting`. The server kernel changes the destination to the incoming interface’s local address and port `10000`, where Envoy is listening. I assume this interface has the single IPv4 address shown in the diagram.

Which port should I match in the input chain now? The packet has already gone through the redirect, so `tcp dport` is `10000`. Connection tracking also remembers the destination the client originally asked for. That gives me two port values for the same connection.

```text
ct original proto-dst    8080    port in the client's request to connect
tcp dport               10000    port after the redirect
```

The explicit accept rule matches that combination and lets the packet continue to the local listener. I’ve kept the chain policy at `accept` to show just these two decisions. Other ports fall through, so direct connections to port `10000` are also allowed by this small ruleset.

The NAT rule establishes the mapping on the first packet. Connection tracking applies it to later packets and reverses it for replies. Envoy can write a response on its accepted socket, and curl sees it come back from `192.168.64.20:8080`.

So what does “send HTTP traffic to Envoy” mean here? I picked port `8080` for a plaintext HTTP service. The redirect matches TCP traffic sent to that port. It would steer the connection to the same listener even if the client sent bytes that Envoy could not parse as HTTP. Valid HTTP is something Envoy can determine once it has bytes to read.

## Reading The HTTP Request

For a request to `/hello`, the part of the HTTP/1.1 message I care about looks roughly like this:

```http
GET /hello HTTP/1.1
Host: 192.168.64.20:8080

```

The destination TCP port was in the header of the very first packet. The string `/hello` arrives later, as part of the request line in the TCP byte stream. The client can even split that line across multiple packets. Envoy's HTTP connection manager parses the stream and gives the route matcher a request with a method, an authority, and a path.

The `Host` header still contains port `8080`. curl built it from the URL. Changing the destination port in the kernel leaves the HTTP bytes alone. A wildcard virtual host keeps the example about one question: which route matches the path?

## Matching A Path In Envoy

This is the route configuration inside the HTTP connection manager on port `10000`.

```yaml
route_config:
  name: local_routes
  virtual_hosts:
    - name: demo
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
client VM                  server VM kernel             Envoy
  |--- TCP SYN to :8080 ---->|--- redirect to :10000 ----->|
  |<------------------- TCP connection established ------>|
  |-------------------- GET /hello ---------------------->|
  |<------------------- 200 OK, hello --------------------|
  |-------------------- GET /private -------------------->|
  |<------------------- 403 Forbidden --------------------|
```

There is one handshake in that sequence. The source port, destination port, and NAT mapping all stay the same between the two requests. At L4, the kernel is still handling packets on the connection it allowed. At L7, the end of the first HTTP message gives Envoy a boundary. When the next request arrives, Envoy runs the route lookup again.

That also explains what I can learn from the client alone. Getting a `403` here tells me the TCP handshake completed, an HTTP request arrived, and Envoy parsed enough of it to choose a route. With the SSH reset, the client never gets far enough to exchange even an SSH version string. In this example both outcomes enforce a rule, but they happen at different points in the conversation.

## What I Want To Remember

I started with one URL. Reading it alongside the rules, I can now point to where each part matters. The kernel uses `192.168.64.20:8080` to select a TCP connection for redirection. Envoy uses `/hello` to decide what to do with one request on that connection. Changing just the path is enough to change the HTTP response. Changing the destination port to `22` means the connection never reaches Envoy at all.
