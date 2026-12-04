---
title: Analysis of an HTTP/2 connectivity incident with Cloudflare
description: Postmortem for a hosting provider
date: 2026-05-05
authors: ["François Lesueur", "Cyril Baÿ"]
---

From March 25 to 27, 2026, websites that we host behind a Cloudflare relay had service interruptions. This article
looks back at this incident, its causes, and the steps to resolve it. It also documents *one* way to handle this type of
incident.

This incident is (briefly) described in a [Cloudflare
status](https://www.cloudflarestatus.com/incidents/mlhhr2sxhwwy) and a [thread on their
forum](https://community.cloudflare.com/t/intermittent-502-origin-healthy-requests-never-reach-server-ewr-pop/911242).
On our side, we tracked this incident in [this status](https://status.alwaysdata.com/operation/492/detail/).

## Architecture

Before we describe the incident, we must present the type of architecture involved and its components.

alwaysdata is a web hosting provider and, as such, serves more than 80,000 websites. These sites can be static or
dynamic (PHP, Python, JavaScript, and more). Dynamic sites run on a dedicated server, which is standard third-party
software such as Apache HTTP, uWSGI, or Node.js.

A reverse proxy sits in front of these execution servers. It receives requests, handles the whole TLS/HTTP protocol
layer (including HTTP/2), and then forwards each request to the requested execution server. This reverse proxy is
in-house software named `alproxy`, which combines our own code and third-party libraries. The
[documentation](/en/docs/web-hosting/sites/http-stack/) describes this architecture.

Like any hosting provider, we regularly suffer (and handle) DDoS attacks, and we offer caching and a WAF. However, some
customers still choose to host their site behind a Cloudflare relay. In this case, the web browser that accesses the
site connects to Cloudflare, which connects to our `alproxy`, which in turn connects to our execution server. The
customer configures the connection between Cloudflare and `alproxy`. It can use HTTP/1 or HTTP/2, with different levels
of verification of the certificate that we provide, and different TLS protocol requirements.

![](images/archi.png)

## First customer reports

On March 25, we received several tickets that reported tough issues, with various unusual application failures. These
tickets seemed unrelated, so their number surprised us. Initial analyses quickly made us realize that they were all
different symptoms of a more general issue between Cloudflare and us. Given the place of Cloudflare on the internet, we
switched to "emergency" mode and mobilized immediately!

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExamQzbzlsYnNhYXZwZ2k0ejA3OG5wdjBzY3VlNGppaDZ4NHpjNzAyYyZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/LLZ5N5CqhNpSbFZCyy/giphy.gif)

The first question was whether it was a network issue (for example, packet loss on a network link) or an application
issue (a badly handled request). The analysis of our logs quickly pointed to an application issue, with requests that
were received but not processed at the application level. From these first elements:

* Nothing had changed on our side when the issue was reported, which seemed to rule out an issue with one of our
  production releases.
* We didn't notice any "particular noise" about the topic on the internet. If Cloudflare had a global outage, it would
  be visible more widely.
* These first observations pointed us to a more specific issue between Cloudflare and us, probably related to a change
  on the Cloudflare side.

The analysis of the failed requests showed that they all used HTTP/2. At that point, the first remediation was to
suggest that the affected customers disable HTTP/2 at Cloudflare. This workaround was quickly confirmed.

So the issue was in the application and limited to HTTP/2. Clearly, `alproxy` failed to process some requests (which
then timed out), but not all of them. When we analyzed only HTTP/2 traffic, about 80% of the requests succeeded, and
only 20% failed. The cause could be a dormant bug in our code, a malfunction on the Cloudflare side, or a bit of both.

> [!NOTE] Note on deployment methods
> In the hosting world, software changes are usually deployed gradually, and we're the first to do so. Synthetic tests
> never fully reflect reality. So new versions are first installed and monitored on a few servers, then on a larger
> share, until the deployment is complete. This can take from a few days to a few weeks. During this deployment, teams
> pay particular attention to execution logs, incident reports in the field, and more. If an issue happens, they can
> either adjust, or roll back to the previous version until a complete fix is ready. So when we saw these issues on
> only about 20% of the requests, we suspected a software change that Cloudflare was rolling out. At that point, it's a
> double-or-nothing race against time: either Cloudflare detects and acknowledges errors in its deployment and rolls
> back, which solves our issues, or Cloudflare validates the deployment, and soon not 20% but 100% of the requests
> fail!

## Analyze the issue

After we established that the bug happened only with HTTP/2, but not on all requests, we needed to clarify the exact
conditions that triggered it. These conditions are the first step because they let you:

* Characterize what causes the issue, obviously.
* Reproduce it in a controlled environment, and more efficiently.

Our first attempt was to increase the verbosity of the reverse proxy. Unfortunately, it didn't give any specific
information: the headers were exactly the same for working and failing requests.

![](https://media1.giphy.com/media/v1.Y2lkPTc5MGI3NjExM3B5ZXdzbm5qbDhiaWY0Y21wempienZyNHBkcjhvY3l2NWQ2YXZlaiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/l1J9u3TZfpmeDLkD6/giphy.gif)

The next step was to look at the packets in more detail. Typically, we wanted the kind of information that you get from
a network capture analyzed in Wireshark. However, we had to do it in the customer production environment, without any
change or interruption. We had no Cloudflare test site, and adding a domain wasn't immediate. So we had to make do with
observing the existing traffic of customers who had left HTTP/2 enabled.

The first option is to get a `pcap` with `tcpdump`. The point to observe is between Cloudflare and `alproxy`, so on the
TLS-encrypted part of the traffic. This requires both a capture with `tcpdump` (easy) and the cryptographic material to
decrypt it in `wireshark` (much less easy). A few solutions exist, but we couldn't set up any of them fast enough to be
useful:

* The simplest option is to get the TLS session key on the web browser side. Browsers allow it when you [set the
  `SSLKEYLOGFILE` environment variable](https://everything.curl.dev/usingcurl/tls/sslkeylogfile.html), but it doesn't
  help us. When traffic goes through Cloudflare, the browser uses TLS with Cloudflare, and then Cloudflare uses TLS with
  `alproxy`. These two TLS tunnels are separate: the key on the browser side has no link with the key used between
  Cloudflare and `alproxy`.
* A second option is to disable the whole [*forward secrecy*](https://en.wikipedia.org/wiki/Forward_secrecy) part of
  TLS. Then the session key is exchanged directly between Cloudflare and `alproxy`, and you can decrypt it in the capture
  with the private key of our certificate on the `alproxy` side. However, *forward secrecy* is a very desirable security
  property, which Cloudflare might require. Disabling it on a modern cryptographic stack and hoping that Cloudflare
  agrees to set up the TLS session without it is far from certain, so it carries a risk of interruption.
* The best option is to ask one end of the tunnel (here, `alproxy`) to dump the session key. The [openssl library
  allows it](https://www.pyopenssl.org/en/latest/api/ssl.html#OpenSSL.SSL.Context.set_keylog_callback) with a callback,
  but it didn't work in our first attempts. We chose another approach.

In the end, we chose to analyze the traffic with `bpftrace`, and more specifically
[`bcc`](https://github.com/iovisor/bcc/). BPF lets you instrument system calls or library functions, and manipulate or
observe their parameters. BCC lets you combine BPF code (which looks like a subset of C) with analysis code in Python.
Its examples include an [analysis of TLS connections](https://github.com/iovisor/bcc/blob/master/tools/sslsniff.py). By
observing the calls to the `openssl` library, we get a very good approximation of the network exchange, halfway between
our application logs and a `tcpdump` capture.

With this inspiration and the [hyperframe](https://github.com/python-hyper/hyperframe) library to parse HTTP/2 data, we
built an HTTP/2 tracer. In this tracer, we could read the following trace:

```txt
SettingsFrame(stream_id=0, flags=[]): settings={2: 0, 3: 1, 4: 8388608, 5: 65536}::None
WindowUpdateFrame(stream_id=0, flags=[]): window_increment=8323073::None
HeadersFrame(stream_id=1, flags=['END_HEADERS', 'END_STREAM']): exclusive=False, depends_on=0, stream_weight=0, data=<hex:82874194f1e3c2f41a6b...>::[(':method', 'GET'), (':scheme', 'https'), (':authority', 'www.xxxxx.org'), (':path', '/'), ('x-forwarded-for', '2a00:b6e0:1:16:85::1'), ('user-agent', 'curl/7.88.1-1'), ('cf-ray', 'xxx-xxx'), ('accept', '*/*'), ('cdn-loop', 'cloudflare; loops=1'), ('cf-connecting-ip', '2a00:b6e0:1:16:85::1'), ('cf-ipcountry', 'FR'), ('cf-visitor', '{"scheme":"https"}'), ('x-forwarded-proto', 'https'), ('accept-encoding', 'gzip, br')]
SettingsFrame(stream_id=0, flags=['ACK']): settings={}::None
...
...
...
SettingsFrame(stream_id=0, flags=[]): settings={2: 0, 3: 1, 4: 8388608, 5: 65536}::None
WindowUpdateFrame(stream_id=0, flags=[]): window_increment=8323073::None
HeadersFrame(stream_id=1, flags=['END_HEADERS']): exclusive=False, depends_on=0, stream_weight=0, data=<hex:82874194f1e3c2f41a6b...>::[(':method', 'GET'), (':scheme', 'https'), (':authority', 'www.xxxxx.org'), (':path', '/'), ('x-forwarded-for', '2a00:b6e0:1:16:85::1'), ('user-agent', 'curl/7.88.1-3'), ('cf-ray', 'xxx-xxx'), ('accept', '*/*'), ('cdn-loop', 'cloudflare; loops=1'), ('cf-connecting-ip', '2a00:b6e0:1:16:85::1'), ('cf-ipcountry', 'FR'), ('cf-visitor', '{"scheme":"https"}'), ('x-forwarded-proto', 'https'), ('accept-encoding', 'gzip, br')]
DataFrame(stream_id=1, flags=['END_STREAM']): None::[]
SettingsFrame(stream_id=0, flags=['ACK']): settings={}::None
RstStreamFrame(stream_id=1, flags=[]): error_code=8::None
```

When we analyzed the logs in parallel, we saw that failing requests have a `HeaderFrame` without `END_STREAM`, followed
by an empty `DataFrame`. Successful requests have `END_STREAM` directly in the `HeaderFrame`. We found a difference at
the HTTP/2 level!

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExYXBqZ3ptOGk2ODBkYWlzbm9oOG43c2owbWp1cmxzZGNvejVvdGZjcCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/Ka2V8MODoM7vrUd7hm/giphy.gif)

There are [a few](https://github.com/reactor/reactor-netty/issues/3524)
[examples](https://github.com/nodejs/node/issues/33891) of HTTP/2 clients that *fixed* this kind of behavior. Our
analysis of the RFCs led us to think that it complies with the specification but isn't desirable (it adds a useless
packet). But if it complies, then we're the ones who must fix it.

## Reproduce the bug in a controlled environment

From there, we could build a `curl` command that triggered the issue without Cloudflare, and so get a fast test
environment:
`curl -k -v --http2-prior-knowledge -X GET --data-binary "" -H "Content-Length:" https://servername.tld`. This request
does send an empty `DataFrame`.

At that point, we finally had an environment in which we knew how to trigger the issue, so that we could study it and
then test its fix outside production. This is a crucial step in the path to solving this type of issue.

## Fix

For HTTP/2, `alproxy` uses the [h2o](https://github.com/h2o/h2o) library through a Python binding. `alproxy` and the
Python binding are in-house code; `h2o` is third-party code. The challenge was to find at which level the bug was, by
testing each building block.

We tested an [HTTP/2 reverse proxy that uses the `h2o` code
directly](https://h2o.examp1e.net/configure/proxy_directives.html), and the issue wasn't there. Then, with minimal code
around our Python binding, the issue already appeared. What remained was a few hours of [RFC
reading](https://datatracker.ietf.org/doc/html/rfc7230#section-3.3.3),
[analysis](https://github.com/h2o/h2o/blob/4aa96860e99cc2a2e2777433949bb05aed678ebe/include/h2o.h#L128) of [working
C](https://github.com/h2o/h2o/blob/725e54bc932fbe0c6e208db4e71eb1df79ec43ff/lib/core/proxy.c#L107)
[code](https://github.com/h2o/h2o/blob/725e54bc932fbe0c6e208db4e71eb1df79ec43ff/lib/core/proxy.c#L191), rereading of
[RFCs](https://datatracker.ietf.org/doc/html/rfc9113#DATA), comparison with the faulty Python code, checks of
[RFCs](https://datatracker.ietf.org/doc/html/rfc9113#name-headers), and then we could write a fix (barely ten bytes or
so).

## The irony of the story

The essential work was done. To validate the fix in production, we obviously wanted to find a site that showed the issue
again.

And then, disaster struck. We patched, and it worked. We unpatched, and it still worked?! In some astonishment, we
canceled the ongoing deployment, tested again, and questioned our sanity. We dug into the logs and found no more trace of
errors. Fortunately, we finally found that the issue had suddenly stopped on all servers around 1 AM. And then we found
the [discussion](https://community.cloudflare.com/t/intermittent-502-origin-healthy-requests-never-reach-server-ewr-pop/911242)
on the Cloudflare forum that announced the *rollback* on their side at that time. Everything matched: we were safe!

Cloudflare had received several reports and had chosen to roll back this faulty behavior while we found the fix. Thanks
for the challenge, and no hard feelings, or almost ;-)

![](https://media4.giphy.com/media/v1.Y2lkPTc5MGI3NjExajB6MHM3NmlvYzd2cWh2bDkzOXZ5b3U2cXp4N3U3Y2J3dzYyd3ZyMiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/GjR6RPcURgiL6/giphy.gif)
