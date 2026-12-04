---
title: Edit the permissions of a mailing list
eleventyNavigation:
  key: Edit the permissions of a mailing list
  parent: Mailing lists
  order: 3
---

To edit the posting permissions of a list, log in to the [Postorius management
interface](https://mailman.alwaysdata.com/). Use an administration email address that you defined when you [created
your mailing list](/en/docs/emails/mailing-lists/create-a-mailing-list/).

After you log in, click the name of the mailing list to open its management section.

## Moderate content

To edit the posting rules, go to **Settings → Message Acceptance**. You can define the following posting rules:

- *Hold for moderation*: an administrator or a moderator must accept messages before they're sent to members. This is
  moderation before posting.
- *Reject*: messages are deleted, and administrators are notified of the rejection.
- *Discard*: messages are deleted without notification.
- *Accept immediately*: no action is required, and members receive the message.

These rules apply to two types of senders:

- *members*: the action to take when a member of the list sends the message.
- *nonmembers*: the action to take when an address outside the list sends the message.

## Examples

To define an **open mailing list**, set all of the permissions to *Accept immediately*. Anyone can then send a message
to the members—for example, for a support list.

To define a **newsletter**, set all of the permissions to *Discard*. Only administrators can then send a message to the
members.

To define a **working group** address, set the permissions of members to *Accept* and the permissions of nonmembers to
*Hold for moderation*. Members can then exchange messages without moderation, and users outside the group can request to
send messages, which a moderator approves before posting.
