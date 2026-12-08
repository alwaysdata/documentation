---
title: Execution environment
eleventyNavigation:
  key: Execution environment
  parent: Technical specifications
  order: 11
---

## System

Your programs run on a standard Linux x64 ([Debian](https://www.debian.org/)).

## Isolation

Each account has its own UID and GID. Standard Linux mechanisms isolate it from other accounts:

- [cgroups](https://en.wikipedia.org/wiki/Cgroups) for resources
- UID and GID permissions for files

There's no network isolation *within the same* server: a program that knows the internal IP addresses and ports of
another application can access that application directly.

## Processes

- No restriction applies to the processes that you can run.
- No port filtering applies to outbound connections. [Private
  Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users can add filtering with the
  [firewall](/en/docs/technical-specifications/configure-firewall/).
- A process that must stop receives the `SIGTERM` signal, and then `SIGKILL` if it's still running 30 seconds later.

> [!TIP] Tip
> To stop your application cleanly, catch `SIGTERM`—for example, to close connections and write pending data.

- [Limits](/en/docs/technical-specifications/limits/)
- [Responsibilities](/en/docs/technical-specifications/responsibilities/)
