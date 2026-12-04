---
title: "IPv6 to rule them all"
description: "Automatic IPv6 support"
date: 2018-02-01
authors: ["Matthias Dugué"]
---

Starting Thursday, February 8 (one week from now), we will automatically enable IPv6 support for your subdomains. Here
is a quick tour of the changes to expect, so that you can take full advantage of it (*spoiler*: normally, you have
nothing to do; we take care of everything).

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExc3hjODRtMG1lc2E5dTR6eXgxb2V1MzZ5YmtrbnV0cXNkOXR4Z3ZpcCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/WZ4M8M2VbauEo/giphy.gif)

## IPv6, what's that?

We won't write yet another post about [what IPv6 is](https://en.wikipedia.org/wiki/IPv6), and [why it's a necessary
good](http://www.lemonde.fr/technologies/article/2013/09/27/comment-internet-mue-vers-sa-nouvelle-version_3483861_651865.html);
others [did it](http://www.bortzmeyer.org/search?pattern=ipv6) before us. We will only remind you that, because of the
shortage of IPv4 addresses, moving to a more robust system was essential. But the deployment of IPv6 is behind
schedule, and it is still sometimes shaky in some parts of the network.

Currently, the [IPv6 usage rate on the main networks in France](https://www.arcep.fr/index.php?id=13726) is still
limited (from 35% at Free to less than 1% at Bouygues and SFR). Global support isn't necessarily better: [27% of sites
are reachable over IPv6](http://www.worldipv6launch.org/measurements/). The reports published in December show that
there is still work to do.

At *alwaysdata*, we have supported IPv6 since 2008, which was a technical exception at the time. But because of our
infrastructure back then, especially because we relied on the architecture of a provider, the quality of service for
IPv6 wasn't perfect. Since the [end of the
migration](/en/docs/technical-specifications/migrations/2017-software-architecture/), we can finally offer you
high-quality IPv6 support by default, because we are responsible for our own infrastructure.

## What does it change?

In practice: nothing. All of our services have supported IPv6 for a long time, for emails (IMAP, SMTP), remote access
(SSH, FTP, and more), and web services (HTTP, databases, and more). You could already enable it from the administration
panel (Domains > Details > Subdomains > Edit > Enable IPv6). Yes, this setting was maybe a bit hidden, but it
depends on the subdomain:

![Screenshot: enable IPv6 on a subdomain](images/Screenshot-2018-2-1-administration-alwaysdata.png)

Now, this setting disappears, and your sites are directly reachable over IPv6 without any action from you.

Technically, we systematically declare the *AAAA* DNS record for the IP address of your subdomains. Nothing more is
needed. Note that if you host your DNS outside of *alwaysdata*, then you must declare the *AAAA* record yourself in
your DNS service to offer this support.

The switch to IPv6 is automatic: if your machine has an IPv6 address (provided by your ISP), then IPv6 has priority over
IPv4, and you automatically reach your services and sites through this address.

## So I don't do anything, right?

Right.

The only exception concerns your web applications. If your app tracks your visitors by storing their IP address (in a
database, for example), then make sure that it's compatible with IPv6: the length of the string that represents an IPv4
address is different from the length for an IPv6 address, and you might not store this information correctly.

Apart from this use case, you have nothing to plan for: the switch is transparent.

## What does it bring, in the end?

First, it works around the IPv4 shortage, which is a mandatory step: we have clearly been running out for years.

Second, web applications get a small performance gain, for two reasons: the different architecture of [packet headers
between IPv4 and IPv6](https://teamarin.net/2014/07/02/ipv6-effects-web-performance/), and the [quality of IPv6
connections](https://labs.ripe.net/Members/gih/examining-ipv6-performance) (because of the lack of IPv4 addresses, NAT is
common, and it fails much more often).

![](https://media3.giphy.com/media/v1.Y2lkPTc5MGI3NjExemY5YmdjNjE2czV2ejlrNDJscGFtOGhiMG44czAxN3h2bDI1bmN1ZCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3o7abKhOpu0NwenH3O/giphy.gif)
