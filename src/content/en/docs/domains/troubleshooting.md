---
title: Troubleshooting
eleventyNavigation:
  key: Domain troubleshooting
  parent: Domains
  order: 99
---

## Transfer

### "2304: Object status prohibits operation", "Transfer Prohibited from Registry Request" or "2308: Data management policy violation (domain [example.org] has invalid status (clientTransferProhibited))"

The domain is protected against transfers. A `whois` [^1] returns the following:

```txt
Domain Status: clientTransferProhibited
```

You must remove the protection at the current registrar.

### "Invalid Authorization Code"

Check that you copied the authorization code without typos, or generate a new authorization code.

> [!NOTE]
> To generate a new code for an outgoing transfer, contact our [support](https://admin.alwaysdata.com/support/add/).

### "Registry error - 2308: Data management policy violation (domain expired)"

The domain expired. Renew it before you start the transfer again.

### "Transfer Refused by Registrar (Queue Message #[id])"

The current provider of the domain blocked the transfer. Contact them to find out why before you start the transfer
again.

## Change of owner

### "Max waiting duration for owner responses (15 days) reached"

Both the old owner and the new owner must accept a change of owner within 15 days. Check the email addresses of both
contacts.

## Suspended domain

Many registries verify the email addresses of domain owners to make sure that they work. This verification email is
sent by `noreply@domainnameverification.net`.

For domains managed by [ICANN](https://www.icann.org/), in particular, owners have 15 days to validate the email.

A `whois` shows the following message: `Domain Status: clientHold`

In the administration interface, the following message in the **Domains > Details of [example.org] - 🔎 > Status** tab
lets you send the email again:

```txt
ICANN suspended this domain because its owner didn't confirm their email address before the deadline after its creation, transfer, or change of owner.
```

If you aren't sure about the email address, then you can change it in the details of the owner contact, in the
**Domains > Details of [example.org] - 🔎 > Edit** menu (next to **Owner**).

## Links

- [EPP status codes glossary](https://www.icann.org/resources/pages/epp-status-codes-2014-06-16-en)

[^1]: For more information, see [whois](https://en.wikipedia.org/wiki/WHOIS).
