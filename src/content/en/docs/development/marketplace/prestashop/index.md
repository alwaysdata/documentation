---
title: PrestaShop
eleventyNavigation:
  key: PrestaShop
  parent: Marketplace
  order: 2
---

## Migrate from another hosting provider

You need to edit the following items:

- the `ps_shop_domain` and `ps_shop_domain_ssl` parameters in the `ps_shop_url` and `ps_configuration` tables of the
  database.
- the `physical_URI` parameter in the `ps_shop_url` table: replace the **localhost** value with **/**.
- the `/home/[account]/path/to/the/application/app/config/parameters.php` file.

## Send emails

`/usr/sbin/sendmail` doesn't work. Choose to use your "own SMTP parameters", and then enter only the SMTP hostname of
your account. This hostname is in the **Emails > Addresses** menu of the administration interface.

![](images/prestashop-emails.png)
