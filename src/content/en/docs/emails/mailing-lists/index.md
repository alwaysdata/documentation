---
layout: layouts/indexed.njk
title: Mailing lists
eleventyNavigation:
  key: Mailing lists
  parent: Emails
  order: 6
---

Mailing lists let you define a pool of email addresses that a message is forwarded to. Mailing lists differ in who can
send to them:

- only "administrator" addresses can send content to the subscribed addresses—for example, a newsletter;
- all of the participants can send messages to the list to hold a conversation—for example, the members of a working
  group.

**alwaysdata** lets you define the mailing lists that you need, attached to the domains of your choice. They use the
open source software [Mailman](https://docs.mailman3.org/projects/mailman/en/latest/), and you configure them in the
[Postorius](https://docs.mailman3.org/projects/postorius/en/latest/) interface. For everyday use, see the documentation
of these tools.

## Log in

You create, edit, and delete mailing lists in the administration interface: [https://admin.alwaysdata.com/mailinglist/](https://admin.alwaysdata.com/mailinglist/).

You manage the mailing lists themselves—members, permissions, and other settings—in the Postorius administration
interface: [https://mailman.alwaysdata.com/](https://mailman.alwaysdata.com/).
