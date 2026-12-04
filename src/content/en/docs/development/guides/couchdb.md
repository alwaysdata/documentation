---
title: CouchDB
eleventyNavigation:
  key: CouchDB
  parent: Guides
  order: 1
---

[CouchDB](https://couchdb.apache.org/) is a document-oriented NoSQL database management system (DBMS).

In this example, we use [SSH access](/en/docs/web-hosting/remote-access/ssh/) with the following information:

- Account name: `[account]`
- CouchDB directory: `/home/[account]/couchdb/`

> [!NOTE]
> Adjust these values to your needs.

## Installation

### Download and compile

```sh
[account]@ssh:~$ mkdir couchdb
[account]@ssh:~$ cd couchdb
[account]@ssh:~/couchdb$ wget -O- https://dlcdn.apache.org/couchdb/source/3.4.1/apache-couchdb-3.4.1.tar.gz | tar -xz --strip-components=1
[account]@ssh:~/couchdb$ ./configure --spidermonkey-version 78
[account]@ssh:~/couchdb$ make release
```

Choose the *tar.gz* package of the latest version available on [the official CouchDB website](https://dlcdn.apache.org/couchdb/source/).

### Configuration

In the `/home/[account]/couchdb` directory, create a `local.ini` file with the following directives:

```ini
[admins]
admin = mysuperpassword

[couchdb]
single_node = true

[chttpd]
bind_address = ::
port = 5984
```

> [!NOTE]
> Replace `mysuperpassword` with the password of your choice.

[Public Cloud](/en/docs/admin-billing/billing/public-cloud-prices/) users must make the service listen on a port
between 8300 and 8499, and then change this value in the configuration file.

### Start the service

Create a [service](/en/docs/web-hosting/services/) with the following details:

- *Command*: `./bin/couchdb -couch_ini /home/[account]/couchdb/local.ini`
- *Working directory*: `/home/[account]/couchdb/rel/couchdb`

The address to connect to the CouchDB instance is `services-[account].alwaysdata.net:[port]`. For example, to list
the databases:

```sh
curl -X GET http://admin:mysuperpassword@services-[account].alwaysdata.net:[port]/_all_dbs
```

> [!NOTE]
> Replace `[port]` with the port set in the `local.ini` file.

### Create the firewall rule

To access the instance from outside, [Private Cloud](/en/docs/admin-billing/billing/private-cloud-prices/) users must
open the port. To do so, create a rule on the [firewall](/en/docs/technical-specifications/configure-firewall/):

| Label | Value |
| --- | --- |
| Protocol | UDP/TCP |
| Type | ACCEPT |
| Direction | Inbound |
| Hosts | \<leave empty> |
| Ports | 5984 |
| IP version | IPv4/IPv6 |
