---
title: Perform a migration
eleventyNavigation:
  key: Perform a migration
  parent: Migrations
  order: 1
---

Each migration brings changes that can cause incompatibilities with your applications. So be very careful when you
perform a migration, especially because you can't go back.

## 1. Read the documentation

Each migration has its own page in our documentation. Read it thoroughly: it lists the most important
incompatibilities.

## 2. Check the compatibility of your applications

You might need to change your applications so that they keep working after the migration. For example, for a migration
to a newer version of MySQL, you might need to change some SQL queries.

## 3. Prepare the migration

Before you actually perform the migration, you can perform some actions. These actions let you make sure that your
applications keep working, and fix them if they don't.

### Test the databases

You can test **some** migrations with the **Test the migration** button. This button tries to import the databases of
your account to a temporary server that runs the new versions.

## 4. Perform the migration

After you test the migration and make sure that everything works, you can actually run the migration. During the
migration, your account can be unavailable for a very short time (a few seconds or minutes, depending on the volume of
data in your account). _You don't need to stop your sites or databases: we handle everything_.

If you have an issue, then you can _temporarily_ roll back. This rollback is possible for 7 days after the migration
starts.

- [Private Cloud migration specifics](/en/docs/technical-specifications/migrations/private-cloud-migrations)
