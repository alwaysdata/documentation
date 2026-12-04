---
title: "Private Cloud: mandatory migration process"
eleventyNavigation:
  key: Mandatory migration process
  parent: Private Cloud migration process
---

You perform these migrations together with our [support](https://admin.alwaysdata.com/support/).

## Recommended

### Step 1: Make the required changes

The user prepares all of the accounts on the server by following the recommendations of the documentation page (as on
the Public Cloud). The user can roll back to fix problematic behavior.

This step lets the user test moving the databases, check the connection settings of their software, and so on.

> Test servers are available for databases.

After an account is migrated to the transit server, the user can also roll back and *temporarily* move the account
back to the old infrastructure if there's an issue.

![](images/migration-1.png)

## Mandatory

### Step 2: Request the transit server

**All accounts are ready.** The user must contact support so that support prepares a transit server.

![](images/migration-2.png)

### Step 3: Install the transit server

Support prepares a transit server with a configuration equivalent to the customer server. The installation can take
several hours, and it precopies files and emails to the transit server.

> This step depends on the availability of transit servers that match the configuration of the customer server on the
> day of the request. **There can be a wait.**

![](images/migration-3.png)

### Step 4: Migrate the accounts to the new infrastructure

The transit server is ready. The user can migrate their accounts, one by one, to the transit server, in the
**Migrations** menu of the server interface or in the **Advanced > Migrations** menu of the account interface.

> The user is **autonomous** during this step and can perform the migrations whenever they want.

The migration causes downtime for each account, from a few seconds to a few hours, depending on the size of each
account (especially its databases). Expect about one minute of downtime per gigabyte of databases.

![](images/migration-4.png)

> [!TIP] Tip
> For domains that don't use alwaysdata DNS servers, you don't need to change the IP address (*A and AAAA records*).
> The customer server transparently redirects traffic.

### Step 5: Check after the migration

After an account is migrated, the user can make application changes if needed.

> The user can also roll back and *temporarily* move back to the old infrastructure if there's an issue.

After all of the accounts are migrated, the user contacts support so that support reinstalls the server.

![](images/migration-5.png)

### Step 6: Reinstall the customer server

**All accounts are migrated to the new software infrastructure and are on the transit server.**

Support reinstalls the customer server so that it runs on the new infrastructure. This can take several hours, and it
precopies files and emails.

> Temporary rollback is no longer possible after this step.

![](images/migration-6.png)

> [!NOTE]
> During this operation, the IP addresses of the customer server are rerouted to the transit server, so that the
> services stay accessible. However, expect a short downtime of these IP addresses (about one minute). *If the user
> uses the alwaysdata DNS servers, then traffic was already redirected to the IP addresses of the transit server when
> the accounts were migrated, so there's no downtime.*

### Step 7: Finalization: move the accounts back to the customer server

**The customer server is reinstalled.** Support contacts the user to move the accounts back. *Support can perform this
finalization step during business hours and days, or the user can perform it.*

This final move causes downtime for each account, equivalent to the downtime of the first migration.

![](images/migration-7.png)

### Step 8: Migration officially complete

All accounts are moved back to the reinstalled customer server.

![](images/migration-8.png)

## Notes

- The transit server is available for the migration at no extra cost for **two weeks maximum**. If the user hasn't
  finished migrating all of their accounts at the end of this period, then we bill the transit server at the same cost
  as the customer server (prorated daily), in addition to the original server, which is still billed normally.

- If the user wants to test the migration on some accounts before running the actual migration, or wants access to a
  transit server for longer (*at no cost*), then they can use our transit server that's shared between all dedicated
  server and VPS customers. However, note the following:
  - This server might not match the configuration of the customer server.
  - Files and emails aren't precopied, so the migration can take longer.
  - Users don't have access to the server customizations and the firewall that they configured.
  - Support approves access to this shared transit server case by case, based on the characteristics of the customer
    server and its accounts.

- If the user handles the finalization step, then they have **one week** to move all of the accounts at no extra cost.

> Icons: The Noun Project
