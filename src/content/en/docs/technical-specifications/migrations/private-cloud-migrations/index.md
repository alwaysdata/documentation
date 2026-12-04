---
title: Private Cloud migration process
eleventyNavigation:
  key: Private Cloud migration process
  parent: Migrations
  order: 2
---

Most migrations involve a global change on the server. For example, a migration to a new version of our software
infrastructure requires a full reinstallation of the server.

On the Public Cloud, a migration moves accounts to a new server that runs the new version. With a Private Cloud, this
isn't possible: you have only one server.

## Mandatory migrations

So that you don't have to migrate your server, and all of its accounts, all at once, [mandatory migrations happen in
several steps](/en/docs/technical-specifications/migrations/private-cloud-migrations/required-migrations-process).

## Optional migrations

We can offer some migrations that affect only one service of our infrastructure—for example, database management
servers.

In this case, you can't prepare or test anything: the update runs directly on the server. However, if this service is
available on the Public Cloud, then you can open an account there to test some of your applications.
