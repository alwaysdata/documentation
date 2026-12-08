---
title: alwaysdata architecture
eleventyNavigation:
  key: Architecture
  parent: Technical specifications
  order: 2
---

## Hardware architecture

Our servers are hosted in France, in the Paris region.

Our main datacenters are operated by [Equinix](https://www.equinix.com/), which certifies an availability level of
more than 99.99999% ([Equinix certifications](https://www.equinix.com/data-centers/design/standards-compliance)).

Our secondary datacenters, which host servers such as backup servers and redundancy servers, are operated by [Digital
Realty](https://www.digitalrealty.com/data-centers/emea/paris).

alwaysdata owns its infrastructure: servers, storage arrays, network equipment, and everything else that supports our
platform.

We operate our own *independent network*: [AS60362](http://as60362.net/).

All of our network equipment, such as switches and routers, operates in pairs from two different manufacturers. Four
independent network operators provide redundancy and neutrality for our network.

All of our machines have *hot-swappable* SSDs configured in *RAID*, which duplicates data in real time. Their power
supplies are *redundant*, with two independent power feeds. Spare hardware is available at our production sites to
replace any faulty component.

All of our services support *IPv6* natively.

For more information, see the following pages:

- [Network](/en/docs/technical-specifications/network/)
- [IP ranges](/en/docs/technical-specifications/ip-ranges)
- [Business continuity plan](/en/docs/technical-specifications/drp)

## Storage

- All customer data (files, emails, databases, and backups) is stored on disks encrypted at rest (AES-256, with
  [LUKS](https://en.wikipedia.org/wiki/Linux_Unified_Key_Setup)).
- The file system is [XFS](https://en.wikipedia.org/wiki/XFS), except for backups.
- Storage is local for HTTP and email servers. Other servers (SSH, services, and scheduled tasks) access it remotely
  with [NFS](https://en.wikipedia.org/wiki/Network_File_System).

## Software architecture

We use open source solutions as much as possible, and our servers run [Debian Linux
x64](https://www.debian.org/). All of our services are remotely accessible, and a [REST
API](/en/docs/development/api/) is available for configuration operations in our administration interface.

Each account is isolated from the others with containerization based on [cgroups](https://en.wikipedia.org/wiki/Cgroups).
Each account runs its own programs and its own HTTP servers, which provides strong security and extensive
customization.

Our system automatically distributes the available resources evenly between all of the accounts on a server. When an
account has a usage peak, the platform takes resources from accounts that are idle or not very active, and temporarily
reassigns them to that account.

- [HTTP stack](/en/docs/web-hosting/sites/http-stack/)
- [Security updates](/en/docs/technical-specifications/security-upgrades/)
- [Execution environment](/en/docs/technical-specifications/execution-environment/)

---

- [Bug bounty](/en/docs/technical-specifications/bug-bounty)
