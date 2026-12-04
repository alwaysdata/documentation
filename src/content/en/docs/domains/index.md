---
layout: layouts/indexed.njk
title: Domains
eleventyNavigation:
  key: Domains
  order: 3
---

You manage domains in the **Domains** tab of the administration interface.
[Buy](/en/docs/domains/buy-a-domain/), [transfer](/en/docs/domains/transfer-a-domain/), or [add for
management](/en/docs/domains/add-an-external-domain/) your domain. As a [GANDI](https://www.gandi.net/en) reseller, we
rely on their experience to offer you as many extensions as possible.
If the extension that you want isn't available by default, then [contact us](https://admin.alwaysdata.com/support/add/).

> [!NOTE]
> We're a GANDI reseller, so you can receive emails from us, from GANDI, and from the
> [registries](https://en.wikipedia.org/wiki/Domain_name_registry) that manage the extensions of your domains.

- [Prices](https://www.alwaysdata.com/en/domains/#main)
- [API resource](https://api.alwaysdata.com/v1/domain/doc/)
- [API resource: DNS](https://api.alwaysdata.com/v1/record/doc/)

> [!CAUTION] Warning
> **Emojis** are officially invalid (according to [IDNA2008](http://unicode.org/faq/idn.html)), so we don't support
> them in domain names. Our infrastructure uses the [`idna` Python library](https://github.com/kjd/idna), which
> [strictly follows](https://github.com/kjd/idna/issues/18) IDNA2008 at this time.
