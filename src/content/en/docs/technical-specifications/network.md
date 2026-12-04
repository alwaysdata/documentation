---
title: Network
eleventyNavigation:
  key: Network
  parent: Technical specifications
  order: 6
---

## Firewall

[Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) owners can [configure their
firewall](/en/docs/technical-specifications/configure-firewall) in their administration interface, in the server's
**Firewall** menu.

### Inbound firewall

Users can't listen on any port: only the required ports are open.

### Outbound firewall

All ports are open without filtering, so you can set up your own uses without our help. We log every connection and
temporarily block it in case of abuse.

## Intrusion prevention

alwaysdata uses [Fail2ban](http://www.fail2ban.org/) as an intrusion prevention system on all of its servers. Fail2ban
analyzes the connection logs of the services. After about 50 failed connection attempts within 10 minutes, it blocks
the IP address for 10 minutes.

To protect your sites from malicious attacks, you can also set up a [web application
firewall](/en/docs/web-hosting/sites/customizing/waf/) in your account.

## DDoS

A [DDoS](https://en.wikipedia.org/wiki/Denial-of-service_attack) attack aims to make a server, a service, or an
infrastructure unavailable. It can take different forms—for example, bandwidth saturation or exhaustion of the
machine's system resources.

All alwaysdata servers have layer 3 and layer 4 anti-DDoS protection, according to the [OSI
model](https://en.wikipedia.org/wiki/OSI_model). You manage the application layer.
