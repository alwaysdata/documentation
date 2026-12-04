---
title: Add a footer to a mailing list
eleventyNavigation:
  key: Add a footer to a mailing list
  parent: Mailing lists
  order: 4
---

To add a footer to a mailing list, log in to the [Postorius management interface](https://mailman.alwaysdata.com/). Use
an administration email address that you defined when you [created your mailing
list](/en/docs/emails/mailing-lists/create-a-mailing-list/).

After you log in, click the name of the mailing list to open its management section.

## Use *Templates*

*Templates* let you define pieces of content that can be inserted in or used by the automatic messages of the list.

To define them, go to the *Templates → New template* section. The list of customizable templates appears, with their
context. Enter the content of the template in the text box.

## Add a footer with an unsubscribe link

By default, messages sent to members don't contain an unsubscribe link. To add this link, define an automatic footer.

Add a `[list:member:regular:footer]` template with the following content:

```txt
--
Unsubscribe: <mailto:$short_listname-unsubscribe@$domain>
```

Each message sent to the list then includes a footer that contains the unsubscribe email address generated from the
placeholders—for example, `foo-unsubscribe@example.org`.
