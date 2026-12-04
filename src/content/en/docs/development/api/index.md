---
title: API
eleventyNavigation:
  key: API
  parent: Development
  order: 1
---

An [API](https://en.wikipedia.org/wiki/API) (Application Programming Interface) is a programming interface that lets you
automate the management of your resources.

Our [REST](https://en.wikipedia.org/wiki/REST) API lets you manage your alwaysdata resources (accounts, emails,
databases, and more) from your code.

## Address

| Version | Root URL | Documentation |
| --- | --- | --- |
| 1.0 | api.alwaysdata.com/v1 | <https://api.alwaysdata.com/doc/> |

## Quick examples

```sh
curl --basic --user "APIKEY account=[account]:" https://api.alwaysdata.com/v1/mailbox/
```

### Restart a site

```sh
curl -X POST --basic --user "APIKEY account=[account]:" https://api.alwaysdata.com/v1/site/1234/restart/
```

Replace `APIKEY` with the [API token](/en/docs/admin-billing/profile/tokens/), `1234` with the site ID, and `[account]`
with the account name.

## Learn more

- [Usage](/en/docs/development/api/usage/)
- [Examples](/en/docs/development/api/examples/)
- [Resources](/en/docs/development/api/resources/)
