---
title: "Introducing our new reverse proxy: alproxy 5"
description: "How to customize and isolate your websites"
date: 2016-10-27
authors: ["Martin Richard"]
---

Today, we announce the new version of our reverse proxy, *alproxy*. Its deployment on all of our servers finished early
this week. This update is a new step in the modernization of our services. To learn what changes, follow the guide!

## Reverse pro-what?

Usually, a single program handles all of the HTTP traffic of a server. alwaysdata services work a little differently:
each account has its own HTTP daemon (Apache) that serves its webpages. This specificity gives our users more control:
for example, they can choose the PHP version that they want to use, or load custom Apache modules.

This strategy offers more flexibility (such as the ability to connect to your old Windows corporate server, enough to
scare younger readers). It also lets us better isolate the accounts that share the same server.

![Diagram: each account has its own HTTP daemon](images/schema1_en.png)

We needed alproxy to handle this specificity of our technical architecture: alproxy receives an HTTP request sent by a
visitor, looks at the target site, and forwards this request to the HTTP daemon that serves the site. alproxy is a bit
like the building caretaker who delivers the mail.

![Diagram: alproxy forwards requests to the HTTP daemon of each account](images/schema2_en.png)

But alproxy doesn't only route requests and responses. Above all, it is also responsible for the health of the HTTP
daemon of each account: it starts the daemon if it's stopped, stops it when it has been inactive for a long time (to
save the RAM of the server), and restarts it when its configuration changes or when it crashes.

Finally, alproxy handles the encryption layer of HTTPS traffic, all dynamically: the alwaysdata administration panel
controls its behavior, instead of configuration files.

![Diagram: alproxy handles HTTPS encryption](images/schema3_en.png)

## What's new in alproxy

alproxy is a central component of our technical stack, so this new version brings improvements in many areas.

### HTTPS more secure than ever, and no more need for a dedicated IP address

For our users, this update means improvements that are available immediately, especially for HTTPS. Secure traffic now
follows the most modern recommendations (grade A on SSL Labs by default): TLS 1.2 and increased privacy ([*forward
secrecy*](https://en.wikipedia.org/wiki/Forward_secrecy)). Even more convenient: thanks to
[SNI](https://en.wikipedia.org/wiki/Server_Name_Indication), you no longer need to rent a dedicated IP address to set up
your SSL certificate!

We are actively working on the automatic generation of free [Let's Encrypt](https://letsencrypt.org/) certificates:
soon, you can enable HTTPS automatically for all of your sites (and all of your domains). We will soon add support for
OCSP and TLS session management, which bring some performance improvements.

### More robustness: a whole class of potential problems disappears

The new architecture of alproxy is more robust. This means that it automatically detects and fixes a whole class of
problems. It also means that alproxy reacts better under heavy load (during a DDoS attack, for example).

### Use Apache, Nginx, Node.js, or the HTTP server of your choice, or all of them at the same time

Very soon, all of our users will be able to configure their services even more precisely, and choose the HTTP daemons
that they want to use for their sites. This means that you can replace Apache with Nginx or Node.js, or even use all
three at the same time on the same account!

The most daring users can test the exotic HTTP server of their choice and let alproxy clean up in case of an accident.

### WebSockets are available

Of course, it would be frustrating to use a modern HTTP server without modern features. That's why we added
[WebSocket](https://en.wikipedia.org/wiki/WebSocket) support in alproxy.

### More changes to come

It's still too early to talk about HTTP/2 (a big project for us), but in the meantime, we have planned many features
for the coming months. The list includes a *web application firewall*
([WAF](https://en.wikipedia.org/wiki/Application_firewall)) that blocks malicious requests (usually effective against
bots that exploit vulnerabilities in software such as WordPress), and an HTTP cache, which speeds up the rendering of
your site and lets you build a [CDN](https://en.wikipedia.org/wiki/Content_delivery_network).

## Under the hood

To end this presentation of alproxy, let's talk technical details.

The development of alproxy gave us the opportunity to take on many challenges. It is written in
[Python](https://www.python.org/) and relies mainly on [asyncio](https://www.python.org/dev/peps/pep-3156/). It uses
many new features of Python (version 3.5), so we were among the first to hit some rough edges (the paint is [sometimes
still a bit wet](https://github.com/python/asyncio/pull/428)). We also used this opportunity to develop
[asynctest](https://github.com/Martiusweb/asynctest), which we chose to release as open source. We hope to publish some
technical articles to tell you more about it. We will also describe how we managed to handle the TLS handshake with
asynchronous code.

## Toward an ever richer service

We continue our journey toward a new, ever richer platform: alwaysdata will soon launch its new production environment.
It will include up-to-date versions of PHP, Ruby, and Python, and simpler dependency management (composer, pip, gem, or
npm will work natively).

Existing accounts will gradually get all of these new features, after we make sure that the migration to this new
environment doesn't disrupt your production sites.
