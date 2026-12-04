---
title: Add a CAA record
eleventyNavigation:
  key: Add a CAA record
  parent: Add a DNS record
  order: 2
---

A [CAA record](https://en.wikipedia.org/wiki/DNS_Certification_Authority_Authorization) lists the certificate
authorities that are authorized to issue certificates for a domain. A certificate authority that isn't one of the
issuers that the CAA record of a domain authorizes can't issue certificates for this domain or any of its subdomains.

1. Go to **Domains > Details of [example.org] - 🔎 > DNS records**.
    ![](images/admin-panel_dns-record-list.png)

2. Choose **Add a DNS record**.

3. Fill in the form.
    ![](images/admin-panel_add-caa.png)

> [!CAUTION] Warning
> Don't enter the root domain in **Hostname**.
> For example, if you enter `www.example.org` in this field, then you create a record for `www.example.org.example.org`.

Three tags are defined:

- `issue`, which authorizes an authority
- `issuewild`, which authorizes an authority for wildcard certificates
- `iodef`, which specifies a URL that certificate authorities can contact if there's an issue

> [!NOTE]
> We generate [Let's Encrypt certificates](/en/docs/web-hosting/sites/ssl-tls/lets-encrypt/) for every HTTP address
> hosted on our servers. So Let's Encrypt must be one of the authorized authorities.

## Examples

- Authorize Let's Encrypt:

    ```txt
    » Hostname: [leave empty]
    » Value: 0 issue "letsencrypt.org"
    » TTL: 300
    ```

----

- [RFC 6844](https://tools.ietf.org/html/rfc6844)
