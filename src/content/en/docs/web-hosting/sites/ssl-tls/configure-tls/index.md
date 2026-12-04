---
title: Configure TLS
eleventyNavigation:
  key: Configure TLS
  parent: SSL/TLS
  order: 7
---

[TLS](https://en.wikipedia.org/wiki/Transport_Layer_Security) is a cryptographic protocol that secures communications
over the internet.

Three profiles are available for HTTP connections:

- _Modern_: TLS 1.3 only. Compatible with the most recent browsers.
- _Intermediate_: TLS versions 1.2 and later are enabled, which makes it compatible with most browsers.
- _Old_: all TLS versions are enabled, which makes it compatible with the oldest browsers.

> [!NOTE]
> The _Intermediate_ profile is enabled by default on alwaysdata servers.

To change the TLS profile at the account level, change the profile in the **Web > Configuration > SSL** tab:
![](images/account-tls-configuration.png)

## Private Cloud

[Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) owners can configure the HTTP TLS profile at the
_server_ level in the **SSL > Configuration** tab:
![](images/server-tls-configuration.png)
