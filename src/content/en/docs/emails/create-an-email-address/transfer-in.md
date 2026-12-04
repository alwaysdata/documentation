---
title: Migrate email addresses to alwaysdata
eleventyNavigation:
  key: Migrate email addresses
  parent: Create an email address
  order: 1
---

To migrate email addresses to alwaysdata, follow these steps:

1. [Create the email addresses](/en/docs/emails/create-an-email-address/) in the **Emails > Addresses** tab of the
   administration interface.

2. Migrate the existing emails from your current provider in **Emails > Addresses > Edit
   [example@example.org] -  ⚙️ > Import emails**.

   The import uses standard [IMAP](https://en.wikipedia.org/wiki/Internet_Message_Access_Protocol) authentication. You
   need the hostname, the user, and the password of the email address to import. Some services don't allow direct
   access through standard IMAP. In that case, do one of the following:

   - follow these guides: [Gmail](https://imapsync.lamiral.info/FAQ.d/FAQ.Gmail.txt) and [Office
     365](https://imapsync.lamiral.info/FAQ.d/FAQ.Office365.txt);
   - export and import the emails with an email client.

3. Change the MX records to use the alwaysdata servers: `mx1.alwaysdata.com` and `mx2.alwaysdata.com`.

You can combine this migration with a [website migration](/en/docs/web-hosting/sites/transfer-in/) or a [domain
transfer](/en/docs/domains/transfer-a-domain/).
