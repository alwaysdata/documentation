---
title: Add a DNS record
eleventyNavigation:
  key: Add a DNS record
  parent: DNS management
  order: 1
---

1. Go to **Domains > Details of [example.org] -  ⚙️ > DNS records**.
    ![](images/admin-panel_dns-record-list.png)

2. Choose **Add a DNS record**.

3. Fill in the form.
    ![](images/admin_panel_add-record.png)

> [!CAUTION] Warning
> Don't enter the root domain in **Hostname**.
> For example, if you enter `www.example.org` in this field, then you create a record for `www.example.org.example.org`.

<!-- -->

> [!NOTE]
> Some providers use `@` as the hostname for the empty subdomain. With alwaysdata, leave the **Hostname** field empty.

- [Add an SRV record](/en/docs/domains/dns-management/add-dns/add-srv-record/)
- [Add a CAA record](/en/docs/domains/dns-management/add-dns/add-caa-record/)
- [Use external MX servers](/en/docs/domains/dns-management/use-external-mx/)

## Import a zone file

A DNS zone file is a text file that contains the details of all of its DNS records. It follows a standard format, so
you can transfer DNS records from one provider to another.

![](images/menu.png)

The import deletes the DNS records that you added before.

## Resources

- [List of DNS record types](https://en.wikipedia.org/wiki/List_of_DNS_record_types)
- [Add DNS records with CSV](/en/docs/domains/dns-management/add-dns/create-dns-records-using-csv/)
