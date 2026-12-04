---
title: Alert system
eleventyNavigation:
  key: Alert system
  parent: Manage your profile
  order: 5
---

Our system can trigger an alert for many reasons. Alerts work as follows:

- **opening** of the alert by a triggering event, with an email that informs the users concerned;
- **reminder** emails;
- **expiration** of the alert if no corrective action was taken, with a possible action.

## Alert types

### Inactivity

This alert type applies only to _free plans_. Its goal is to keep abandoned accounts from cluttering our
infrastructure.

- triggering event: no login to the [administration interface](https://admin.alwaysdata.com) for a number of days:
  - a profile that is less than one year old must log in every 120 days;
  - a profile that is between 1 and 4 years old must log in every 6 months;
  - a profile that is 4 years old or more must log in once a year.
- resolution: log in to the administration interface;
- expiration: suspension of the inactive profile and its accounts.

### Irregular financial situation

- triggering event: negative balance—for example, when an invoice is issued;
- resolution: pay so that the balance is greater than or equal to zero;
- expiration: suspension of the profile and its accounts.

### Domain expiration

- triggering event: a domain expires in X days;
- resolution: renew the domain;
- expiration: the domain expires and can become unavailable.

### Automatic domain renewal

- triggering event: automatic renewal is enabled for a domain, but the balance is insufficient OR no credit card or bank
  account is configured;
- resolution: top up the prepaid account with a sufficient amount OR add a credit card or a bank account for direct
  debit to the payment methods;
- expiration: this alert type doesn't expire.

### Credit card expiration

- triggering event: a credit card expires in less than 31 days;
- resolution: delete or update the credit card;
- expiration: this alert type doesn't expire.

### Account migration

- triggering event: a [migration](/en/docs/technical-specifications/migrations/) is scheduled for an account;
- resolution: apply the migration;
- expiration: the migration is applied automatically, not necessarily on the day of the expiration.
