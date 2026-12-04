---
title: "Four years later, looking back on our independence"
description: "What we learned from running our own hardware"
date: 2018-02-20
authors: ["Matthias Dugué"]
---

In 2013, we decided to [leave the providers to which we outsourced](/en/blog/2014-02-17-alwaysdata-becomes-independent/)
the physical part of our hosting, and to take back our freedom. Several years later, with the necessary hindsight, we
want to share our experience with you.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExZjA3OGxnYzk1d3R3M2ZmdmN6MzZ2ZW80bnIxMW5oOTI1dGE5cWRsdSZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/PlnQNcQ4RYOhG/giphy.gif)

## At the start, a high-quality turnkey offer

If you're an *alwaysdata* customer, you already know our management tool. If you aren't, our [shared
hosting](https://www.alwaysdata.com/en/offers/) lets you discover our services and our interface.

This tool, which you might use every day, is a single management interface. We designed it ourselves. In one place, it
lets you manage domains, sites and databases, email boxes, remote access, configurations, and more. It also lets you
stay in touch with us through its support ticket system, among other features.

![alwaysdata administration panel - status page - screenshot](images/alwaysdatas-cockpit-status-view-screenshot-en.png)

We chose to build our tools ourselves because, from the start of *alwaysdata* in 2006, we couldn't find a hosting offer
that met our needs. Ten years later, we don't regret this choice. It lets us offer you a reliable solution that fully
matches the flexibility and ease of use that we promise you. This is our strength and what makes us different: we
aren't only a hosting provider, we are also, and mainly, a managed services provider. When you have an account at
*alwaysdata*, you get access to a [wide range of services](/en/docs/admin-billing/billing/choose-its-paas/) in your
space: interpreters, databases, *brokers*, emails, backups, and more. Everything runs in an environment that is
monitored, protected, and continuously updated. You don't need to worry about it.

However, even with the best will in the world, building both a software structure, which was to be our core business,
and a hardware infrastructure that matched our ambitions was too big a challenge. We had to make choices. Because we
focused on the tool, we had to hand over hardware management to other providers—at least for a while.

In the first years, we relied on the *OVH* infrastructure, with a few extra machines at *Amazon EC2*, *Hetzner*, and
*Online*. Although this architecture relied on third parties, it gave us the time we needed to mature our project:
management interface, monitoring, support, *alproxy*, account managers, schedulers, and more.

Four years ago, we knew that we had come a long way. We were also tired of depending on the quality of service of our
providers, which wasn't always there and had a direct impact on our customers. So we concluded that it was time to
become our own hardware and network operator.

![](https://media2.giphy.com/media/v1.Y2lkPTc5MGI3NjExZmprZnFjMzNybG9mYWRtc2FwZGducXpzZzY5ZDdheGgydWlvNzcwOCZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/3oz8xQQP4ahKiyuxHy/giphy.gif)

## Still no compromise

We chose to run the hardware ourselves because the failures of our providers affected us, and you paid the price
directly. We applied all of our usual standards to it.

### The first servers

At first, we had to choose, configure, and install a few machines. This task wasn't free of difficulties. We had to go
one level lower and take on the hosting business, with its constraints and its ways of working. Despite
everything[^1], we never had a global outage.

Our commitments have always guided our choices:

- a **guarantee of neutrality**: from the data centers where we operate—run by a neutral operator,
  [Equinix](http://www.equinix.com/)—to the network operators—[IELO-LIAZO](http://www.ielo-liazo.com/),
  [Nerim](https://www.nerim.fr/), [Cogent](http://www.cogentco.com/), and [Interoute](http://www.interoute.com/)—we
  guarantee independence in our operations and in the traffic of your data. In the same spirit, we are still members of
  the [RIPE](http://www.ripe.net/), which guarantees our independence as an operator of our IP blocks.
- a **guarantee of quality**: we use server ranges on which we make sure that the configurations are of high quality.
  Our machines use data center grade SSDs in production. All of them have two power supplies on separate electrical
  circuits, and two network connections through interfaces linked to *switches* of different brands. We suffered too
  much from outages during our outsourcing years[^2] not to take every precaution. As a result, we haven't had a single
  major outage in all of these years.

### Redundancy, yes, but at what cost?

People often ask us about data redundancy at *alwaysdata*. In the early days, we chose to duplicate the data on two
separate infrastructures. This solution soon turned out to be costly to maintain. The risk of large-scale data
unavailability caused by a failure of the first site was too low to justify this cost. We [already talked about it in
2012](/en/blog/2012-11-06-report-on-the-http4-outage-of-october-21st/#what-about-redundancy).

In practice, our goal isn't a Recovery Time Objective (RTO) of zero. The real-time redundancy strategies that we tried
so far (paradoxically) lowered our quality of service because of the bugs and architecture instabilities that they
introduced. Our availability rate—with rare outages that never exceed a few minutes—doesn't justify such complex and
fallible technical processes.

We prefer to focus on the Recovery Point Objective (RPO). We make sure that our backups are reliable and quick to
restore, and that data is mirrored locally (RAID1) on all machines. If needed, we can move the data of an offline server
to a *spare* machine in the same rack. This guarantees recovery in less than thirty minutes, and lets us restart the
original machine calmly.

So there is no real-time redundancy, but rather the guarantee that we can provide quality service continuity[^3],
whatever the type of incident that we face.

### Backups

Another important point is the durability of your data. We guarantee rolling backups over 30 days, in a second data
center—at another operator, [Online](https://www.online.net/fr/datacenter)—also on our own machines. Here again, the
guarantee of quality is essential for us. With our former provider, three to four disks failed and had to be replaced
each month. Since we moved to our own infrastructure four years ago, only two disks failed[^4].

### Being autonomous, for the better

This autonomy lets us offer you a wider choice of configurations, because the choices of our intermediaries no longer
restrict us. We choose our hardware and our suppliers. We manage the order flow, which lets us avoid delays. We have
hardware ready to deploy, so that we can guarantee setup in a few hours for standard configurations.

Our autonomy also comes from our recognition as fully independent operators. Because we own our IP blocks, we no longer
suffer from the *blacklistings* that could affect our providers. It's also much easier for us to filter access and
resources linked to the addresses precisely.

It also gives us better control: for example, the [systematic deployment of
IPv6](/en/blog/2018-02-01-ipv6-to-rule-them-all/) wouldn't have been possible if we didn't control our infrastructure.
Free from this burden, we can focus again on our managed services. Through a single solution, we offer you both hosting
and management that meet your expectations.

## 2018, a fully in-house offer

We started with three machines in 2013. Today, almost fifty times that number of servers run your applications and
websites on the *alwaysdata* infrastructure. This migration took time, and taught us a lot, both about skills and about
your own needs. The last servers have now left our former provider: we are freer than ever.

Free to offer you, once again, managed hosting that solves your problems. We often say that our service is *designed by
devs, for devs*. More than ever, this goal drives us. We keep developing and producing a solution that fits you. We
keep offering you new possibilities, both for hardware and software. We listen to you. Without you, this adventure
wouldn't exist. So thank you too for trusting our ability to change the way hosting should be designed.

![](https://media0.giphy.com/media/v1.Y2lkPTc5MGI3NjExajVpMDE0ZWNuMXAwbjJodWRvbW44NjZkZWg4bGV0M2NpdjVsYWZhaiZlcD12MV9pbnRlcm5hbF9naWZfYnlfaWQmY3Q9Zw/8KKRIP5ZHUo2k/giphy.gif)

We never run out of ideas, so we have a few projects in progress to let you go even further. Rather than reveal them,
let's play a little game in the comments: which technologies, maybe even unlikely or quirky ones, hardware or software,
would you like to see at *alwaysdata* soon?

[^1]: except for a false start at the beginning, on a Sunday at 1 AM, which didn't even last five minutes
[^2]: sometimes for reasons as trivial as overheating
[^3]: soon, a new **gold** offer will arrive at *alwaysdata*. It will give you access to other high availability options that you might need—for example, physical redundancy in a second data center, and a 99.95% availability rate
[^4]: and even then, only in the last few months, with new disks that must have come from a bad batch
