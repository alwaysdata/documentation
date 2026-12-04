---
title: Migrate a site to alwaysdata
eleventyNavigation:
  key: Migrate a site
  parent: Sites
  order: 7
---

This article explains how to migrate a site to alwaysdata.

> [!TIP] Tip
> To make your migration easier, you can also hire a specialized provider. For example, [Déménageur de
> Site](https://www.demenageur-site.com) knows our platform well and even offers a promo code for a migration to
> alwaysdata ([contact our support](https://admin.alwaysdata.com/support/add/)).

## Transfer manually

1. Get the files and the database from the current provider.
    - Copy the files to your alwaysdata account with [FTP](/en/docs/web-hosting/remote-access/ftp/) or
      [SSH](/en/docs/web-hosting/remote-access/ssh/).
    - Create the database in **Databases**, and then import the data with a DBMS client or with the commands of your
      DBMS, such as `mysql` or `psql`.

2. [Set up the site](/en/docs/web-hosting/sites/add-a-site/) in **Web > Sites** with a preproduction address—for
   example, the address of the account.
    - Edit the configuration files so that everything points to alwaysdata, and then check the database.

3. Migrate the addresses of the site: edit the DNS records of these subdomains, and then add the addresses in
   **Web > Sites**.
    - You might need to edit some configuration files again to avoid redirects to the preproduction address.
    - You can combine this step with a [domain transfer](/en/docs/domains/transfer-a-domain/).

> [!TIP] Tip
> For the commands, see [Move a website](/en/docs/web-hosting/sites/move-a-site/).
