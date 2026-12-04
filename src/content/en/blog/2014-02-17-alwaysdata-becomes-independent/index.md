---
title: "alwaysdata becomes independent"
description: "Own your hardware infrastructure"
date: 2014-02-17
authors: ["Cyril Baÿ"]
---

In May 2013, we made a major decision for the future of alwaysdata. After almost 9 months of research, comparisons,
calculations, purchases, installation, development, debugging, and documentation, it's now time to announce it.

## Our own infrastructure

Since its start in 2007, alwaysdata has relied on the infrastructure (hardware, network) of third-party providers
(mainly [OVH](https://www.ovh.com), but also [Online](https://www.online.net), [Hetzner](https://www.hetzner.de), and
[Amazon](https://aws.amazon.com/)). This let us focus on the core of our architecture: the software. alwaysdata
wouldn't exist without these providers; we owe them a lot.

Not having your own infrastructure has many advantages, but also drawbacks:

- part of our reliability depends on the reliability of our providers;
- we are limited to the hardware and features that our providers offer;
- we are subject to policy changes from our providers.

The more our infrastructure grows, the more these drawbacks matter. After long consideration, we decided to take the
plunge and become independent.

## The details

We had two goals:

- build a reliable and resilient architecture;
- be fully independent.

Many choices follow from these goals. Here are the main ones:

- we are hosted in a neutral datacenter (operated by [Equinix](https://www.equinix.com)), without any intermediary;
- we joined [RIPE](https://www.ripe.net/) (we are a
  "[LIR](https://www.ripe.net/membership/indices/data/fr.alwaysdata.html)") to guarantee our independence;
- all of our equipment has a dual power supply;
- our internal network is fully redundant: each server has a dual network connection to two switches (from different
  brands), which are connected to two routers (from different brands);
- we have 3 separate network operators (transit).

Here are some more technical details:

- datacenter: our equipment is in the Paris datacenter [Equinix
  PA3](https://www.equinix.com/locations/france-colocation/paris-data-centers);
- network operators: [IELO](https://www.ielo.net/), [Cogent](https://www.cogentco.com/), and
  [Interoute](https://www.interoute.com/);
- we are present on the [Equinix IX Paris](https://www.equinix-ix.fr/) peering point;
- our AS number is [60362](https://as60362.net/).

## What does it change in practice?

For our customers, nothing changes directly: our service and our prices stay the same.

We will gradually move our current servers, which are at our providers, to our infrastructure—the full migration will
probably take up to two years. We will announce each migration in advance. We will contact our dedicated server
customers personally, and we will plan the migration of their server together.

In a few weeks, new shared hosting accounts will be hosted on our own infrastructure. This is already the case for new
dedicated servers.

The real changes will be visible indirectly. Here are a few examples:

- we will be able to offer new services. Did you know that Equinix is present in [14
  countries](https://www.equinix.com/locations)?
- the hardware that we use better fits our needs. For example, the disks and power supplies of our servers are
  [hot-swappable](https://en.wikipedia.org/wiki/Hot_swapping);
- the range of hardware that we can use is wider—for example, SSDs or very high-capacity disks;
- our network, fully redundant and simplified, should be more reliable.

## What's next?

We spent a good part of 2013 building our infrastructure, which slowed down the pace of new features. We are preparing
many things for 2014—our team also welcomed a new developer, Martin, a few weeks ago. More reliability, more new
features, and the same closeness to our customers: this is what we are preparing for you.
