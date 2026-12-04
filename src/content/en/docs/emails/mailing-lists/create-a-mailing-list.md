---
title: Create a mailing list
eleventyNavigation:
  key: Create a mailing list
  parent: Mailing lists
  order: 1
---

To create a mailing list, log in to the administration interface and go to the **Emails > Mailing lists** tab.

## User management

> [!NOTE]
> You must define at least one administrator user to manage your mailing list.

To define a new user to manage your mailing lists, go to the **User management** section, and then click **Add a
user**.

If you already defined mailing lists, you can give this new user permissions on these lists now.

> [!TIP] Tip
> The email addresses of users don't need to belong to the same domain as the mailing list. For example, you can define
> a `foo@bar.com` user as the administrator of the `baz@example.org` list.

## Mailing list management

To define a new mailing list, go to **Add a mailing list**.

Define the following:

- a name for your mailing list, which is the local part of the email address of the list—for example, for a mailing
  list with the `foo@example.org` email address, the name of the list is `foo`;
- the domain that the list is attached to. This domain must be in the [list of domains](/en/docs/domains/) that you
  have administration permissions on;
- the permissions of the users that you defined in the *User management* section.
