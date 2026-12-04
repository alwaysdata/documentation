---
title: Add an SRV record
eleventyNavigation:
  key: Add an SRV record
  parent: Add a DNS record
  order: 3
---

An [SRV record](https://en.wikipedia.org/wiki/SRV_record) defines the location of specific services.

1. Go to **Domains > Details of [example.org] - 🔎 > DNS records**.
    ![](images/admin-panel_dns-record-list.png)

2. Choose **Add a DNS record**.

3. Fill in the form.
    ![](images/admin-panel_add-srv.png)

> [!CAUTION] Warning
> Don't enter the root domain in **Hostname**.
> For example, if you enter `www.example.org` in this field, then you create a record for `www.example.org.example.org`.

## Examples

- Configure an email client automatically with `_autodiscover._tcp`:

    ```txt
    » Hostname: _autodiscover._tcp
    » Value: 0 443 mail.server.address
    » Priority: 1
    » TTL: 300
    ```

- Use Lync (formerly Skype) with `_sip._tls` and `_sipfederationtls._tcp`:

    ```txt
    » Hostname: _sip._tls
    » Value: 1 443 sipdir.online.lync.com
    » Priority: 100
    » TTL: 3600
    ```

    ```txt
    » Hostname: _sipfederationtls._tcp
    » Value: 1 443 sipfed.online.lync.com
    » Priority: 100
    » TTL: 3600
    ```
