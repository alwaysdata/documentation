---
title: Business continuity plan
eleventyNavigation:
  key: Business continuity plan
  parent: Technical specifications
  order: 4
---

<!-- markdownlint-disable MD001 -->

We designed our architecture to give you the strongest guarantees that your data is preserved, especially if a major
incident affects our production units.

These guarantees *aren't* optional: they're built into the platform by default, and all of our offers include them.

## Data and backups

#### Is my data backed up?

Your user account data is backed up automatically every day, without any action on your part. [Depending on your
offer](/en/docs/web-hosting/backups/), we keep backups for up to 30 rolling days.

#### Which data is backed up?

The backup includes all of your user account data:

- files
- databases
- emails

#### Where are these backups located?

These backups are hosted in a datacenter several kilometers away from the production units. This commitment is
[contractual](https://www.alwaysdata.com/en/terms-and-legal/) (section 4.6 of the specific hosting terms and
conditions).

[Digital Realty](https://www.digitalrealty.com/data-centers) operates this datacenter, and
[Equinix](https://www.equinix.com/) operates the production datacenters.

#### How can you guarantee access to backups from the file system of user accounts?

You can access backups from the file system of your user account (with
[SSH](/en/docs/web-hosting/remote-access/ssh/) or [SFTP](/en/docs/web-hosting/remote-access/sftp/), for example)
through the NFS protocol. NFS lets us mount your backups read-only over the network.

#### How can I retrieve these backups?

To copy your backups from the file system of your user account (with
[SSH](/en/docs/web-hosting/remote-access/ssh/) or [SFTP](/en/docs/web-hosting/remote-access/sftp/), for example), copy
the directories in `/home/[account]/admin/backup/`.

The `latest` directory is a shortcut to the most recent backup available.

#### How can I restore these backups?

To restore your backups, [see the documentation](/en/docs/web-hosting/backups/).

## Network

#### How is network access guaranteed?

Each server has two network uplinks. If the main link fails, then the secondary link activates automatically to keep
the connection active.

We operate our own network inside the datacenters.

#### How is internet access guaranteed?

Four independent internet service providers guarantee our internet access.

We're also a RIPE member, with [our own AS number (AS60362)](https://bgp.tools/as/60362) and our own IP ranges.

## Hardware infrastructure

#### How are the server racks distributed?

Our production servers are distributed across several datacenters, racks, and rooms.

#### What happens during a power outage or failure?

Each server has two power supplies, each on a fully independent circuit (2N), so it stays powered if a component fails.

Our datacenters also have backup generators that can power the infrastructure for several days if the main grid
fails.

#### How is service restored after hardware damage?

Other servers are available as standby servers, so we can quickly fail over your services. If absolutely necessary, we
can also fail over to a partner hosting provider and deploy a backup infrastructure with your latest data.

#### Are the servers redundant?

The data on each server is duplicated on two disks in RAID, to handle a storage hardware failure.

Our [Gold offer](/en/docs/admin-billing/billing/private-cloud-prices/) provides synchronized server redundancy across
separate datacenters to guarantee service continuity.

#### Is access to the servers secure?

Our datacenters are managed by partners that apply very strict standards for hardware access, based on access
permissions and biometric authentication.

#### What guarantees do the datacenters provide?

Our production units are hosted by [Equinix](https://www.equinix.com/data-centers/colocation/), the global leader in
International Business Exchange™ (IBX®) colocation. These datacenters are [certified to many
standards](https://www.equinix.com/data-centers/design/standards-compliance) for quality and security.
