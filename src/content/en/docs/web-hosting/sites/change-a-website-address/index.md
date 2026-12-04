---
title: Change the address of a website
eleventyNavigation:
  key: Change the address of a website
  parent: Sites
  order: 11
---

Your site points to an address, and you want to use another address or domain. To do so, follow the steps below.

In this example, the original address is `foobar.alwaysdata.net` and the new address is `foobar.com`.

> [!NOTE]
> You can't choose a `.alwaysdata.net` address as the new address.

![Initial state](images/step1.png)

1. Point the addresses of your domain to our servers:

    - If the domain doesn't exist, then [buy it](/en/docs/domains/buy-a-domain/).
    - If the domain exists, then you can do one of the following:
        - Add only the [addresses that the website needs](/en/docs/web-hosting/sites/use-external-addresses/).
        - Move all of the [technical management](/en/docs/domains/add-an-external-domain/) to our DNS servers.
        - [Transfer](/en/docs/domains/transfer-a-domain/) the domain.

2. Add the new addresses to the site in **Web > Sites**. The old address is still there.

   ![](images/step2.png)

3. Change the address in the application—for example, in its administration interface.

4. Delete the old address in **Web > Sites**. This step is *optional*. If you skip it, then the site stays accessible
   on the old address as long as this address points to our servers.

![Final state](images/step3.png)
