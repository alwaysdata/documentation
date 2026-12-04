---
title: DNSSEC
eleventyNavigation:
  key: DNSSEC
  parent: DNS management
  order: 3
---

[DNSSEC](https://en.wikipedia.org/wiki/Domain_Name_System_Security_Extensions) adds cryptographic signatures to
existing DNS records. These signatures authenticate the origin of the data and make sure that the data wasn't modified
in transit.

You set up DNSSEC both on the authoritative DNS servers and at the registrar of a domain:

- You configure a private key on the authoritative DNS servers.
- You configure its public key at the registrar.

## Set up DNSSEC at alwaysdata

Go to **Domains > Details of [example.org] -  ⚙️ > DNSSEC**.

### The domain is registered with alwaysdata and uses the alwaysdata DNS servers

![](images/allad-step1.png)

Click **Enable**.

![](images/allad-step2.png)

This creates the key pair, which is configured on our DNS servers and at the registrar.

### The domain is registered with alwaysdata but uses external DNS servers

![](images/registerad-step1.png)

Create the key pair at your DNS provider, click **Add a KSK**, and then enter the details that your DNS provider gives
you.

![](images/registerad-step2.png)

We then configure this public key at the registrar.

### The domain isn't registered with alwaysdata but uses the alwaysdata DNS servers

![](images/dnsad-step1.png)

Click **Enable**. This creates the key pair.

![](images/dnsad-step2.png)

Then copy the key and enter it at your registrar.

## Links

- [RFC 4033](https://datatracker.ietf.org/doc/html/rfc4033)
- [RFC 4034](https://datatracker.ietf.org/doc/html/rfc4034)
- [RFC 4035](https://datatracker.ietf.org/doc/html/rfc4035)
