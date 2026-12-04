---
title: Catch-all address
eleventyNavigation:
  key: Catch-all
  parent: Create an email address
  order: 3
---

To collect all of the messages sent to addresses of your domain that don't exist or no longer exist, create a catch-all
address.

Format: `*@example.org`

## Warnings

- A catch-all address can collect a large amount of spam. Enable the antispam on this address.
- Senders no longer receive the error emails that are normally sent for nonexistent addresses. Warn senders who might
  think that an address is valid.

## Miscellaneous

- You can't set up an autoresponder on a catch-all address because it can cause waves of spam. However, you can use one
  for specific recipients with [Sieve scripts](/en/docs/emails/incoming-emails/use-sieve-scripts/). To do so, add these
  recipient addresses to the `vacation` instructions:

    ```sieve
    addresses ["foo@example.org", "bar@example.org"]
    ```
